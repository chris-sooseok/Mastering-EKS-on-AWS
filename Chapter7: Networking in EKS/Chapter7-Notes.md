# Networking in EKS

K8s isn't prescriptive about external networking. This means it is possible to use multiple network **plugins** and **configurations** in K8s to meet security, latency, and operational requirements.

> [!note] K8s isn't prescriptive
> 
> This means that K8s sets the rules for networking, but doesn't build it. A plugin builds the actual network. Then, you pick the plugin and configure it to suit your needs.
> 
> What k8s does and doesn't specify:
> 
> | Kubernetes defines | Plugins defines |
> | --- | --- |
> | **The** [[#^btr907\|network model]]: every pod gets its own IP, and pods reach each other without NAT | How pod IPs are allocated |
> | **The interface**: [[#^fyi789\|CNI]] and the ADD/DEL | How packets travel between nodes (native routing, overlay, eBPF) |
> | **NetworkPolicy**, as an API object only | Who enforces the policies, if anyone |
> 
> **Network plugins**: the implementations
> 
> *   CNI plugins are programs that implement the model, for example:
>     *   **Amazon VPC CNI (the EKS default)**: pods get real VPC IPs;
>     *   **Calico**: overlay or BGP (Border Gateway Protocol) routing, plus strong NetworkPolicy support;
>     *   **Cilium**: an eBPF data plane that can replace `kube-proxy`, with built-in observability.
> *   "Multiple" plugins mean any of these:
>     *   [[#^pyr968|Chaining]];
>     *   **Multus**: a pod gets more than one interface other than `eth0`.
> 
> **Configurations:** the settings within a plugin
> 
> *   For the AWS VPC CNI, these are:
>     *   prefix mode;
>     *   custom networking (`ENIConfig`);
>     *   SNAT on or off;
>     *   IPv6;
>     *   security groups for pods;
>     *   its own NetworkPolicy enforcement.
> *   Other plugins offer choices such as overlay vs. native routing, encryption (WireGuard or IPsec), and the iptables vs. eBPG data plane.
> 
> > [!note] Chaining plugins
> > 
> > Chaining is a several plugins in a row working on one interface (**virtual network card** inside the pod's network namespace `eth0`). Chaining is a general CNI mechanism, not something only used for mixing vendors. Any `.conflist` file is a **chain**, and the AWS VPC CNI's own conflist already chains several plugins. ^pyr968
> > 
> > *   A `.conflist` file has a plugins array, and each entry is a separate executable in `/opt/cni/bin`.
> > *   On `ADD`, the runtime calls them in order. Each plugin receives the previous plugin's result (`prevResult`) and can build on it.
> > *   On `DEL`, it calls them in reverse order, so each plugin's work is undone in the opposite order it was done.
> > *   The first entry is usually the **main plugin**, which **creates the interface and assigns the IP**. The ones after it adjust what the main plugin built.
> > 
> > So the AWS VPC CNI as a product is a few plugin binaries that AWS ships together:
> > 
> > | Plugin | Who wrote it | Job |
> > | --- | --- | --- |
> > | `aws-cni` | AWS | **Main plugin**: Handles veth pair, IP from `ipamd`, routes, static ARP entry |
> > | `egress-cni` | AWS | Gives pods egress to the other IP family (IPv4 from an IPv6 cluster, or the reverse). It does nothing unless that's enabled |
> > | `portmap` | CNI project (reference plugin) | Adds DNAT rules for `hostPort`, so `nodeIP:hostPort` reaches the pod. AWS didn't write its own host-port feature. |
> > 
> > A flow of how chaining works on `ADD`:
> > 
> > ```
> > ADD → aws-cni → egress-cni → portmap  →  eth0 (one interface, adjusted by each step)
> > ```
> > 
> > *   Only the main plugin creates an interface. The rest modifies that same interface (rules, routes, policy).
> > 
> > **Chaining another vendor's plugin uses the same mechanism**
> > 
> > *   Running Cilium in "chaining mode" on EKS, for example, just adds `cilium-cni` to the end of that same plugins list.
> > *   The VPC CNI still provides the IP, and Cilium adds policy enforcement on top

In this chapter, we focus on **how standard k8s Pod and cluster networking works** and then discuss the **similarities and differences in an AWS VPC**. Specifically, we cover the following:

*   [[#Understanding networking in Kubernetes]]
*   [[#Getting to grips with basic AWS networking]]
*   [[#Understanding EKS networking]]

# Understanding networking in Kubernetes

K8s is designed to be extensible, and as such it supports multiple network implementations, all of which meet a clearly defined **networking model**. K8s has some basic networking rules that all network **plugins** must follow: ^btr907

*   Every Pod get its own IP address
*   Containers within a Pod share the Pod IP address
*   Pods can communicate with all other Pods in the cluster using Pod IP address (without NAT)
*   Isolation of Pods at the network level is performed using network policies

For compliance reasaons, any K8s network implementation must be built to support the **Container Network Interface (CNI)** specification, which is a CNCF project. The CNI specification consists of **guides and libraries** for writing plugins to configure network interfaces in **containers**. There are many types and providers of CNI plugins, but they all allow Pods to connect to an external network and/or the allocation of Pod IP addresses.

> [!note] CNI and providers of plugins
> 
> CNI (Container Network Interface) is a standard contract for how a **container** **runtime** **asks a plugin** to set up a pod's networking. **Plugins are programs that implement that contract**. Different parties write them: the CNI project itself, cloud providers, and networking vendors.
> 
> **What CNI is**: ^fyi789
> 
> 1.  A CNCF (Cloud Native Computing Foundation) project is made up of:
>     *   a spec (the contract);
>     *   libraries for writing plugins;
>     *   a small set of reference plugins.
> 2.  The contract is small. **A plugin is just an executable** that the runtime calls with:
>     *   an operation: `ADD` (set up networking), `DEL` (tear it down), `CHECK`, or `VERSION`;
>     *   the pod's network namespace path and container ID;
>     *   a JSON config.
> 3.  The CNI plugin lives on every node in two places:
>     *   its config in `/etc/cni/net.d/`;
>     *   its binaries in `/opt/cni/bin/`.
>     *   **Who actually calls it:** the container runtime (`containerd` or `CRI-O`), when the kubelet asks it to create the pod sandbox.
> 4.  Where CNI itself shows up:
>     *   **As a document**: spec which describes the contract.
>     *   **As library code built into the runtime**: containerd includes the **CNI library** (`libcni` / `go-cni`). That's how it knows to read `/etc/cni/net.d`, run the binary, and pass `CNI_COMMAND`, `CNI_NETNS` and the rest.
>     *   Neither of these is a separate thing installed on the node.
> 
> **Who provides CNI plugins**:
> 
> | Provider | Examples |
> | --- | --- |
> | **CNI project** (reference plugins) | Providing interfaces for `bridge`, `host-local` (IPAM: IP address management), `loopback`, `portmap`, `bandwidth`: building blocks other plugins reuse |
> | **Cloud providers** | **Amazon VPC CNI** (EKS), Azure CNI (AKS), GKE Dataplane V2 (built on Cilium) |
> | **Open-source projects and vendors** | **Calico** (Tigera), **Cilium** (Isovalent, now Cisco), Flannel, Antrea (VMware) |
> | **Meta-plugins** | **Multus**: one pod can have multiple interfaces |
> 
> *   K8s itself ships no CNI plugin. That's the "not prescriptive" point.
> *   On EKS, AWS provides the VPC CNI plugin as a managed add-on. It runs as the `aws-node` **DaemonSet** in `kube-system`.
> 
> Check it on your cluster:
> 
> *   `kubectl get ds aws-node -n kube-system` shows the VPC CNI running on each node.

> [!note] aws-node DaemonSet in kube-system
> 
> `aws-node` is how the VPC CNI plugin gets onto your nodes and keeps running there. It's a DaemonSet, so there's exactly one `aws-node` pod on every node. ^lil967
> 
> *   The pod runs with special privileges:
>     *   `hostNetwork: true`: it sues the node's own network, not a pod IP;
>     *   **privileged mode**: it can change the node's routes, iptables rules and ENIs.
> *   Its containers:
> 
> | Container | Role |
> | --- | --- |
> | `aws-vpc-cni-init` (init container) | Copies the plugin binaries (`aws-cni`, `egress-cni`, `portmap`…) into `/opt/cni/bin/` and sets kernel settings |
> | `aws-node` | Runs `ipamd` and writes `/etc/cni/net.d/10-aws.conflist` |
> | `aws-eks-nodeagent` | The network policy agent. It enforces NetworkPolicy with eBPF, when that's enabled |
> 
> *   What it does:
>     *   **Installs the CNI on the node**: the binaries and the conflist.
>     *   **Manages IPs through** `ipamd`:
>         *   keeps the warm pool of secondary IPs or prefixes;
>         *   calls EC2 APIs such as `AttachNetworkInterface` and `AssignPrivateIpAddress`;
>         *   frees IPs after pod are deleted;
>     *   **Answers** `aws-cni`: when containerd runs `aws-cni` binary for an `ADD`, the binary asks `ipamd` for an IP over gRPC on `localhost:50051`.
>     *   **Sets up networking**: SNAT iptables rules, and ip rule entries for secondary ENIs.
>     *   **Exposes metrics and logs**: metrics on port 61678, logs in `/var/log/aws-routed-eni` on the node.

Before we five into networking specifically for EKS, **it's important to understand how networking generally works in k8s as most CNI implementations in K8s follow below network implementation pattern**.

# Network implementation in Kubernetes

Containers in a Pod share a network namespace, which means they share the **same IP address, network port space, and Ethernet inferface**. The following diagram illustrates Pod-to-Pod connectivity within a node and across nodes in the same cluster.

![](images/Screenshot-2026-12-05-at-5.41.43-PM.png)

K8s network communication happens in several ways, depending on the sources and destinations.

*   Each Pod has a corresponding interface (`veth`) in the **root network namespace** of the host, as well as its own interface (`eth0`) in **its** **network namespace**. This is known as a veth pair, which acts as a **virtual network cable** between the Pod network namespace and the host networking, which **has the actual Ethernet interface**. Pods that want to talk to each other **use the cluster DNS to resolve a service name to an IP address**, and the **ARP protocol to map the IP address to a Pod Ethernet address.** ^qns866
*   If the Pod is on another node, the cluster DNS resolves the IP address. In cases where the ARP request fails, the packet is routed out of the host to the network where it hoefully finds a route to the target IP address.

> [!note] Using cluster DNS to resolve a service name to an IP address, and the ARP protocol to map the IP address to a Pod Ethernet address
> 
> **There are three stages:**
> 
> 1.  The pod asks DNS for the name.
> 2.  CoreDNS already knows the answer because it watches the API server.
> 3.  ARP finds the next hop, so the packet can actually leave the pod. This stage works **differently** in EKS than this book's generic example.
> 
> **Stage 1: How a pod resolves a Service name**
> 
> 1.  The **kubelet** sets up DNS in every pod. For example, for the `restaurant-service` pod in `restaurant` namespace (default `dnsPolicy: ClusterFirst`), it writes this `/etc/resolv.conf` into the pod:
> 
> ```sh
> nameserver 172.20.0.10          # ClusterIP of the kube-dns Service
> search restaurant.svc.cluster.local svc.cluster.local cluster.local ...
> options ndots:5
> ```
> 
> *   `nameserver` is the ClusterIP of the `kube-dns` Service, which fronts the CoreDNS pods. On EKS it's either `10.100.0.10` or `172.20.0.10`, depending on the cluster's Service CIDR.
> *   `search` lists the suffixes to try. The first one is the caller's own namespace (`restaurant`), not the target's.
> *   `ndots:5` means that a name with fewer than 5 dots is tried with each search suffix first.
> 
> 2.  The app calls `payment-service.payment`. It has 1 dot (fewer than 5), so the resolver tries each suffix in order:
>     *   payment-service.payment.restaurant.svc.cluster.local ❌ (no such name)
>     *   payment-service.payment.svc.cluster.local ✅ (found)
> 3.  The DNS query goes to `172.20.0.10:53`. That address is itself a Service ClusterIP, so the node's **kube-proxy** rules redirect (DNAT) the query to one of the CoreDNS pods.
> 4.  CoreDNS answers with the ClusterIP of `payment-service`, for example `172.20.78.52`. Stage 2 is how CoreDNS knows the IP.
> 5.  The app opens a connection to `172.20.78.52`. On the way out, the node's kube-proxy rules DNAT it again, this time to one real `payment` pod IP, for example `10.0.101.236`. Stage 3 is how that packet physically travels.
> 
> Name formats, from the `restaurant-service` pod (namespace `restaurant`):
> 
> | Target | Name to use | What happens |
> | --- | --- | --- |
> | `menu-service` in `restaurant` (same namespace) | `menu-service` ✅ | First suffix → `menu-service.restaurant.svc.cluster.local` |
> | `payment-service` in `payment` | `payment-service` ❌ | First suffix → `payment-service.restaurant.svc.cluster.local`, which doesn't exist. All suffixes fail |
> | `payment-service` in `payment` | `payment-service.payment` ✅ | Second suffix → `payment-service.payment.svc.cluster.local` |
> | `payment-service` in `payment` | `payment-service.payment.svc.cluster.local` ✅ | Full name. It still has fewer than 5 dots, so the suffixes are tried first (wasted lookups) unless you add a trailing dot |
> 
> > [!note] Short names and namespaces
> > 
> > A Service's full name is `name.namespace.svc.cluster.local`, for example `payment-service.payment.svc.cluster.local`. Pods can use short names because their resolver (DNS client) auto-completes them with the pod's **own** namespace. That's why `menu-service`, which is in the same namespace, works from the `restaurant-service` pod, but `payment-service` doesn't because it gets completed as `payment-service.restaurant…`. To reach another namespace, you include `payment` namespace like `payment-service.payment`. The resolver counts dots to decide whether to auto-complete: fewer than 5 means "try auto-complete first".
> 
> **Stage 2: How CoreCNS knows the IP**
> 
> 1.  CoreDNS watches the API server. Its built-in k8s plugin watches Services and EndpointSlices, the same objects **kube-proxy** watches.
> 2.  It builds the DNS records in memory, with no zone files written by hand:
> 
> ```
> | Query                                                      | Answer                              |
> |------------------------------------------------------------|-------------------------------------|
> | payment-service.payment.svc.cluster.local (normal Service) | The Service's ClusterIP             |
> | Same name, headless Service (clusterIP: None)              | The pod IPs from its EndpointSlices |
> | _http._tcp.payment-service.payment.svc.cluster.local (SRV) | Port and target for named ports     |
> ```
> 
> 4.  Timing:
>     *   You create a Service, and the API server assigns its ClusterIP from the Service CIDR.
>     *   CoreDNS sees the new object and serves the record within seconds.
>     *   When the Service is deleted, the record disappears.
> 5.  Other names are forwarded. For names **outside** the cluster, such as amazon.com, the `Corefile` line `forward . /etc/resolv.conf` sends the query to the node's upstream resolver. In a VPC, that's the Amazon-provided DNS, at the VPC base address +2.
>     *   The `Corefile` lives at `coredns` ConfigMap in `kube-system`. On EKS, CoreDNS runs as a Deployment, usually 2 replicas, installed as an EKS add-on.
> 
> **Stage 3: How ARP gets the packet moving**
> 
> What ARP (Address Resolution Protocol) does:
> 
> *   A packet needs a MAC address (Ethernet address) to be sent on a link.
> *   ARP asks "who has IP X?" on the local link, and the owner replies with its MAC.
> *   ARP only ever finds the next hop on the local link. It never looks up a destination several hops away.
> 
> Which next hop that is depends on the CNI plugin:
> 
> *   **The book's generic model**: a bridge-based CNI
>     *   Destination pod on the same node:
>         *   All pods on the node connect to one Linux bridge (`bridge0`), which works like a switch.
>         *   Pod A ARPs "who has `10.1.1.5`?", Pod B's interface answers with its MAC.
>         *   The frame crosses the bridge to pod B. This is what the book means by "map the IP address to a Pod Ethernet address" in [[#^qns866|↗]]..
>     *   Destination pod on another node:
>         *   The IP isn't on the bridge, so **pod A ARPs for its** **default gateway** (the bridge's IP) instead.
>         *   The host receives the packet and routes it out to the network, where the other node accepts it for its pod range.
> *   **EKS (Amazon VPC CNI)**: no bridge, and the pod never ARPs for other pods
>     1.  Every pod gets the same **fake default gateway**: `default via 169.254.1.1 dev eth0`. [[#^kaz611|↗]] 
>         *   `169.254.1.1` is a link-local address that no real device owns.
>     2.  The VPC CNI pre-fills the pod's ARP table with a static (permanent) entry: `169.254.1.1` -> MAC of the host-side end of this pod's `veth`.
>     3.  So every packet the pod sends, **whether to another pod, a ClusterIP, or the internet**, is framed straight to its own `veth` on the host. No ARP broadcast happens.
>     4.  The host takes over:
>         *   netfilter rules (written by kube-proxy) DNAT a ClusterIP destination to a real pod IP;
>         *   a route lookup then picks the path:
>             *   **Destination pod on the same node**: the CNI's host route (`10.0.100.170 dev eniXXXX`) sends it into that pod's `veth`;
>             *   **Destination pod on another node:** the packet goes out through the node's ENI. Pod IPs are real VPC IPs, registered as secondary IPs on the destination node's ENI, so the VPC delivers it directly to that ENI.
>     5.  On the destination node, a host route sends the packet into the target pod's veth, and it arrives on the pod's `eth0`.
> 
> > [!note] fake default gateway
> > 
> > `default`: Any destination with no more specific route, i.e. 0.0.0.0/0, which is everything ^kaz611
> > 
> > `via 169.254.1.1`: send it to this next hop (the fake gateway)
> > 
> > `dev eth0`: out through the pod's `eth0`
> 
> > [!note] eniXXXX
> > 
> > `eniXXXX` is the host-side end of the pod's veth pair. It lives on the node, in the node's root network namespace, not inside the pod.
> > 
> > *   The route `10.0.100.170 dev eniXXXX` means: "to reach this pod IP, push the packet into this cable." The packet comes out on the pod's `eth0`.
> > *   The route itself is in the node's main routing table. `aws-cni` added it during `ADD`.
> > 
> > **A common confusion**: It is not an AWS ENI.
> > 
> > |   | `eniXXXX` | AWS ENI (Elastic Network Interface) |
> > | --- | --- | --- |
> > | What | A Linux virtual interface (veth) | A real VPC network card attached to the EC2 instance |
> > | How many | One per pod | A few per node (limited by instance type) |
> > | Seen on the node as | `eni1a2b3c4d5e6@if3` | `eth0`, `eth1`… or `ens5`, `ens6`… |
> > | Visible in the AWS console | ❌ | ✅ |
> > 
> > The "eni" prefix is only a naming choice.
> 
> > [!note] Routes and ARP entries
> > 
> > Routes and ARP entries
> > 
> > *   Decides where packets go (`default via 169.254.1.1`, plus the staic ARP entry).
> > *   They live in the kernel's in-memory tables for the pod's network namespace (the routing table and neighbour/ARP table). They aren't files.
> > *   The CNI plugin (`aws-cni`) builds them during ADD.
> > *   You can see them through `ip route` and `ip neigh` (read-only views exist at `/proc/net/route` and `/proc/net/arp`.
> > 
> > 1.  `resolv.conf` tells the app who to ask for a name (the CoreDNS ClusterIP).
> > 2.  The routing table then tells the kernel how to send that DNS query, and every other packet: through `169.254.1.1` (fake gateway), which means to the host.
> 
> **Why EKS does it this way:**
> 
> *   There's no bridge to manage.
> *   Every packet goes through the host's routing and netfilter, so kube-proxy rules, NetworkPolicy and security groups for pods are always applied.
> *   Delivery between nodes is plain VPC routing.

> [!note] eth0
> 
> `eth0` is not namespace, it is the veth.
> 
> *   The network namespace is the pod's private network "room": its own interfaces, IPs, routing table, ARP table, iptables, and ports.
> *   `eth0` is one interface inside that room.
> *   `eth0` isn't paired with a veth. It is one send of the veth pair. `eniXXXX` is the other end, on the node.
> 
> ```
> Pod network namespace (the room)        Node
>   lo    (127.0.0.1)
>   eth0  (10.0.100.170) ══ veth pair ══ eniXXXX ── node routing / netfilter ── node ENI ── VPC
> ```
> 
> It lives in the node's Linux kernel, assigned to the pod's network namespace.
> 
> One kernel, many namespaces:
> 
> *   Each node runs one Linux kernel. 


The CNI ingregrates with kubelet, which is **the primary K8s agent** that runs on all worker nodes. When a new Pod is created, it doesn't have a network interface. The kubelet will send an ADD command to the CNI, which is then responsible for the following:

1.  Inserting a network interface into the Pod network namespace (`eth0`)
2.  Making any necessary changes on the host such as creating the `veth` interface and attaching it to the `Birdge0` and the `eth0` interfaces
3.  Assigning an IP address to the interface and setting up the relevant routes

> [!note] CNI and kubelet
> 
> The kubelet decides that a pod should exist on its node and asks for it to be built. The CNI plugin builds only the networking port. Between them sits a third piece: the **container runtime**, which today is what actually calls the CNI.
> 
> **kubelet**
> 
> The kubelet is the K8s agent on every worker node. It's a system service (a `systemd` unit), not a pod, and it's the node's link to the control plane.
> 
> | Job | What it does |
> | --- | --- |
> | **Registers the node** | Creates the Node object in the API server and sends regular heartbeats (node leases) |
> | **Watches for pods** | Watches the API server for pods the **scheduler** assigned to _this_ node |
> | **Makes them real** | Asks the container runtime to create the pod sandbox and start the containers |
> | **Sets up the pod's environment** | Mounts volumes, injects Secrets and ConfigMaps, writes `/etc/resolv.conf` |
> | **Keeps them healthy** | Runs liveness, readiness and startup probes; restarts failed containers |
> | **Reports status** | Writes the pod's phase, conditions and **pod IP** back to the API server |
> | **Enforces resources** | Applies CPU and memory limits through cgroups, and evicts pods under node pressure |
> 
> What it doesn't do:
> 
> *   It doesn't run containers itself. That's the runtime's job.
> *   It doesn't build networking. That's the CNI plugin's job.
> 
> **The three components and what each one does**
> 
> | Component | Role | On EKS |
> | --- | --- | --- |
> | **kubelet** | The decision-maker: "this pod must run here" | `kubelet` systemd service |
> | **Container runtime** | The builder: creates namespaces, pulls images, runs containers, **calls the CNI** | **containerd** |
> | **CNI plugin** | The network builder: interface, IP, and routes | **Amazon VPC CNI**: the `aws-cni` binary plus the `ipamd` daemon (AWS-specific IPAM), deployed by the `aws-node` DaemonSet. This is also mentioned under [[#^lil967\|↗]] |
> 
> **What happens when a pod is created on EKS**
> 
> 1.  The scheduler picks a node and sets `spec.nodeName` on the pod.
> 2.  The kubelet on that node sees the pod though its watch on the API server.
> 3.  The kubelet calls the runtime with CRI (Container Runtime Interface) `RunPodSandbox`: "build a sandbox for this pod."
> 4.  containerd creates the sandbox: a tiny pause container that holds a new, empty **network** **namespace**.
> 5.  containerd runs the CNI plugin with `ADD`. It reads `/etc/cni/net.d/10-aws.conflist` and executes `/opt/cni/bin/aws-cni`, passing:
>     *   `CNI_COMMAND=ADD`: the operation to perform. `ADD` sets up the pod's network
>     *   `CNI_NETNS`: the path to the pod's new network namespace, e.g. `/var/run/netns/cni-1234...`. It tells the plugin where to put the interface.
>     *   `CNI_CONTAINERD`: a unique ID for the pod sandbox. The plugin uses it to track which IP belongs to which pod, so a later `DEL` can release the right one.
>     *   `CNI_IFNAME=eth0`: the name to give the interface inside the pod. K8s always uses `eth0`.
>     *   `CNI_ARG`: the pod's name and namespace as `K8S_POD_NAME=...;` `K8S_POD_NAMESPACE=...`. Plugins use them for logging, and the VPC CNI also uses them to apply per-pod settings such as security groups for pods.
>     *   the JSON config on stdin.
> 6.  `aws-cni` asks `ipamd` for an IP. `ipamd` keeps a warm pool of secondary IPs (or `/28` prefixes) already attached to the node's ENIs, so this is fast. `ipamd` calls the EC2 API to attach more ENIs or IPs when the pool runs low.
> 7.  `aws-cni` wires up the network.
>     *   **Interface**: creates a veth pair, moves one end into the pod's namespace and renames it `eth0`.
>     *   **Host side**: the other end stays on the host as `eniXXXX`. There's no bridge; instead it adds a host route `podIP dev eniXXXX` (plus an ip rule if the IP belongs to a secondary ENI).
>     *   **IP and routes**: puts the IP on `eth0` (as a /32), adds `default via 169.254.1.1` (fake gateway), and a static ARP entry for that gateway.
> 8.  The plugin returns a JSON result (IP, interface) to containerd, which tells the kubelet the sandbox is ready.
> 9.  The kubelet starts the app containers with CRI `CreateContainer/StartContainer`. They join the existing namespace, they all share `eth0` and the IP.
> 10.  The kubelet reports `status.podIP` to the API server. From there:
>     \* the EndpointSlice controller adds the pod once it's ready;
>     \* kube-proxy and CoreDNS picks it up.
> 
> When the pod is deleted, the same chain runs DEL: the veth and routes are removed, and `ipamd` returns the IP to the warm pool after a short cooldown.
> 
> **Why it works this way**
> 
> 1.  Separation of concerns. Each piece does one job and can be replaced on its own:
>     *   the kubelet handles pod lifecycle;
>     *   the runtime handles containers;
>     *   the CNI handles the network.
> 2.  Standard interfaces keep K8s "not prescriptive"
>     *   K8s ships no networking code for AWS, Azure or Calico. Any vendor that implements the CNI spec plugs in.
>     *   The same goes for runtimes through CRI.
> 
> **Two corrections to the book's wording**
> 
> 1.  "The kubelet will send an `ADD` command to the CNI": today it's containerd that executes the plugin. The kubelet triggers it through CRI.
> 2.  "Attaching it to the `Bridge0`": that's the generic bridge CNI. The VPC CNI uses per-pod host routes, not a bridge.







Kubernetes adds further abstraction on top of the basic Pod networking. A Kubernetes cluster allows multiple replicas of the same Pod to be deployed across multiple hosts and allows ingress traffic to be routed to any one of those hosts. There are different types of service; we will focus on a NodePort service for this example. When a service is created, it will select (typically) Pods based on a label. It creates a new DNS name, virtual IP (ClusterIP), assigns a dynamic port on each node, and keeps a map of which nodes are hosting which Pods with the label defined in the service specifcation. This is shown in the following diagram:

![](images/Screenshot-2026-12-06-at-6.00.30-PM.png)

As traffic arrives at the service (using the service DNS name or host:dynamic port combination), iptables or IP Virtual Server (IPVS) are used to rewrite the request service address to a relevant Pod address (under the control of kube-proxy) and then the basic Pod networking rules are applied as described previously. In the case of service 1, traffic can be sent to each node and the destination will be rewritten to the Pod running on that node. In the case of service 2, traffic arriving at node 3 has no local Pod, so traffic will be sent to either node 1 or node 2.

By default, traffic will be source NAT’d from node 3, so traffic always flows in and out of node 3 irrespective of where the Pods are located. The Kubernetes network proxy (kube-proxy) runs on each node and is responsible for managing services and the requests (including SNAT) and load balancing for the Pods.

> [!note] kube-proxy
> 
> kube-proxy turns Service objects into kernel rules. It's the translator between what you declared in the API ("Service X -> those pods") and what the node's kernel does with each packet. It sets things up but never thoughts the traffic itself.
> 
> The four players:
> 
> | Player | What it holds or does |
> | --- | --- |
> | **Service** | Your declaration: ClusterIP, ports, NodePort, selector |
> | **EndpointSlice** | The current list of Ready pod IP:ports matching that selector, kept up to date by a controller |
> | **kube-proxy** (one per node) | Watches both objects and writes rules into the node's kernel |
> | **Kernel** (iptables or IPVS, IP Virtual Server) | Applies those rules to every packet: matches, picks a pod, rewrites the address |
> 
> 1.  You create a Service. The API server assigns a ClusterIP and a NodePort for NodePort or LoadBalancer.
> 2.  The endpoint list is filled. The EndpointSlice controller finds Ready pods matching the selector and writes their IPs into an `EndpointSlice`.
> 3.  kube-proxy reacts on every node. Each copy sees the new Service and EndpointService and writes rules saying:
>     *   "ClusterIP:port -> pick one of \[pod IPs\]"
>     *   "NodeIP:NodePort -> pick of \[pod IPs\]"
> 4.  A packet arrives through one of the two entrances:
>     *   service DNS name: CoreDNS returns the ClusterIP, and the client pod sends to it;
>     *   host:dynamic port: an external cleint or NLB sends to NodeIP:NodePort.
> 5.  The kernel rewrites it. The packet matches a rule, the kernel picks one pod at random from the list, and DNATs to podIP:targetPort. It adds SNAT if the pod is on another node and the policy is `Cluster`. conntrack remembers the change for the reply.
> 6.  Normal pod networking takes over. The packet is routed to the pod UP:
>     *   same node: host route -> veth -> pod;
>     *   other node: VPC -> that node's ENI -> veth -> pod
> 7.  The reply comes back, and conntrack reverses the rewrite automatically.
> 
> ```
> API server ── Service + EndpointSlice ──watch──▶ kube-proxy (every node)
>                                                     │ writes rules
>                                                     ▼
>  packet → [ClusterIP:80 or NodeIP:NodePort] → kernel rule → DNAT → podIP:targetPort → pod
> ```
> 
> **Keeping the rules up to date**
> 
> *   A pod dies, scales up, or fails readiness -> the EndpointSlice changes -> kube-proxy rewrites the rules on every node.


![](images/Screenshot-2026-12-06-at-5.42.29-PM.png)

1.  The traffic is received on node 3 from the client (`10.2.3.4`) for the service exposed on nodeport service port `3124` (this port should've been any number between `30000-32767`).
2.  kube-proxy will perform the SNAT, mapping the source IP (`10.2.3.4:49152`) to the local node's Ethernet address  (`10.1.1.3:49456`). and using DNAT to map a service address(`10.1.1.3`) to a Pod UP address (`10.1.1.4`). 
    *   The white box is kube-proxy's memory of that change: "my port `49456` belongs to client `10.2.3.4:49152`." It needs this for the reply.
3.  The packet is sent to node 1 (as this will response to the ARP request for the Pod IP address). The K8s endpoint, which contains the IP addresses of any Pods that match the service selector, is used to send the packet to the Pod.
4.  The Pod response is sent back to node 3 (based on the source IP address) and then mapped back to the cleint based on the source port mapping maintained by kube-proxy.

> [!note] ARP Request
> 
> Generic network
> 
> *   Node 3 ARPs "who has `10.1.1.4`?", and node 1 answers because the pod sits behind it. Node 3 sends the frame to node 1, and node 1 passes it through the veth into the pod.
> 
> AWS VPC
> 
> *    there's no real ARP broadcast. The VPC already knows `10.1.1.4` is a secondary IP on node 1's ENI, registered by the VPC CNI, and delivers it there.

> [!note] Why the SNAT is needed
> 
> Without SNAT, the pod would reply directly to the client from `10.1.1.4`. But the client sent its request to `10.1.1.3`, so it would ignore a reply from an address it never contacted. SNAT forces the reply back through node 3, which can undo the address changes.

> [!note] Why above scenario would even happen
> 
> It happens when the Service uses `External Traffic Policy: Cluster`, which is the default.
> 
> With that settings:
> 
> *   Traffic can arrive at a node without destination pod running. That happens when a client hits that node's IP directly, or a load balancer sends traffic there. With `Cluster`, every node passes the health check, so the load balancer uses all of them.
> 
> You can see an example of `Cluster` field being used in [[Chpater4-Notes#Using an AWS Load Balancer]]. However, the field in that example is set to `Local`, meaning only nodes that has a controller pod running will receive the request.


# Getting to grips with basic AWS networking

![](images/Screenshot-2026-12-11-at-2.29.09-PM.png)

A VPC is a regional construct that is defined by an IP CIDR range such as `10.1.0.0/16`. Subnets are assigned from a VPC and map to one AZ. Services that have an IP address, such as EKS, are assigned to a subnet (or group of subnets) and the AWS platform will assign an available IP address from the subnet range and create an **Elastic Network Interface (ENI)** in that subnet for the service (e.g. look at [[#Understanding EKS basic networking]]). In most AWS VPCs, RFC 1918, that is private, addressing is used, which means VPC CIDR ranges are drawn from the following subnets:

*   `10.0.0.0` - `10.255.255.255` (`10/8` prefix)
*   `172.16.0.0` - `172.31.255.255` (`172.16/12` prefix)
*   `192.168.0.0` - `192.168.255.255` (`192.168/16` prefix)

In addition, the VPC can now use non-RFC1918 addresses  , those in the `100.64.0.0/10` and `198.19.0.0/16` ranges . In large enterprises, these ranges are shared across the existing data centers and offices, so a small range of addresses are typically given to the AWS platform, which is then shared across multiple VPCs and AWS services including EKS. It is possible to add additional IP ranges to a VPC, that is, secondary addressing, but not to change the ranges once they have been set. In above example, an additional range `100.64.0.0/10` has been added and three additional subnets created from that range. Within a VPC, any IP range, primary or secondary, is routable. A host on subnet `10.1.1.0/24` can route to any other subnet including `100.64.0.0/16`; however, AWS Security Groups and/or Network Access Control List control which systems can communicate with which other systems.

Three additional services are needed to allow access to and from the internet:

*   Internet Gateway (IGW)
    *   Allows mapping between public IP addresses and the VPC addresses (ingress and egress traffic)
*   NAT Gateway (NATGW)
    *   Uses IGW to provide outbound access only and is used when applications/systems need to access public AWS APIs or public services such as Docker Hub to pull container images, but don't want to be accessed by anything on the internet.
    *   Private NATGWs are also possible, which simply involves a NAT of a private subnet to a private address without without any relationship to an IGW. This is used to translate between a range that is being reused elsewhere (on-premises or in another part of the AWS cloud) or is not being routed on premises.
*   Transit Gateway (TGW)
    *   Used to route between otehr VPCs (in the same or other AWS accounts) and connects to on-premises workloads and services (through a VPN or a Direct Connect private connection.

> [!note] RFC1918 and non-RFC1918
> 
> RFC1918 is the IETF standards that sets aside three IPv4 address ranges for private networks. Those addresses are never used on the public internet, so anyone can reuse them inside their own network.
> 
> *   Traffic from these addresses has to be NATed to a public IP before it can go out. That's what a NATGW or IGW does.
> *   Every company can have its own `10.x.x.x`, which is why they **overlap** when networks get connected.
> *   Enterprises have built on RFC1918 for decades. Data centers, offices, and VPNs already use most of  `10.0.0.0/8` and often `172.16.0.0/12`. 
> *   That's why AWS only gets "a small range". The network team gives the cloud a small slice of the RFC1918 space that's still free, for example a few `/16`s, and every VPC and service, including EKS, has to share it.
> *   non-RFC1918 is the answer to that shortage. `100.64.0.0/10` and `198.19.0.0/16` are usually not used on-prem, which is exactly why they're useful as extra pod space.
> 
> Non-RFC1918 is other non-internet space that's rarely usedm which makes it handy when RFC1918 runs out.

> [!note] Secondary addressing


# Understanding EKS networking

EKS is a managed service, and the controle plane is managed by AWS in a separate VPC. The two main networking questions you need to ask when configuring your cluster are: how to I access the API endpoint from kubectl (and other) clients? And how are my Pods acessed or access other systems? We covered public and private endpoints in [[Chapter6-Notes]], so for the remainder of this chapter, we will focus on Pod networking. Let's start with a baisc EKS deployment, a private cluster with two EC2 instances in a node group. The cluster has been configured to connect to two private VPC subnets

## Understanding EKS basic networking

![](images/Screenshot-2026-12-11-at-4.01.21-PM.png)

You can see four interfaces (ENIs) — one for each of the worker nodes, and two for the EKS cluster — along with a private hosted zone that maps the server's name to those two cluster ENIs. There are also two security groups, one for the worker nodes and one for EKS controle plane/APIs. Currently, this is all default AWS platform behavior. Each of the ENIs has been assigned an IP address from the subnet it is attached to. The security groups will reference each other and allow access between the worker nodes and API.

EKS is deployed with the AWS VPC CNI as the default CNI for the cluster. Other CNIs can be used, some of which will be described in Chapter 9 <span class="comment"></span><!--comment 2026-12-11: link this later-->. The **vpc-cni** works in conjunction with the kubelet agent to request and map an IP address from the VPC to the ENI used by the host and then assign it to the Pod. The number of EC2 ENIs and therefore the number of IP addresses that can be assigned to Pods is limited per EC2 instance type. For example, a **m4.4xlarge** node can have up to 8 ENIs, and each ENI can have up to 30 IP addresses, which means you can theoretically support up to 120 addresses per that type of worker node.

The advantage of this approach is that the Pod is a first-class citizen in an AWS VPC. There is no difference between the Pod and an EC2 instance; Pod networking behaves exactly as described in this chapter. Another benefit is when traffic leaves the node: traffic can be routed to and controlled through the same AWS network gateways and controles, used by all the other services in AWS.

The disadvantage to this approach is that the EKS cluster, given the ephemeral nature of Pods/containers, can quickly eat all your available subnet addresses, preventing you from deploying new Pods and/or other AWS services such as RDS. This is particularly problematic if you have small VPC or subnet IP ranges. There are several approaches to mitigate this issue

> [!note] Pod is a first-class citizen
> 
> This means the VPC treats a pod like any other resource in it, such as an EC2 instance. A pod gets a real IP address from your VPC subnet, rather than a private address that only the cluster understands.


# Non-routable secondary addresses

<span class="comment"></span><!--comment 2026-12-11: so why is it even significant?-->

The concept of non-routable is to use an existing range used of premises, or ideally one of the new non-RFC1918 ranges that is not routed on premises for AWS for Pod addresses, allowing a large range to be used.

![](images/Screenshot-2026-12-11-at-4.35.53-PM.png)

In the figure, two different IP zones or routing domains are shown. In **Routing Domain 1**, the VPC itself, all IP ranges are routable, so the primary range `10.1.0.0/16`, and the secondary range `100.64.0.0/10` can both communicate with the enterprise network on `10.0.0.0/8`.

In Routing Domain 2, the secondary ranges in the VPC subnets using the `100.64.0.0/10` range are private and not routable. They use a NATGW, which means that all outbound traffic undergoes NAT based on the source address as it leaves the `100.64.0.0` subnets, so these IP addresses are never seen outside the VPC.

Any Pods assigned an address from the `100.64.x.x` rane (**Routing Domain 2**) are not reachable from the enterprise network and the TGW doesn't advertize ten routes.