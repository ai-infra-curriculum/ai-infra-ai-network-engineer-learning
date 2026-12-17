# Topology-Aware Kubernetes — NVIDIA Network Operator, SR-IOV, Multus, DeviceClass

A pod asks for 8 GPUs. The default Kubernetes scheduler finds a node with 8 GPUs free and binds the pod. Nothing in that decision knows what *rail* the node's NICs are on, what *leaf* the node is attached to, or whether the pod's 8 GPUs will talk through SR-IOV virtual functions on four separate HCAs or over the cluster's TCP primary CNI. Compared to Slurm (Chapter 1, 2) the Kubernetes scheduler is innocent of the fabric; it needs to be taught.

This chapter is about the three teaching surfaces that together make Kubernetes a legitimate AI-fabric scheduler:

1. **NVIDIA Network Operator** — the operator that brings SR-IOV, RDMA device plugins, Multus, IPoIB, and the Mellanox OFED driver under one Kubernetes-native controller.
2. **Multus + SR-IOV CNI** — so each pod gets an unmodified default CNI interface *and* an SR-IOV virtual function (VF) attached to the HCA, directly addressable for RDMA.
3. **Topology labels + DeviceClass** — so the scheduler and higher-order policy (Kueue, Volcano) can reason about rack / rail / leaf affinity when placing pods.

Chapter 4 (pKey-aware SR-IOV, RDMA shared device plugin) is the deeper cut on the *fabric side* of the VF story. Chapter 5 is the gang-scheduling layer on top of what this chapter sets up.

Primary references:

