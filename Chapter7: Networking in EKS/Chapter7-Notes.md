# Networking in EKS

K8s isn't prescriptive about external networking. This means it is possible to use multiple network plugins and configurations in K8s to meet security, latency, and operational requirements.

In this chapter, we focus on how standard k8s Pod and cluster networking works and then discuss the similarities and differences in **an AWS VPC**.

# Understanding networking in Kubernetes

K8s is designed to be extensible, and as such it supports multiple network implementations, all of which meet a clearly defined networking model. K8s has some basic networking rules that all **network plugins** must follow:

*   Every Pod get its own IP address
*   Containers within a Pod share the Pod IP address
*   Pods can communicate with all other Pods in the cluster using Pod IP address (without NAT)
*   Isolation of Pods at the network level is performed using network policies

For compliance reasaons, any K8s network implementation must be built to support the **Container Network Interface** **(CNI)** specification, which is a **CNCF** project. The CNI specification consists of guides and libraries for writing plugins to configure network interfaces in containers. There are many types and providers of CNI plugins, but they all allow Pods to connect to an external network and/or the allocation of Pod IP addresses.

Before we dive into networking specifically for EKS, it's important to understand how networking generally works in k8s as most CNI implementations in K8s follow below network implementation pattern.

## Network implementation in Kubernetes

A Pod can contain more than one container. Containers in a Pod share a network namespace, which means they share the same IP address, network port space, and Ethernet inferface. The following diagram illustrates Pod-to-Pod connectivity within a node and across nodes in the same cluster:

![Basic pod networking](images/Screenshot-2026-12-05-at-5.41.43-PM.png)

K8s network communication happens in several ways, depending on the sources and destinations.

