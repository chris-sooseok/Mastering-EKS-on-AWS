# Big picture: how EKS pod networking fits together

## 0\. The whole story in one paragraph

Kubernetes sets the **rules** (every pod gets an IP; plugins are called through CNI) but builds nothing. When a node boots, the **`aws-node`** **DaemonSet** installs AWS's plugin and starts `ipamd`, which reserves VPC IPs in advance. When a pod is created, the **kubelet** asks **containerd** (through CRI) for a sandbox. containerd makes an empty **network namespace** and runs the plugin (through CNI). The plugin (`aws-cni`) gets an IP from `ipamd`, and connects the pod to the node with a **veth cable**: `eth0` on the pod end, `eniXXXX` on the node end. It also sets the pod's route to the **fake gateway** `169.254.1.1`. Once the pod is running, its IP flows into **EndpointSlices**, then **CoreDNS** and **kube-proxy** update. When the pod talks, DNS gives it a ClusterIP, every packet goes down the cable to the node, kube-proxy's rules swap the ClusterIP for a real pod IP, and the node or the VPC delivers it.

(refer to this for checking if all information is included)

## 1\. The cast, grouped by layer

| Layer | Who | One-line job |
| --- | --- | --- |
| **Rules** (documents, not running things) | K8s network model, **CNI spec**, **CRI spec** | "What must happen", and "how programs ask each other" |
| **Control plane** (AWS-managed) | API server, scheduler, controllers (EndpointSlice, DaemonSet) | Stores objects and decides where pods go |
| **Node services** (systemd, not pods) | **kubelet**, **containerd** | kubelet decides, containerd builds |
| **Node agents** (DaemonSet pods, `hostNetwork`) | **`aws-node`** (`installer` + `ipamd` + policy agent), **kube-proxy** | Prepare IPs, and turn Services into kernel rules |
| **Short-lived binaries** | **`aws-cni`** → `egress-cni` → `portmap` (the chain) | Wire up one pod, then exit |
| **Cluster app** (Deployment) | **CoreDNS** | Turns names into ClusterIPs |
| **Kernel state** | Network namespaces, `eth0`/`eniXXXX`, routes, ARP tables, iptables, conntrack | Where the result actually lives |
| **AWS** | VPC, real ENIs, EC2 API | Delivers packets between nodes by IP |

(These are good brief definitions for each component)

**Key distinction:** three things share the "VPC CNI" name

*   **`aws-node`**: the long-running pod that **installs and prepares**.
*   **`ipamd`**: a process ran by `aws-node` container that **manages the IP warm pool**.
*   **`aws-cni`**: the binary that **wires one pod** and exits.

```
Pod: aws-node  (one per node, from the DaemonSet)
 ├─ init container: aws-vpc-cni-init   → copies plugin binaries, then exits
 ├─ container: aws-node                
 │     └─ process: ipamd (binary name: aws-k8s-agent)
 └─ container: aws-eks-nodeagent       → network policy agent
```

## 2\. The timeline

### Phase A: The node boots (once per node)

1.  EC2 starts the instance with its primary ENI.
2.  systemd starts **containerd** and the **kubelet**. The kubelet registers the Node. The node is **NotReady**, because there's no CNI config yet.
3.  The DaemonSet controller creates an `aws-node` pod and a `kube-proxy` pod for this node. They tolerate the not-ready state, so they can start anyway.
4.  `aws-vpc-cni-init` copies the plugin binaries to `/opt/cni/bin/`.
5.  The `aws-node` container:
    *   starts **`ipamd`**, which calls EC2 to attach ENIs and secondary IPs (the **warm pool**);
        *   sets up the host's SNAT rules; [[#^mmz197|↗]]
        *   opens gRPC on `localhost:50051`;
    *   writes **`/etc/cni/net.d/10-aws.conflist`**.
6.  The kubelet sees the CNI config and the node becomes **Ready**.
7.  **kube-proxy** watches Services and EndpointSlices and writes Service rules into the **host's** iptables.

### Phase B: A pod is born (once per pod)