- NVIDIA Network Operator — versioned docs at [docs.nvidia.com/networking/display/kubernetes26100/index.html](https://docs.nvidia.com/networking/display/kubernetes26100/index.html) (v26.10.0 at the time of writing; see the version index at [networking-docs.nvidia.com/software/cloud-orchestration/nvidiatab-network-operator](https://networking-docs.nvidia.com/software/cloud-orchestration/nvidiatab-network-operator)) and source at [github.com/Mellanox/network-operator](https://github.com/Mellanox/network-operator).
- NVIDIA GPU Operator — [docs.nvidia.com/datacenter/cloud-native/gpu-operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/).
- Multus CNI — [github.com/k8snetworkplumbingwg/multus-cni](https://github.com/k8snetworkplumbingwg/multus-cni).
- SR-IOV CNI plugin — [github.com/k8snetworkplumbingwg/sriov-cni](https://github.com/k8snetworkplumbingwg/sriov-cni).
- SR-IOV Network Device Plugin — [github.com/k8snetworkplumbingwg/sriov-network-device-plugin](https://github.com/k8snetworkplumbingwg/sriov-network-device-plugin).
- RDMA Shared Device Plugin — [github.com/Mellanox/k8s-rdma-shared-dev-plugin](https://github.com/Mellanox/k8s-rdma-shared-dev-plugin).
- IPAM: Whereabouts — [github.com/k8snetworkplumbingwg/whereabouts](https://github.com/k8snetworkplumbingwg/whereabouts).
- Kubernetes well-known topology labels — [kubernetes.io/docs/reference/labels-annotations-taints](https://kubernetes.io/docs/reference/labels-annotations-taints/).
- Kubernetes Device Plugin framework — [kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/).
- Kubernetes Dynamic Resource Allocation (DRA) — [kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation](https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/).

## The problem the Network Operator solves

Without the operator, a bare Kubernetes cluster on GPU-NIC hardware has roughly six independent integrations to get right:

- The OFED (or inbox RDMA) driver installed with matching kernel version.
- SR-IOV virtual functions created on each HCA with the right VF count and the right pKey / VLAN per VF.
- The SR-IOV CNI deployed as a DaemonSet with per-pool config.
- The SR-IOV Network Device Plugin advertising pools as extended resources (`nvidia.com/hostdev`, `rdma/hca_shared_devices_a`, etc.).
- Multus installed as the meta-CNI delegating to the primary + SR-IOV secondaries.
- IPAM — Whereabouts or similar — handing out addresses in the fabric subnets.

Hand-rolling all six is a maintenance tax. The Network Operator is the controller that reconciles them against a desired `NicClusterPolicy` custom resource. It is the Kubernetes-native equivalent of what MLNX_OFED + sriov-cni systemd units do on a bare-metal Slurm host.

A representative `NicClusterPolicy` (abridged):

```yaml
apiVersion: mellanox.com/v1alpha1
kind: NicClusterPolicy
metadata:
  name: nic-cluster-policy
spec:
  ofedDriver:
    image: doca-driver
    repository: nvcr.io/nvidia/mellanox
    version: <doca-version>
  rdmaSharedDevicePlugin:
    image: k8s-rdma-shared-dev-plugin
    repository: nvcr.io/nvidia/cloud-native
    version: <version>
    config: |
      {
        "configList": [
          { "resourceName": "rdma_shared_a", "rdmaHcaMax": 63, "selectors": { "ifNames": ["ibs1f0"] } },
          { "resourceName": "rdma_shared_b", "rdmaHcaMax": 63, "selectors": { "ifNames": ["ibs1f1"] } }
        ]
      }
  sriovDevicePlugin:
    image: sriov-network-device-plugin
    repository: ghcr.io/k8snetworkplumbingwg
    version: <version>
    config: |
      { "resourceList": [ ... ] }
  secondaryNetwork:
    multus:
      image: multus-cni
      repository: ghcr.io/k8snetworkplumbingwg
      version: <version>
    ipamPlugin:
      image: whereabouts
      repository: ghcr.io/k8snetworkplumbingwg
      version: <version>
    cniPlugins:
      image: plugins
      repository: ghcr.io/k8snetworkplumbingwg
      version: <version>
```

The operator reconciles each stanza: ensures DaemonSets are running on every node with the right node selectors; waits for the OFED driver to be ready before placing device plugins; applies per-HCA SR-IOV config via the SR-IOV Network Operator sub-controller.

## SR-IOV: virtual functions on the HCA

SR-IOV (Single-Root I/O Virtualization, PCI-SIG spec) carves one physical function (PF) into many virtual functions (VFs). Each VF presents as its own PCI device, has its own PCI BDF (bus:device.function), its own MAC / port GUID, and — critically on an RDMA HCA — its own GID index and pKey membership.

On a ConnectX-6/7 or BlueField-3, the PF defaults to zero VFs; the admin configures `sriov_numvfs` (via `echo N > /sys/class/net/<if>/device/sriov_numvfs` or vendor tooling). The maximum is HCA-model-specific and is in the product spec sheet.

Why SR-IOV in Kubernetes at all:

- **Direct hardware pass-through to the pod**. The pod gets an actual network device, not a veth pair bridged through a software CNI. Latency is the HCA's, not the kernel's.
- **Per-tenant isolation**. A VF can be assigned to a specific pKey (IB) or VLAN / VRF (Ethernet), inheriting the fabric-side isolation from `mod-110`.
- **RDMA**. RDMA verbs require a real NIC; a software CNI's veth cannot do `ibv_post_send`. A VF can.

The SR-IOV Network Operator (a sub-operator the Network Operator pulls in) manages the VF lifecycle via a `SriovNetworkNodePolicy`:

```yaml
apiVersion: sriovnetwork.openshift.io/v1
kind: SriovNetworkNodePolicy
metadata:
  name: rail0-vfs
  namespace: nvidia-network-operator
spec:
  nodeSelector:
    feature.node.kubernetes.io/pci-15b3.present: "true"
  resourceName: rail0_sriov
  numVfs: 8
  nicSelector:
    deviceID: "101d"              # ConnectX-6 Dx, example
    pfNames: ["ibs1f0#0-7"]         # PF for rail 0, VFs 0-7
    vendor: "15b3"
  deviceType: netdevice
  isRdma: true
```

The sub-operator applies the policy on each matching node: creates the VFs, sets `isRdma: true` so the sriov device plugin advertises the pool as RDMA-capable, labels the VFs, and binds them to the appropriate driver. It restarts the host's SR-IOV state transactionally and marks the node unschedulable during the change.

## Multus — secondary interfaces alongside the CNI primary

A Kubernetes pod has exactly one primary network interface by default. Multus is a **meta-CNI**: its binary wraps the cluster CNI (Calico, Cilium, Flannel, whichever) and additionally attaches secondary interfaces based on `NetworkAttachmentDefinition` (NAD) objects referenced by pod annotations.

The flow:

1. Cluster CNI (e.g., Cilium) is installed as normal and handles pod-to-pod routing, service IPs, NetworkPolicy — everything Kubernetes applications expect.
2. Multus is installed as the actual CNI the kubelet sees. Multus delegates to Cilium for the primary interface (`eth0`).
3. Each NAD defines a secondary network. A pod that wants RDMA on rail 0 annotates its spec:

```yaml
metadata:
  annotations:
    k8s.v1.cni.cncf.io/networks: rail0-sriov-net
```

4. Multus matches the annotation to the NAD, calls the SR-IOV CNI with the appropriate config, and the SR-IOV CNI allocates a VF from the `rail0_sriov` pool.

The NAD itself:

```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: rail0-sriov-net
  annotations:
    k8s.v1.cni.cncf.io/resourceName: nvidia.com/rail0_sriov
spec:
  config: |
    {
      "cniVersion": "0.3.1",
      "type": "sriov",
      "name": "rail0-sriov-net",
      "vlan": 0,
      "ipam": {
        "type": "whereabouts",
        "range": "10.100.0.0/16"
      }
    }
```

Two subtleties:

- **The `resourceName` annotation on the NAD is load-bearing**. It links the NAD to the resource the SR-IOV Network Device Plugin advertises; without it, Kubernetes has no way to know a VF from the pool was consumed, and VF accounting breaks.
- **The primary is still a software CNI**. Control-plane traffic, service lookups, Kubernetes API access all flow over `eth0` via Calico / Cilium. The fabric NIC is purely for RDMA / collective traffic. Mixing the two destroys the latency guarantees of the fabric.

## IPAM — Whereabouts, not a shared file

IPAM on secondary networks is a recurring footgun. The static-config CNI IPAMs (`host-local`) store allocations in a per-node JSON file: they do not coordinate across nodes, and on a large job you get duplicate addresses. Whereabouts is the IPAM plugin designed for this case: it keeps a cluster-wide allocation map in etcd (or a Kubernetes custom resource) and hands out unique addresses from a configured range.

Whereabouts config lives inside the NAD spec's `ipam` section. The range should match the fabric's subnet; on an InfiniBand fabric the IP is IPoIB.

Common variant: **static mapping per node**. If the fabric address plan assigns known IPs per rail per node, use `fixed-allocation` IPAM via an annotation on each pod — but the scale at which this is maintainable is limited.

## Topology labels and the scheduler

The Kubernetes well-known labels for topology hints:

- `topology.kubernetes.io/region` — cloud region (usually populated by cloud providers).
- `topology.kubernetes.io/zone` — availability zone or failure domain.
- `kubernetes.io/hostname` — node hostname (always populated).

There is no single formally reserved namespace for AI-fabric topology labels; the convention varies by stack. An illustrative shape (names are examples — pick whatever Kueue / Volcano in your cluster are configured to schedule against):

- `topology.network.ai/rack=rack-07`
- `topology.network.ai/leaf=leaf-rail0-07`
- `topology.network.ai/rail=0,1,2,3`
- `topology.network.ai/spine=spine-rail0-01`

A real deployed scheme worth knowing is NVIDIA Topograph, which publishes a variable-depth fabric hierarchy as `fabric.topograph.run/tier-0`, `fabric.topograph.run/tier-1`, … with `tier-0` being the leaf switch closest to the node — see [docs.nvidia.com/topograph/reference/node-labels-and-annotations](https://docs.nvidia.com/topograph/reference/node-labels-and-annotations/).

These labels have to be populated on every node. Two patterns:

1. **Node Feature Discovery (NFD)** — [github.com/kubernetes-sigs/node-feature-discovery](https://github.com/kubernetes-sigs/node-feature-discovery) — detects PCI IDs, CPU features, and can run custom hooks. A custom NFD hook calls `ibv_devinfo` + `ibtracert` to derive rail / leaf identity.
2. **A separate reconciler** that reads the same `topology.conf` / `ibnetdiscover` source Chapter 1 uses, and labels nodes to match. This is the more common pattern in shops that already run Slurm on the same hardware — one discovery, two schedulers.

The scheduler uses labels in two ways:

- **PodAffinity / PodAntiAffinity**. A pod that wants same-leaf placement for all replicas uses `podAffinity.preferredDuringSchedulingIgnoredDuringExecution` keyed on `topology.network.ai/leaf`.
- **TopologySpreadConstraints**. For balancing (e.g., spreading model-parallel pods across two leaves by design), `topologySpreadConstraints` with `maxSkew: 1` on the leaf label gives a hard upper bound.

Neither is as strong as Slurm's `--switches` — Kubernetes scheduling is a soft-prefer model by default. Gang-scheduling layers on top (Volcano, Kueue, Kubeflow MPI Operator) is where the "all-or-nothing on one leaf" semantics come back; Chapter 5 is on that.

## DeviceClass — representing the NIC as a scheduler input

The classical Kubernetes model advertises hardware as an extended resource: `nvidia.com/rail0_sriov: 8` on a node means "8 VFs available." A pod requests one, and the scheduler picks any node with capacity. This works but does not distinguish between a VF that happens to be on rail 0 of this leaf vs rail 0 of the same leaf as the pod's sibling — the resource is counted, but its *identity* within the topology is not surfaced.

**Dynamic Resource Allocation (DRA)** — the Kubernetes machinery that supersedes the device-plugin model — introduces `DeviceClass`, `ResourceClaimTemplate`, and `ResourceClaim`. A DeviceClass can describe NICs with per-device attributes (rail, leaf, pKey, SR-IOV pool) that the scheduler filter and score against.

A sketch (API shape; see the DRA docs for the current beta spec):

```yaml
apiVersion: resource.k8s.io/v1beta1
kind: DeviceClass
metadata:
  name: rdma-rail-nic
spec:
  selectors:
    - cel:
        expression: |
          device.driver == "sriov-nic.nvidia.com" &&
          device.attributes["rdma-capable"].bool == true
```

A pod then claims `rdma-rail-nic` with constraints like "same rail label as my ResourceClaim group" — gang-affinity across the claim group.

DRA graduated to GA in Kubernetes v1.34 (August 2025), and the stable API group is `resource.k8s.io/v1` — the `v1beta1` shape in the sketch above is the older group version that the final v1 spec supersedes. Vendor driver names and attribute keys still vary release-to-release; always cross-check against [kubernetes.io/blog/2025/09/01/kubernetes-v1-34-dra-updates](https://kubernetes.io/blog/2025/09/01/kubernetes-v1-34-dra-updates/) and the driver's own documentation.

For now, the deployed shape in most AI-fabric Kubernetes clusters is still the device-plugin + topology-label model. DRA is where the model is going; the operator stack is being rewritten to expose DeviceClasses. Plan for migration; don't rip out device plugins today.

## Where NCCL, UCX, and the user process pick up the plumbing

The last mile — convincing the training process inside the pod to actually *use* the SR-IOV VF — is environment variables:

- `NCCL_SOCKET_IFNAME=ibs1f0v*` (or similar) — tells NCCL which interface(s) to initialise on.
- `NCCL_IB_HCA=mlx5_0:1,mlx5_1:1,...` — explicit HCA port list.
- `UCX_NET_DEVICES=mlx5_0:1,mlx5_1:1,...` — the same, for the UCX transport.
- `NCCL_TOPO_FILE=/etc/nccl/topo.xml` — the topology file, often injected by the GPU Operator or a DaemonSet.

Chapter 6 covers the environment-plumbing surface in depth and the full list of variables worth setting. The point here: the operator and CNI chain make the devices *available*; it is still the pod's job (via container env + init-container or the GPU Operator) to point user-space libraries at them.

## Common failure modes

- **OFED / kernel mismatch**. The Network Operator's OFED driver container does not match the host kernel. Device plugins stay in `CrashLoopBackOff`. Fix: pin the OFED image version to a kernel-compatible build; use NFD labels to gate.
- **SR-IOV policy applied, VFs never appear**. Hardware has `sriov_numvfs` already set manually to a different value; the operator's attempt to set it is rejected. Fix: let the operator own the PF's SR-IOV state end-to-end; remove all host-side tooling that writes to `sriov_numvfs`.
- **Pod stuck pending with `Insufficient nvidia.com/rail0_sriov`**. The SR-IOV Network Device Plugin is not reporting the resource. Check the DaemonSet logs on the node; usual cause is a bad selector in the pool config.
- **IP collision**. IPAM is `host-local` instead of Whereabouts. Rename to Whereabouts; wipe the stale allocation state.
- **Pod runs but NCCL falls back to TCP**. `NCCL_DEBUG=INFO` shows it did not pick up the IB devices. The VF is attached but `NCCL_IB_HCA` / `NCCL_SOCKET_IFNAME` is wrong. Chapter 6.

## Summary

- The NVIDIA Network Operator is the Kubernetes-native controller for the stack — OFED driver, SR-IOV CNI + Network Operator sub-controller, SR-IOV Device Plugin, Multus, IPAM. Managing them individually is a maintenance tax.
- SR-IOV carves the HCA into VFs; each VF can be attached directly into a pod as a secondary interface via Multus + SR-IOV CNI, giving the pod real-hardware RDMA access.
- Multus delegates the primary interface to the cluster CNI and attaches secondaries from `NetworkAttachmentDefinition` resources; the NAD's `resourceName` annotation links to the device-plugin pool.
- Whereabouts is the IPAM you want for secondary networks at scale; `host-local` does not coordinate across nodes.
- Topology labels (`kubernetes.io/hostname`, cloud `zone`, plus cluster-specific `rail` / `leaf` / `spine` labels) are the inputs the scheduler + gang-scheduling layer (Chapter 5) use to place pods near each other.
- Dynamic Resource Allocation + DeviceClass is the direction of travel; today's deployed shape is device plugins + extended resources + Multus.
- The operator makes the devices *available*; environment plumbing (Chapter 6) makes user-space libraries use them.