*   Each Pod has a corresponding interface (`veth`) in the root network namespace of the host, as well as its own interface (`eth0`) in its network namespace. This is known as a veth pair, which acts as a virtual network cable between the Pod network namespace and the host networking, which has the actual Ethernet interface. Pods that want to talk to each other **use the cluster DNS to resolve a service name to an IP address** [[#^npn936|↗]], and the ARP protocol to map the IP address to a Pod Ethernet address [[#^stf554|↗]].
*   If the Pod is on another node, the cluster DNS resolves the IP address. In cases where the ARP request fails, the packet is routed out of the host to the network where it hoefully finds a route to the target IP address.

The CNI integrates with **kubelet**, which is the primary K8s agent that runs on all worker nodes. When a new Pod is created, it doesn't have a network interface. The kubelet will send an ADD command to the CNI, which is then responsible for the following [[#^lyr689|↗]]:

1.  Inserting a network interface into the Pod network namespace (`eth0`);
2.  Making any necessary changes on the host such as creating the `veth` interface and attaching it to the `Birdge0` and the `eth0` interfaces;
3.  Assigning an IP address to the interface and setting up the relevant route.

> [!bug]
> 
> kubelet doesn't run the CNI plugins anymore. `containerd` runs them. ^lyr689
> 
> To see how `containerd` handls this, look at [[Chapter7-Side-Notes#Phase B A pod is born (once per pod)]].

> [!note] Pods use the cluster DNS to resolve a service name to an IP address
> 
> To see how it works, look at [[Chapter7-Side-Notes#Phase C The pod talks (every request)]]. ^npn936

> [!important] ARP entry
> 
> In EKS, pods don't send ARP broadcast anymore in search of target pod's MAC address. ^stf554
> 
> For how pods handle ARP step, look at [[Chapter7-Side-Notes#Phase C The pod talks (every request)]].

> [!note] kubelet
> 
> The kubelet is the K8s agent on every worker node. It's a system service (a `systemd` unit), and it's the node's link to the control plane.
> 
> The kubelet decides that a pod should exist on its node and asks for it to be built. The CNI plugin builds only the networking port. Between them sits a third piece: the **container runtime: `containerd`**.
> 
> | kubelet Job | What it does |
> | --- | --- |
> | **Registers the node** | Creates the Node object in the API server and sends regular heartbeats (node leases) |
> | **Watches for pods** | Watches the API server for pods the **scheduler** assigned to _this_ node |
> | **Makes them real** | Asks the container runtime to create the pod sandbox and start the containers |
> | **Sets up the pod's environment** | Mounts volumes, injects Secrets and ConfigMaps, writes `/etc/resolv.conf` |
> | **Keeps them healthy** | Runs liveness, readiness and startup probes; restarts failed containers |
> | **Reports status** | Writes the pod's phase, conditions and **pod IP** back to the API server |
> | **Enforces resources** | Applies CPU and memory limits through cgroups, and evicts pods under node pressure |
> 
> **What it doesn't do**:
> 
> *   It doesn't run containers itself. That's the runtime's job.
> *   It doesn't build networking. That's the CNI plugin's job.
> 
> **Separation of concerns: each piece does one job and can be replaced on its own:**
> 
> *   the kubelet handles pod lifecycle;
> *   the runtime handles containers;
> *   the CNI handles the network.

Kubernetes adds further abstraction on top of the basic Pod networking. A Kubernetes cluster allows multiple replicas of the same Pod to be deployed across multiple hosts and allows ingress traffic to be routed to any one of those hosts [[#^rhx271|↗]]. There are different types of service; we will focus on a `NodePort` service for this example. When a service is created, it will select (typically) Pods based on a label. It creates a new DNS name (e.g. `<service>.<ns>.svc.cluster.local`), virtual IP (`ClusterIP`), assigns a dynamic port on each matching node, and keeps a map of which nodes are hosting which Pods (via `Endpoints`) with the label defined in the service specifcation. This is shown in the following diagram:

> [!important] Ingress
> 
> Remember Ingress can hold multiple Service objects by their names and route traffic based on hostname and path. Look at [[Chpater4-Notes#Using an Ingress]] for more details. ^rhx271

![Nodeport services](images/Screenshot-2026-12-06-at-6.00.30-PM.png)

As traffic arrives at the service (using the service DNS name or _host:dynamic port_ combination), **iptables** or **IP Virtual Server (IPVS)** are used to rewrite the request service address to a relevant Pod address (under the control of `kube-proxy` [[#^qhv483|↗]]) and then the basic Pod networking rules are applied as described previously. In the case of service 1, traffic can be sent to each node and the destination will be rewritten to the Pod running on that node. In the case of service 2, traffic arriving at node 3 has no local Pod, so traffic will be sent to either node 1 or node 2 [[#^qmi506|↗]].

> [!important] Service belongs to one namespace
> 
> As you can see in the figure, each service belongs to one namespace, which is set to `default` when unspecified. However, all the nodes in other namespace have access to the same set of Services across the cluster as `kube-proxy` on each node does the 9 turning Service objects into iptables in its kernel. Thus, every node knows which nodes exist and which pods they hold acorss the cluster.

> [!note] kube-proxy
> 
> kube-proxy turns Service objects into iptables in kernel. ^qhv483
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
> ```
> API server ── Service + EndpointSlice ──watch──▶ kube-proxy (every node)
>                                                         │ writes rules
>                                                         ▼
> packet → [ClusterIP:80 or NodeIP:NodePort] → Node -> kernel rule → DNAT → podIP:targetPort → pod
> ```

By default, traffic will be SNAT’d from node 3 [[#^ozk836|↗]], so traffic always flows in and out of node 3 irrespective of where the Pods are located. The Kubernetes network proxy (`kube-proxy`) runs on each node and is responsible for managing services and the requests (including SNAT) and load balancing for the Pods.

![K8s source/destination NAT](images/Screenshot-2026-12-06-at-5.42.29-PM.png)

1.  The traffic is received on node 3 from the client (`10.2.3.4`) for the service exposed on nodeport service port `3124`. [[#^iaj476|↗]]
2.  `kube-proxy` will perform the SNAT, mapping the source IP (`10.2.3.4:49152`) to the local node's Ethernet address  (`10.1.1.3:49456`), and using DNAT to map a service address(`10.1.1.3`) to a Pod UP address (`10.1.1.4`). 
    *   The white box is `kube-proxy`'s memory stored in kernel, called `conntrack`: "my port `49456` belongs to client `10.2.3.4:49152`." It needs this for the reply.
3.  The packet is sent to node 1 (as this will respond to the ARP request for the Pod IP address). The K8s endpoint, which contains the IP addresses of any Pods that match the service selector, is used to send the packet to the Pod.
4.  The Pod response is sent back to node 3 (based on the source IP address) and then mapped back to the cleint based on the source port mapping maintained by kube-proxy.

> [!bug]
> 
> Nodeport service port should be in range between `30000-32767`. ^iaj476

> [!question]Why is the SNAT needed in between pods?
> 
> Without SNAT, the pod would reply directly to the client from `10.1.1.4`. But the client sent its request to `10.1.1.3`, so it would ignore a reply from an address it never contacted. SNAT forces the reply back through node 3, which can undo the address changes. ^ozk836

> [!question]Why is the traffic sent to node 3 where target pods don't even exist?
> 
> It happens when the Service uses `External Traffic Policy: Cluster`, which is the default. ^qmi506
> 
> With that settings, traffic can arrive at a node without destination pod running. That happens when a client hits that node's IP directly, or a load balancer sends traffic there. With `Cluster`, every node passes the health check, so the load balancer uses all of them.
> 
> You can see an example of `Cluster` field being used and set to `Local` in [[Chpater4-Notes#Using an AWS Load Balancer]], meaning only nodes that has a controller pod running will receive the request.

# Getting to grips with basic AWS networking

![Basic VPC structure](images/Screenshot-2026-12-11-at-2.29.09-PM.png)

A VPC is a regional construct that is defined by an IP CIDR range such as `10.1.0.0/16`. Subnets are assigned from a VPC and map to one AZ. Services that have an IP address, such as EKS, are assigned to a subnet (or group of subnets) and the AWS platform will assign an available IP address from the subnet range and create an **Elastic Network Interface (ENI)** in that subnet for the service. In most AWS VPCs, **RFC 1918**, that is private, addressing is used, which means VPC CIDR ranges are drawn from the following subnets:

*   `10.0.0.0` - `10.255.255.255` (`10/8` prefix)
*   `172.16.0.0` - `172.31.255.255` (`172.16/12` prefix)
*   `192.168.0.0` - `192.168.255.255` (`192.168/16` prefix)

In addition, the VPC can now use **non-RFC1918 addresses**, those in the `100.64.0.0/10` and `198.19.0.0/16` ranges . In large enterprises, these ranges (especially RFC1918) are shared across the existing data centers and offices, so a small range of addresses are typically given to the AWS platform, which is then shared across multiple VPCs and AWS services including EKS. It is possible to add additional IP ranges to a VPC, that is, **secondary addressing**, but not to change the ranges once they have been set. In above example, an additional (secondary) range `100.64.0.0/16` has been added and three additional subnets created from that range. Within a VPC, any IP (CIDR) range, primary or secondary, is routable: a host on subnet `10.1.1.0/24` can route to any other subnet including `100.64.0.0/16`; however, AWS Security Groups and/or Network Access Control List control which systems can communicate with which other systems.

> [!note] RFC1918 and non-RFC1918
> 
> **RFC1918** is the IETF standards that sets aside three IPv4 address ranges for private networks. Those addresses are never used on the public internet, so anyone can reuse them inside their own network.
> 
> *   Traffic from these addresses has to be NATed to a public IP before it can go out. That's what a NATGW or IGW does.
> *   Every company can have its own `10.x.x.x`, which is why they **overlap** when networks get connected.
> *   Enterprises have built on RFC1918 for decades. Data centers, offices, and VPNs already use most of  `10.0.0.0/8` and often `172.16.0.0/12`. 
> *   That's why AWS only gets "a small range". The network team gives the cloud a small slice of the RFC1918 space that's still free, for example a few `/16`s, and every VPC and service, including EKS, has to share it.
> *   non-RFC1918 is the answer to that shortage. `100.64.0.0/10` and `198.19.0.0/16` are usually not used on-prem, which is exactly why they're useful as extra pod space.
> 
> **Non-RFC1918** is other non-internet space that's rarely used, which makes it handy when RFC1918 runs out.

> [!note] Secondary addressing and ENIs
> 
> |   | Secondary CIDR block | Secondary ENI |
> | --- | --- | --- |
> | **What** | An extra **address range** for the **VPC** | An extra **network card** for one **EC2 instance** |
> | **Who adds it** | You, once | `ipamd`, automatically when a node needs more pod IPs |
> | **Solves** | The VPC is running out of addresses | The node is running out of IP slots for pods |
> | **Can it be changed?** | No, only added or removed | Yes, attached and detached freely |
> 
> How they connect:
> 
> *   CIDR block -> subnet -> ENI;
> *   An ENI lives in a subnet, and that subnet comes from one of the VPC's CIDR blocks.

Three additional services are needed to allow access to and from the internet:

*   **Internet Gateway (IGW)**
    *   Allows mapping between public IP addresses and the VPC addresses (ingress and egress traffic)
*   **NAT Gateway (NATGW)**
    *   Uses IGW to provide outbound access only and is used when applications/systems need to access public AWS APIs or public services such as Docker Hub to pull container images, but don't want to be accessed by anything on the internet.
    *   Private NATGWs are also possible, which simply involves a NAT of a private subnet to a private address **without any relationship to an IGW**. This is used to translate between a range that is being reused elsewhere (on-premises or in another part of the AWS cloud) or is not being routed on premises [[#Private NAT]].
*   **Transit Gateway (TGW)**
    *   Used to route between otehr VPCs (in the same or other AWS accounts) and connects to on-premises workloads and services (through a VPN or a Direct Connect private connection.

> [!note] Private NAT
> 
> ## Private NAT:
> 
> *   Placed in a private subnet and has a private IP with no relationship to an IGW.
> *   Performs **SNAT** only.
> *   Never rewrites a destination (no DNAT). So it can't accept a new connection from outside.
> 
> ## Case 1: Overlapping ranges
> 
> |   | VPC A (client side) | VPC B (server side) |
> | --- | --- | --- |
> | **Routable CIDR** (unique, shared over the TGW) | `10.0.1.0/24` | `10.0.2.0/24` |
> | **Non-routable CIDR** (overlapping, never shared) | `100.64.0.0/16` | `100.64.0.0/16` |
> | **In the routable subnet** | Private NAT gateway, `10.0.1.50` | ALB, `10.0.2.20` |
> | **In the non-routable subnet** | Client A1, `100.64.1.10` | Target B1, `100.64.1.10` (**the same IP**) |
> 
> *   VPC A and B both use `100.64.0.0/16`, and both have a host a `100.64.1.10`.
> *   You need unique addresses on both ends:
>     *   **Source side**: the private NAT gateway
>     *   **Destination side**: ALB or NLB
> 
> ### Workflow:
> 
> ```
> VPC A                                   TGW                       VPC B
> A1 100.64.1.10 ─▶ NATGW 10.0.1.50 ═══▶ 10.0.2.0/24 ═══▶ ALB 10.0.2.20 ─▶ B1 100.64.1.10
>    (hidden)        SNAT                (only unique ranges cross)  (new conn)   (hidden)
> ```
> 
> ## Case 2: A range that isn't routed on-prem
> 
> | Item | Value |
> | --- | --- |
> | **VPC primary CIDR** (routable, shared with on-prem) | `10.1.0.0/16` |
> | **VPC secondary CIDR** (non-routable, never shared) | `100.64.0.0/16` |
> | **Private NAT gateway** | In a routable subnet, IP `10.1.2.50` |
> | **Workload** (EC2, or a pod) | `100.64.1.5` |
> | **On-prem** | `10.20.0.0/16`, host `10.20.3.4`, reached over VPN or Direct Connect via the TGW |
> 
> *   Unlike case 1, nothing overlaps. The only problem is that the return path is missing since the non-routable range `100.64.0.0/16` is hidden from on-prem.
> *   So you need a private NAT gateway in the routable range.
> 
> ### Workflow:
> 
> ```
> VPC                                                          on-prem
> workload 100.64.1.5 ─▶ private NATGW 10.1.2.50 ─▶ TGW ═ VPN/DX ═▶ 10.40.3.4
> (unknown on-prem)              SNAT        ◀── replies to 10.1.2.50 (known)
> ```


# Understanding EKS networking

EKS is a managed service, and the control plane is managed by AWS in a separate VPC. The two main networking questions you need to ask when configuring your cluster are: **how to I access the API endpoint from kubectl (and other) clients?** And **how are my Pods acessed or access other systems?** We covered public and private endpoints in [[Chapter6-Notes#Accessing the cluster endpoint]], so for the remainder of this chapter, we will focus on Pod networking. Let's start with a basic EKS deployment, a private cluster with two EC2 instances in a node group. The cluster has been configured to connect to two private VPC subnets:

![EKS networking (basic)](images/Screenshot-2026-12-11-at-4.01.21-PM.png)

You can see four interfaces (ENIs) — one for each of the worker nodes, and two for the EKS cluster — along with a private hosted zone that maps the server's name to those two cluster ENIs. There are also two security groups, one for the worker nodes and one for EKS control plane/APIs. Currently, this is all default AWS platform behavior. Each of the ENIs has been assigned an IP address from the subnet it is attached to. The security groups will reference each other and allow access between the worker nodes and API.

EKS is deployed with the **AWS VPC CNI** as the default CNI for the cluster. Other CNIs can be used, some of which will be described in Chapter 9 <span class="comment"></span><!--comment 2026-12-11: link this later-->. The **vpc-cni** works in conjunction with the kubelet agent to request and map an IP address from the VPC to the ENI used by the host and then assign it to the Pod. The number of EC2 ENIs and therefore the number of IP addresses that can be assigned to Pods is limited per EC2 instance type. For example, a **m4.4xlarge** node can have up to 8 ENIs, and each ENI can have up to 30 IP addresses, which means you can theoretically support up to 120 addresses per that type of worker node (see more details at [[#Prefix addressing]]).

The advantage of this approach is that the Pod is a **first-class citizen** in an AWS VPC. There is no difference between the Pod and an EC2 instance; Pod networking behaves exactly as described in this chapter. Another benefit is when traffic leaves the node: traffic can be routed to and controlled through the same AWS network gateways and controls, used by all the other services in AWS.

The disadvantage to this approach is that the EKS cluster, given the ephemeral nature of Pods/containers, can quickly eat all your available subnet addresses, preventing you from deploying new Pods and/or other AWS services such as RDS. This is particularly problematic if you have small VPC or subnet IP (CIDR) ranges. There are several approaches to mitigate this issue

> [!note] Pod is a first-class citizen
> 
> This means the VPC treats a pod like any other resource in it, such as an EC2 instance. A pod gets a real IP address from your VPC subnet, rather than a private address that only the cluster understands.

## Non-routable secondary addresses

The concept of non-routable is to use an existing range used on premises (this example is exactly the [[#Case 1 Overlapping ranges]] case), or ideally one of the new non-RFC1918 ranges that is not routed on premises for AWS for Pod addresses, allowing a large range to be used:

> [!note] Non-routable secondary address
> 
> Non-routable means nothing outside the VPC has a route to that range.
> 
> The scondary range works normally inside the VPC. The `local` route connects it to everything else in the VPC.

![Non-routable pod networking](images/Screenshot-2026-12-11-at-4.35.53-PM.png)

In the figure, two different IP zones or routing domains are shown. In **Routing Domain 1**, the VPC itself, all IP ranges are routable, so the primary range `10.1.0.0/16`, and the secondary range `100.64.0.0/10` can both communicate with the enterprise network on `10.0.0.0/8`. This is exactly the [[#Case 2 A range that isn't routed on-prem]] case.

In **Routing Domain 2**, the secondary ranges in the VPC subnets using the `100.64.0.0/10` range are private and not routable. They use a NATGW, which means that all outbound traffic undergoes NAT based on the source address as it leaves the `100.64.0.0` subnets, so these IP addresses are never seen **outside the VPC**.

Any Pods assigned an address from the `100.64.x.x` range (**Routing Domain 2**) are not reachable from the enterprise network and the TGW doesn't advertize ten routes (because a NAT gateway only cares SNAT, not DNAT so it can't accept a connection from outside).


## Prefix addressing

The default behavior with EC2 worker nodes involves allocating the number of addresses available to assign to Pods based on the number of IP addresses assigned to **ENIs** as well as the number of network interfaces (**secondary ENIs**) attached to your node. For example, the **m5.large** node can have up to 3 ENIs, and each ENI can have up to 10 IP addresses, so it can have:

```
3 ENIs * (10 IP addresses - 1 primary) + 2 (AWS CNI and kube-proxy pods per node) = 29 Pods per node
```

Version 1.9.0 or later of the VPC CNI supports **prefix assignment mode**, enabling you to run more Pods per node on **AWS Nitro-based EC2 instance types** [[#^svn964|↗]]. This is done by assigning `/28` IPv4 address prefixes to each of the host ENIs as long as you have enough space in your VPC CIDR range. Therefore, it has:

```
3 ENIs * (9 prefixes per ENI (without primary IP) * 16 IPs per prefix(/28)) + 2 = 434 Pods per node
```

> [!note] why + 2 for AWS CNI and kube-proxy pods
> 
> *   Because we are counting `max-pod` limit on a node and those two use the node's own IP (Primary IP).
> *   The **scheduler** counts every pod on the node, whatever its network setup. Once the count reaches 29, it won't put another pod thre.
> *   `aws-node` and `kube-proxy` are pods, so they count: they use 2 of the 29, even though they don't use any IP slots.

> [!note] Prefix assignment mode
> 
> Everything looks same: ENIs, slots, the primary IP, ipamd, the warm pool. ^svn964
> 
> **Only what goes into each secondary slot changes**:
> 
> ```
> Default mode (m5.large, one ENI)           Prefix mode (same ENI)
> ens5                                       ens5
>  ├─ primary IP 10.1.1.10  (node)            ├─ primary IP 10.1.1.10  (node)
>  ├─ slot 1: 10.1.1.21     → 1 pod           ├─ slot 1: 10.1.1.32/28  → 16 pod IPs (.32–.47)
>  ├─ slot 2: 10.1.1.22     → 1 pod           ├─ slot 2: 10.1.1.48/28  → 16 pod IPs (.48–.63)
>  └─ … 9 slots             = 9 pods          └─ … 9 slots              = 144 pod IPs
> ```
> 
> In the EC2 console, the ENI showss these under **IPv4 Prefix Delegation**, not as secondary IPs.
> 
> **How it works:**
> 
> 1.  You set `ENABLE_PREFIX_DELEGATION=true` on `aws-node`. This needs VPC CNI 1.9 or later, and a Nitro instance.
> 2.  `ipamd` asks EC2 to assign `/28` prefixes to the ENI (`AssignPrivateIpAddresses` with a prefix count) instead of single IPs.
> 3.  A pod starts. `aws-cni` asks `ipamd` for an IP, as before. `ipamd` hands out one free address from inside a prefix.
> 4.  Nothing changes for the pod: it still gets a `/32` on `eth0`, `default via 169.254.1.1`, and the host route `podIP dev eniXXXX`.
> 5.  When one prefix is full, `ipamd` uses the next one. When the ENI's prefixes are all used, it attaches another ENI, as before.
> 
> **It's faster too, not just bigger:**
> 
> *   **Default mode:** 16 pods means many EC2 API calls (IPs, plus ENI attaches).
> *   **Prefix mode**: one API call gives 16 IPs. Pods start faster, and ipamd hits EC2 API rate limits less often.

However, note that the K8s scalability guide recommends a maximum number of 110 Pods per node, and in most cases this will be the maximum **enforced by the CNI**. Prefix addressing can be used in conjunction with non-routable addresses as it will only work if the VPC CIDR is able to allocate contiguous `/28` subnets from the VPC CIDR.

## IPv6

[[Chapter9-Notes]] <span class="comment"></span><!--comment 2026-12-19: Connect this-->

# Configuring EKS networking using the VPC CNI

## Managing the CNI plugin

Look at p. 103 of the book.

## Disabling ENI source NAT

For more details about SNAT, look at [[Chapter7-Side-Notes#The host's SNAT rules]].

When Pod network traffic is destined for an IPv4 address outside of the VPC, by default, **vpc-cni** translates the address of each Pod to the IP address of the node that the Pod is running on based on the Pod's soure address (SNAT). This behavior is controlled by the `AWS_VPC_K8s_CNI_EXTERNALSNAT` variable, which is set to **false** by default.

If you want to use a NAT such as the AWS NATGW, you need to disable this behavior using the following command:

```shell
kubectl set env daemonset aws-node -n kube-system AWS_VPC_K8s_CNI_EXTERNALSNAT=true
```

## Configuring custom networking

When Pods are created, their ENI will use the security groups and subnet of the node's primary network interface. Custom networking allows the use of a different security gorup of subnet within the same VPC, and we've already described a use case ([[#Non-routable secondary addresses]]) that requires this configuration. 

To enable custom networking, you first need to have configured the required security groups and subnets in your VPC. Then you can run the following command:

```
kubectl set env daemonset aws-node -n kube-system AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG=true
```

You will need to create an `ENIConfig` file that defines the required subnets and security groups. Note that the name is set to the AZ the subnet is in; this is a best practice and allows EKS to automatically assign the right subnet based on the node/AZ combination a Pod is deployed to:

```yaml
apiVersion: crd.k8s.amazonaws.com/v1alpha1
kind: ENIConfig
metadata:
name: eu-central-1a
spec:
securityGroups:
- sg-67346437643864389
subnet: subnet-7847489798437
```

You apply the configuration using `kubectl apply`.

Then, you can apply the following command to automatically map to the right `ENIConfig` based on the AZ (`topology.kubernetes.io/zone`) label:

```
kubectl set env daemonset aws-node -n kube-system ENI_CONFIG_LABEL_DEF=topology.kubernetes.io/zone
```