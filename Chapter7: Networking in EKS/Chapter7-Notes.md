# Networking in EKS

K8s isn't prescriptive about external networking. This means it is possible to use multiple network plugins and configurations in K8s to meet security, latency, and operational requirements.

In this chapter, we focus on how standard k8s Pod and cluster networking works and then discuss the similarities and differences in **an AWS VPC**. Specifically, we cover the following:

*   [[#Understanding networking in Kubernetes]]
*   [[#Getting to grips with basic AWS networking]]
*   [[#Understanding EKS networking]]

# Understanding networking in Kubernetes

K8s is designed to be extensible, and as such it supports multiple network implementations, all of which meet a clearly defined networking model. K8s has some basic networking rules that all network plugins must follow:

*   Every Pod get its own IP address
*   Containers within a Pod share the Pod IP address
*   Pods can communicate with all other Pods in the cluster using Pod IP address (without NAT)
*   Isolation of Pods at the network level is performed using network policies

For compliance reasaons, any K8s network implementation must be built to support the **Container Network Interface** **(CNI)** specification, which is a CNCF project. The CNI specification consists of guides and libraries for writing plugins to configure network interfaces in containers. There are many types and providers of CNI plugins, but they all allow Pods to connect to an external network and/or the allocation of Pod IP addresses.

Before we five into networking specifically for EKS, it's important to understand how networking generally works in k8s as most CNI implementations in K8s follow below network implementation pattern.

# Network implementation in Kubernetes

Containers in a Pod share a network namespace, which means they share the same IP address, network port space, and Ethernet inferface. The following diagram illustrates Pod-to-Pod connectivity within a node and across nodes in the same cluster:

![](images/Screenshot-2026-12-05-at-5.41.43-PM.png)

K8s network communication happens in several ways, depending on the sources and destinations.

*   Each Pod has a corresponding interface (`veth`) in the root network namespace of the host, as well as its own interface (`eth0`) in its network namespace. This is known as a veth pair, which acts as a virtual network cable between the Pod network namespace and the host networking, which has the actual Ethernet interface. Pods that want to talk to each other use the cluster DNS to resolve a service name to an IP address, and the ARP protocol to map the IP address to a Pod Ethernet address.
*   If the Pod is on another node, the cluster DNS resolves the IP address. In cases where the ARP request fails, the packet is routed out of the host to the network where it hoefully finds a route to the target IP address.

The CNI ingregrates with kubelet, which is the primary K8s agent that runs on all worker nodes. When a new Pod is created, it doesn't have a network interface. The kubelet will send an ADD command to the CNI [[#^lyr689|↗]], which is then responsible for the following:

1.  Inserting a network interface into the Pod network namespace (`eth0`)
2.  Making any necessary changes on the host such as creating the `veth` interface and attaching it to the `Birdge0` and the `eth0` interfaces
3.  Assigning an IP address to the interface and setting up the relevant route

> [!bug]
> 
> kubelet doesn't run the CNI plugins. `containerd` runs them. ^lyr689

> [!note] kubelet
> 
> The kubelet is the K8s agent on every worker node. It's a system service (a `systemd` unit), and it's the node's link to the control plane.
> 
> The kubelet decides that a pod should exist on its node and asks for it to be built. The CNI plugin builds only the networking port. Between them sits a third piece: the **container runtime `containerd`**.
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
> **What it doesn't do**:
> 
> *   It doesn't run containers itself. That's the runtime's job.
> *   It doesn't build networking. That's the CNI plugin's job.
> 
> **Separation of concerns. Each piece does one job and can be replaced on its own:**
> 
> *   the kubelet handles pod lifecycle;
> *   the runtime handles containers;
> *   the CNI handles the network.

Kubernetes adds further abstraction on top of the basic Pod networking. A Kubernetes cluster allows multiple replicas of the same Pod to be deployed across multiple hosts and allows ingress traffic to be routed to any one of those hosts. There are different types of service; we will focus on a NodePort service for this example. When a service is created, it will select (typically) Pods based on a label. It creates a new DNS name, virtual IP (ClusterIP), assigns a dynamic port on each node, and keeps a map of which nodes are hosting which Pods with the label defined in the service specifcation. This is shown in the following diagram:

![](images/Screenshot-2026-12-06-at-6.00.30-PM.png)

As traffic arrives at the service (using the service DNS name or host:dynamic port combination), iptables or IP Virtual Server (IPVS) are used to rewrite the request service address to a relevant Pod address (under the control of kube-proxy) and then the basic Pod networking rules are applied as described previously. In the case of service 1, traffic can be sent to each node and the destination will be rewritten to the Pod running on that node. In the case of service 2, traffic arriving at node 3 has no local Pod, so traffic will be sent to either node 1 or node 2.

> [!note] kube-proxy
> 
> kube-proxy turns Service objects into iptables in kernel.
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
>                                                     │ writes rules
>                                                     ▼
> packet → [ClusterIP:80 or NodeIP:NodePort] → kernel rule → DNAT → podIP:targetPort → pod
> ```

By default, traffic will be source NAT’d from node 3, so traffic always flows in and out of node 3 irrespective of where the Pods are located. The Kubernetes network proxy (kube-proxy) runs on each node and is responsible for managing services and the requests (including SNAT) and load balancing for the Pods.

![](images/Screenshot-2026-12-06-at-5.42.29-PM.png)

1.  The traffic is received on node 3 from the client (`10.2.3.4`) for the service exposed on nodeport service port `3124`. [[#^iaj476|↗]]
2.  kube-proxy will perform the SNAT, mapping the source IP (`10.2.3.4:49152`) to the local node's Ethernet address  (`10.1.1.3:49456`). and using DNAT to map a service address(`10.1.1.3`) to a Pod UP address (`10.1.1.4`). 
    *   The white box is kube-proxy's memory stored in kernel, called **conntrack**: "my port `49456` belongs to client `10.2.3.4:49152`." It needs this for the reply.
3.  The packet is sent to node 1 (as this will respond to the ARP request for the Pod IP address). The K8s endpoint, which contains the IP addresses of any Pods that match the service selector, is used to send the packet to the Pod.
4.  The Pod response is sent back to node 3 (based on the source IP address) and then mapped back to the cleint based on the source port mapping maintained by kube-proxy.

> [!bug]
> 
> Nodeport service port should be in range between `30000-32767` ^iaj476

> [!Important] Why the SNAT is needed
> 
> Without SNAT, the pod would reply directly to the client from `10.1.1.4`. But the client sent its request to `10.1.1.3`, so it would ignore a reply from an address it never contacted. SNAT forces the reply back through node 3, which can undo the address changes.

> [!note] Why traffic is sent to node 3 where target pods don't exist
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

A VPC is a regional construct that is Pdefined by an IP CIDR range such as `10.1.0.0/16`. Subnets are assigned from a VPC and map to one AZ. Services that have an IP address, such as EKS, are assigned to a subnet (or group of subnets) and the AWS platform will assign an available IP address from the subnet range and create an **Elastic Network Interface (ENI)** in that subnet for the service. In most AWS VPCs, RFC 1918, that is private, addressing is used, which means VPC CIDR ranges are drawn from the following subnets:

*   `10.0.0.0` - `10.255.255.255` (`10/8` prefix)
*   `172.16.0.0` - `172.31.255.255` (`172.16/12` prefix)
*   `192.168.0.0` - `192.168.255.255` (`192.168/16` prefix)

In addition, the VPC can now use non-RFC1918 addresses, those in the `100.64.0.0/10` and `198.19.0.0/16` ranges . In large enterprises, these ranges (those from RFC1918) are shared across the existing data centers and offices, so a small range of addresses are typically given to the AWS platform, which is then shared across multiple VPCs and AWS services including EKS. It is possible to add additional IP ranges to a VPC, that is, secondary addressing, but not to change the ranges once they have been set. In above example, an additional range `100.64.0.0/10` has been added and three additional subnets created from that range. Within a VPC, any IP range, primary or secondary, is routable. A host on subnet `10.1.1.0/24` can route to any other subnet including `100.64.0.0/16`; however, AWS Security Groups and/or Network Access Control List control which systems can communicate with which other systems.

Three additional services are needed to allow access to and from the internet:

*   **Internet Gateway (IGW)**
    *   Allows mapping between public IP addresses and the VPC addresses (ingress and egress traffic)
*   **NAT Gateway (NATGW)**
    *   Uses IGW to provide outbound access only and is used when applications/systems need to access public AWS APIs or public services such as Docker Hub to pull container images, but don't want to be accessed by anything on the internet.
    *   Private NATGWs are also possible, which simply involves a NAT of a private subnet to a private address without any relationship to an IGW. This is used to translate between a range that is being reused elsewhere (on-premises or in another part of the AWS cloud) or is not being routed on premises.
*   **Transit Gateway (TGW)**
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
> Non-RFC1918 is other non-internet space that's rarely used, which makes it handy when RFC1918 runs out.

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