1.  **Scheduler**: sets `spec.nodeName`.
2.  **kubelet**: sees the pod and calls CRI `RunPodSandbox`.
3.  **containerd**: creates the pause container, which holds a new, **empty network namespace** containing only `lo`.
4.  **containerd**: reads the conflist and runs the **chain** with `ADD` (`CNI_NETNS`, `CNI_IFNAME=eth0`…).
5.  **`aws-cni`**: (plugin binaries)
    1.  asks `ipamd` for an IP (via gRPC on `localhost:50051)`, and gets one from the warm pool;
    2.  creates a **veth pair**: `eth0` goes into the pod's namespace, `eniXXXX` stays on the host;
    3.  **pod side**: IP `/32` on `eth0`, `default via 169.254.1.1`, and a static ARP entry `169.254.1.1 → eniXXXX MAC`;
    4.  **host side**: route `podIP dev eniXXXX` (plus an `ip rule` if the IP is on a secondary ENI). [[#^ftf122|↗]]
6.  `egress-cni` and `portmap` adjust the same interface. The chain returns its result.
7.  **kubelet**: writes `/etc/resolv.conf` into the pod, then starts the app containers. They **join** the existing namespace. 
    *   At this point, the network namespace is not empty anymore. It contains `lo`, `eth0` with the pod IP, the routes (`default via 169.254.1.1`), and the static ARP entry.
8.  **kubelet**: reports `status.podIP`. Once the pod is Ready, the **EndpointSlice** lists it, then **kube-proxy** (on every node) and **CoreDNS** update.

> [!important]
> 
> containerd builds the room, `aws-cni` installs the door.

### Phase C: The pod talks (every request)

`restaurant-service` calls `payment-service.payment`:

1.  **Name → ClusterIP**
    1.  `resolv.conf` says to ask `172.20.0.10` (kube-dns), and to expand the name to `payment-service.payment.svc.cluster.local`.
    2.  That DNS query is itself a packet, so it takes the path in step 2 below. kube-proxy's rules DNAT it to a CoreDNS pod.
    3.  CoreDNS answers from memory, which it built by watching the API: `ClusterIP 172.20.78.52`.
2.  **The packet leaves the pod**
    1.  The route says "everything goes via `169.254.1.1`", and the static ARP entry gives that gateway the MAC of `eniXXXX`.
    2.  So the frame goes down the veth: `eth0` → `eniXXXX`. The packet is now on the **host**.
3.  **The host rewrites it and routes it**
    1.  kube-proxy's rule on the host : `172.20.78.52:80` → DNAT to `10.0.101.236:8080`. conntrack remembers this.
    2.  **Route lookup:**
        *   **same node**: `10.0.101.236 dev eniYYYY` → veth → target pod's `eth0`;
        *   **other node**: out through the node's ENI. The VPC knows which ENI owns `10.0.101.236`, so it delivers it there. On that node, the host route sends it down `eniYYYY` to the pod's `eth0`.
4.  **The reply** comes back the same way, and conntrack reverses the DNAT.

### Phase D: The pod dies

*   containerd runs the chain with `DEL`, in reverse order. The veth pair, the routes and the IP assignment are removed.
*   `ipamd` returns the IP to the warm pool after a cooldown, and the EndpointSlice drops the pod.

## 3\. The picture

```
 CONTROL PLANE (AWS-managed): API server + etcd
   stores: Pods, Services, EndpointSlices, ENIConfig
   watched by: kubelet, kube-proxy, CoreDNS, ipamd             scheduler: "pod → node 1"
═══════════════════════════════════ NODE 1 (one Linux kernel) ═══════════════════════════════════
  kubelet ──CRI──▶ containerd ──creates──▶ pod netns (held open by the pause container)
                       └──CNI ADD──▶ aws-cni ──gRPC localhost:50051──▶ ipamd (in aws-node) ──EC2 API──▶ AWS
                                       │ builds eth0, eniXXXX, routes, ARP (then exits)
                                       ▼
  ┌─ Pod netns (one per pod) ───────────────┐         ┌─ Host (root) netns ──────────────────────────────┐
  │ lo                             [kernel] │         │ real ENIs: ens5, ens6…               [EC2/ipamd] │──▶ VPC ──▶ other nodes
  │ eth0 10.0.100.170/32 [aws-cni] ═════════╪══ veth ═╪═ eniXXXX (one per pod)                 [aws-cni] │
  │ routes: default via 169.254.1.1         │         │ route: 10.0.100.170 dev eniXXXX        [aws-cni] │
  │         dev eth0              [aws-cni] │         │ ip rules + per-ENI route tables  [aws-cni/ipamd] │
  │ ARP: 169.254.1.1 → eniXXXX MAC          │         │ iptables: Service DNAT              [kube-proxy] │
  │      (static)                 [aws-cni] │         │ iptables: SNAT (AWS-SNAT-CHAIN-0)        [ipamd] │
  │ ports and sockets                 [app] │         │ eBPF NetworkPolicy on eniXXXX        [nodeagent] │
  │                                         │         │ conntrack table                         [kernel] │
  │ runs: pause + app containers            │         │ runs: kubelet, containerd (systemd)              │
  │ file: /etc/resolv.conf        [kubelet] │         │       aws-node, kube-proxy (hostNetwork)         │
  └─────────────────────────────────────────┘         └──────────────────────────────────────────────────┘

  Disk (no namespace): /etc/cni/net.d/10-aws.conflist [aws-node] · /opt/cni/bin/ [aws-vpc-cni-init]
                       /var/run/netns/cni-xxxx [containerd]
═════════════════════════════════════════════════════════════════════════════════════════════════
 Outside the node: VPC (which ENI owns which IP) · EC2 API · CoreDNS pods (a Deployment, ordinary pods)
```

# Questions

> [!question] The host's SNAT rules

At startup, `ipamd` (inside `aws-node`) writes iptables rules into the host network namespace. On the node they show up as a chain called `AWS-SNAT-CHAIN-0`. The rule says: ^mmz197

*   if a packet comes from a pod and goes to an address outside the VPC CIDRs,
*   rewrite its source to the node's primary IP (the primary IP of the primary ENI).

Why this is needed:

*   Pod IPs are secondary IPs.
*   An IGW (Internet Gateway) only translates an ENI's primary private IP to a public IP. A packet with a pod's source IP would never come back from the internet.
*   Traffic inside the VPC is not SNATed, so other VPC hosts see the real pod IP. That's the "first-class citizen" part.
*   `AWS_VPC_K8S_CNI_EXTERNALSNAT=true` turns this off, when a NAT gateway does the translation instead.

> [!question] IP rule and secondary ENIs

**What an ENI is** ^ftf122

*   An ENI (Elastic Network Interface) is a real VPC network card attached to an EC2 instance. It's visible in the AWS console.
*   On the node it shows up as `ens5`, `ens6`… (or `eth0`, `eth1`…), in the node's host network namespace. It's never inside a pod.
*   All ENIs on one instance must be in the same VPC and the same AZ (Availability Zone) as the instance, but they can be in different subnets.

**Not to be confused with `eniXXXX`**

|   | AWS ENI | `eniXXXX` |
| --- | --- | --- |
| What | A real VPC network card | A Linux virtual interface: the host end of a pod's veth pair |
| How many | A few per node | One per pod |
| Created by | EC2, at `ipamd`'s request | `aws-cni`, during `ADD` |
| In the AWS console | ✅ | ❌ |

**IPs on an ENI**

|   | Primary private IP | Secondary private IPs |
| --- | --- | --- |
| How many | **Exactly one** per ENI (AWS requires it) | Zero or more, up to the instance type's limit |
| Can be changed | No, fixed for the ENI's life | Added and removed freely |
| Used by pods? | ❌ | ✅ **Pod IPs are always secondary IPs** |

**Primary ENI vs secondary ENIs**

*   **Primary ENI** (`ens5`): comes with the instance. Its primary IP is the node's IP (kubelet `InternalIP`, NodePort, SNAT source).
*   **Secondary ENIs** (`ens6`…): attached later by `ipamd`. Each still has its own primary IP, used by the ENI itself and never given to a pod.

**Who manages ENIs: `ipamd`**

*   `ipamd` = IP Address Management daemon. AWS's design doc calls it L-IPAMD, where "Local" means it manages only its own node.
*   It runs inside the `aws-node` DaemonSet pod, in the host network namespace (`hostNetwork: true`).
*   What it does:
    *   attaches ENIs and assigns secondary IPs through the EC2 API;
    *   keeps a warm pool so pods start fast, because attaching an ENI takes seconds;
    *   gives an IP to `aws-cni` on request (gRPC on the node's `localhost:50051`);
    *   writes each secondary ENI's route table, and the node's SNAT rules;
    *   returns IPs to the pool after pods are deleted.

**Why secondary ENIs exist**

1.  **IP capacity** (the main reason): each instance type limits ENIs per node and IPs per ENI, so more ENIs means more pod IPs.
2.  **Custom networking**: pods get IPs from a different subnet than the node.
3.  **Security groups for pods**: security groups attach to ENIs, so normally every pod on a node shares the node's SGs. A **trunk ENI** carries per-pod **branch ENIs**, so each pod can have its own SGs.
4.  **Multus**: extra pod interfaces (`net1`…) often use secondary ENIs.

**Custom networking: pods in a different subnet**

*   The primary ENI stays in the node's subnet and carries only the node's IP.
*   Secondary ENIs are created in a pod subnet you choose, with their own security groups.
*   They must be in the same AZ, so you need one pod subnet, and one `ENIConfig`, per AZ.

```
Node in us-east-1a
 ├─ ens5 (primary ENI)  subnet 10.1.1.0/24     → node IP only (no pods)
 ├─ ens6 (secondary)    subnet 100.64.1.0/24   → pod IPs
 └─ ens7 (secondary)    subnet 100.64.1.0/24   → pod IPs
```

**`ENIConfig`: where it's stored**

*   It's a CRD (Custom Resource Definition) that the VPC CNI add-on installs. It's cluster-scoped.
*   Like any other object, it's stored in etcd behind the API server. `ipamd` reads it through a cached watch, using `aws-node`'s RBAC permissions. This is the same pattern as kube-proxy and CoreDNS watching Services.

```yaml
apiVersion: crd.k8s.amazonaws.com/v1alpha1
kind: ENIConfig
metadata:
  name: us-east-1a          # matches the node's zone
spec:
  subnet: subnet-0abc...    # a 100.64.x.x subnet in us-east-1a
  securityGroups: [sg-0def...]
```

**How it's applied**

1.  Turn it on with `AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG=true` on `aws-node`.
2.  Each node finds its `ENIConfig`, either:
    *   **by zone**: `ENI_CONFIG_LABEL_DEF=topology.kubernetes.io/zone`, so a node in `us-east-1a` uses the `ENIConfig` named `us-east-1a`;
    *   **per node**: the Node label or annotation `k8s.amazonaws.com/eniConfig=<name>`.
3.  `ipamd` uses it only when it attaches a new ENI.
4.  Changing it doesn't move ENIs that are already attached, so existing nodes must be replaced.

**The trade-off**

*   The primary ENI no longer hosts pods, so you lose a whole ENI's worth of capacity:
    *   `max pods = (ENIs − 1) × (IPs per ENI − 1) + 2`
    *   `m5.large`: (3 − 1) × 9 + 2 = **20**, down from 29.
*   Prefix delegation is often turned on together with custom networking to make up for it.

**Why use it: the non-routable pattern**

*   Nodes stay in a small routable range (for example `10.1.0.0/16`).
*   Pods use a large non-routable range (`100.64.0.0/10`).
*   On-prem never sees `100.64.x.x`. Outbound traffic is translated to the node's IP (SNAT) or by a private NAT gateway.

**How traffic finds the right ENI**

| Direction | Mechanism | Set up by |
| --- | --- | --- |
| **Into a pod** (from the VPC) | The VPC knows which ENI owns the pod IP and delivers it there. The host route `podIP dev eniXXXX` then sends it down the pod's cable | `ipamd` (registers the IP), `aws-cni` (writes the route) |
| **Out of a pod on the primary ENI** | The main routing table sends it out of `ens5` | Default host routing |
| **Out of a pod on a secondary ENI**, to the VPC | `ip rule from podIP to <VPC CIDR> lookup <table N>`, where table N sends it out of `ens6`. Needed because the VPC drops packets that don't leave through the ENI that owns the source IP (source/destination check) | `aws-cni` (the rule), `ipamd` (the per-ENI table) |
| **Out of a pod, to outside the VPC** | iptables SNAT (`AWS-SNAT-CHAIN-0`) rewrites the source to the **primary ENI's primary IP**, because an IGW only translates primary IPs. Written once at node boot, since it's a per-node rule. Off when `AWS_VPC_K8S_CNI_EXTERNALSNAT=true` (a NAT gateway translates instead) | `ipamd` |

**Route vs `ip rule`**

*   A **route** matches on **destination**: "which cable leads to this pod?" It handles traffic coming in.
*   An **`ip rule`** matches on **source**: "which ENI must this pod's traffic leave through?" It handles traffic going out.

```
Node (us-east-1a)
 ├─ ens5  primary ENI    primary IP = node IP     + secondary IPs → pods A, B
 │                                                 (not with custom networking)
 ├─ ens6  secondary ENI  primary IP = ENI's own   + secondary IPs → pods C, D
 │        (subnet from ENIConfig when custom networking is on)
 │        └─ ip rule: traffic from C, D to the VPC leaves via ens6
 ├─ eniAAA … eniDDD      veth host ends, one per pod (not AWS ENIs)
 └─ aws-node pod → ipamd: attaches ENIs, warm pool, SNAT rules, reads ENIConfig

 Pod → internet: SNAT to ens5's primary IP → IGW / NAT gateway
 VPC → pod:      VPC finds the owning ENI → host route podIP dev eniXXXX → pod eth0
```