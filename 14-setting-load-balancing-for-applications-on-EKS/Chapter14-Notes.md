# Setting Load Balancing for Applications on EKS

In most modern web or cloud-native applications, you want to ensure that the application is available to its client (resilient) and copes as the Kubernetes scheduler scales your application by replacing, removing, and adding Pods when necessary. Placing an LB in front fo your application allows these Kubernetes actions to be hidden from the client, which has a consistent endpoint to access the application regardless of the location or number of Pods.

# AWS load balancers: ALB and NLB

One of the key characteristics of a modern, cloud-based application is to be able to scale horizontally. In [[Chapter4-Notes]], we looked at how you can use deployments to create and manage multiple Pods, but you also need to distribute user traffic over those Pods. This is what an LB does, and we will work with two main types in EKS: the **ALB** and the **NLB**.

An ELB can be either external or internal, but not both. External means that it is accessible from the internet, and internal means it can only be accessed from the **VPC** or internal addresses that have a route to the VPC hosting the ELB. The following diagram illustrates both ELB options:

![AWS ELB](images/Screenshot-2026-12-21-at-3.28.33-PM.png)Both LBs are configured using three key concepts:

*   You create an instance of an NLB or ALB and connect it to a VPC.
*   You configure a **listener**, defining the protocol and a port that the LB will accept traffic on.
*   You configure a **target group**, which defines the targets for the traffic sent to it from the LB listener. It also defines the health checks needed to ensure that the targets are healthy and can respond to traffic.

> [!note] Listener and target group
> 
> |   | Listener | Target group |
> | --- | --- | --- |
> | **Faces** | Clients | Backends |
> | **Defines** | The **protocol and port** the load balancer accepts traffic on, for example TCP 443 | **Which targets** receive traffic, the **port** they're reached on, and the **health check** |
> | **Contains** | Rules that say where to forward traffic. The default rule forwards to a target group | A list of targets: instances, IPs, Lambda functions or an ALB |
> | **Question it answers** | "What traffic do I accept?" | "Where does it go, and is that place healthy?" |
> 
> The flow is: **client → listener → (rule) → target group → a healthy target**.
> 
> For instance, referencing the [[Chapter4-Notes#Using an AWS Load Balancer]] example:
> 
> | Listener (front door) | → | Target group (backends) | Health check |
> | --- | --- | --- | --- |
> | TCP **80** | → | Worker nodes on NodePort **32337**, for example `10.0.100.20:32337` | Port **32688** on each node |
> | TCP **443** | → | Worker nodes on NodePort **30117**, for example `10.0.100.20:30117` | Port **32688** on each node |
> 
> 1.  The client `203.0.113.9` connects to the NLB on `443`, which reaches the `443` listener.
> 2.  That listener forwards to its target group.
> 3.  The target group picks a healthy node: one that passes the `32688` check because it runs a controller pod.
> 4.  The traffic goes to `10.0.100.20:30117`, and from there kube-proxy sends it to the controller pod.

> [!important] ALB URL paths
> 
> URL paths go in the listener's **rules**, not in the listener itself. ^afo458

## ALB

The ALB works as an **Layer 7 proxy**, so it can handle HTTP/HTTPS and HTTPv2. So if your application uses RESTful or gRPC-based APIs, an ALB will be able to support the traffic. The ALB can send traffic to targets based on _**registered**_ **IP addresses** (both VPC addresses and on-premises, in the RFC1918 address range, as long as there is a VPC route), **EC2 instances**, and **Lambda functions**. The ALB attaches to the VPC's availability zones and scales to meet demands. So AWS provides a DNS **Canonical Name (CNAME)** record as its reference [[#^hpy214|↗]], as it may have multiple network interfaces in a VPC, and the IP addresses associated with the ALB can change. An ALB has an associated security group, meaning you can control access to either its public or private interfaces.

## NLB

The NLB lives in the AWS **software-defined networking (SDN)** fabric and so it works quite differently from the ALB. The NLB works as an **Layer 4 LB**, supporting both a proxy [[#^jqj042|↗]]and DSR mode, depending on the type of backend servers and protocols configured. The following are examples of these:

*   If the backend services are specified by **the EC2 instance ID** they reside on, the client IP is preserved and visible to your backend service.
*   If the backend services are specified by **IP address**, then we see the following:
    *   If the target group protocol is TCP/TLS, client IP preservation is disabled, and the backend service sees the LB as the source of the traffic (the client IP address can be accessed through the proxy protocol header)
    *   If the target group protocol is UDP/TCP\_UDP, the client IP is preserved and is visible to your backend service.

Even if the backend sees the client IP address, as the NLB is an SDN construct, return traffic is sent back through the NLB without any additional configuration. This means that the client only sees the NLB addresses, and you don't have asymmetrical routing where the response goes to one IP and the response comes back from another.

This _return traffic magic_ is not explaind by AWS but ensures that any traffic that is in the VPC will be routed back to the NLB even if the client IP address is the source IP.

The NLB can send traffic to targets based on _**registered**_ **IP addresses** (both VPC addresses and on-premises in the RFC 1918 address range, as long as there is a VPC route), **EC2 instances**, and **ALBs**. The NLB attaches to VPCs through fixed ENIs, so AWS provides these IP addresses (public or private), so once allocated, the IP addresses remain the same and don't change. The NLB has no associated security group, so external NLBs are open to the internet.

> [!note] ALB vs NLB
> 
> ### 1\. Connection handling: proxy vs pass-through
> 
> For TCP and UDP, the NLB is **not a proxy**. The one exception is a **TLS listener**.
> 
> |   | ALB (Layer 7 proxy) | NLB (Layer 4 load balancer) |
> | --- | --- | --- |
> | **Connections** | **Two**: client ↔ ALB, then a new one ALB ↔ target | **One**: client ↔ target. The NLB sits in the middle of it |
> | **What it does** | Ends the client's connection, reads the HTTP request, then opens its own connection to the target | **Forwards packets** and only rewrites addresses. It doesn't end the connection or read the content |
> | **Sees** | URLs, headers, cookies | Only IP addresses, ports and protocol |
> 
> **The exception**: an NLB TLS listener
> 
> *   With a **TLS listener**, the NLB **ends** the client's TLS connection, decrypts it, and opens a **new** connection to the target.
>     *   If the target group is TCP, it sends plaine traffic to the target.
>     *   If the target group is TLS, it re-encrypts the traffic to the target.
> *   In that case it is a proxy, but only at Layer 4: it still doesn't read HTTP.
> 
> Why the book also says NLB has a "proxy mode" ^jqj042
> 
> *   That's loose wording. When client IP preservation is **off**, the target sees the **NLB's IP** as the source, so it _looks_ like a proxy. However, It's just **address translation** on the same connection, not a second connection.
> 
> ### 2\. Availability Zones
> 
> |   | ALB | NLB |
> | --- | --- | --- |
> | **Setup** | One subnet per AZ, **at least 2 AZs** | One subnet per AZ, 1 or more AZs |
> | **What's placed there** | An ALB node (ENI) in each subnet | One ENI per AZ |
> | **Cross-zone (multiple AZs) load balancing** | **On** by default | **Off** by default |
> | **Reaches pods in an AZ with no load balancer subnet?** | **No.** Targets register but receive no traffic | **No** |
> | **Scope** | One VPC and one Region. Other VPCs or on-premises only as IP targets with a route | Same |
> 
> **In EKS:** the AWS Load Balancer Controller picks subnets by tag: `kubernetes.io/role/elb` for public load balancers and `kubernetes.io/role/internal-elb` for internal ones.
> 
> ### 3\. Addressing: DNS name vs IPs
> 
> |   | ALB | NLB |
> | --- | --- | --- |
> | **IPs** | **Change** as AWS scales or replaces nodes | **One static IP per AZ**, optionally an Elastic IP |
> | **How you reach it** | Always by its **DNS name** | By DNS name, or directly by IP |
> | **Pointing your domain at it** | A CNAME (not on the root domain), or a **Route 53 alias** (recommended) | Same, or an A record with the static IPs |
> 
> > [!bug] CNAME
> > 
> > AWS gives each load balancer a **DNS name**. The CNAME is the record **you** create to point to it. ^hpy214
> > 
> > ```
> > app.example.com  →  CNAME  →  my-alb-1234567890.us-east-1.elb.amazonaws.com
> > (your domain)                 (DNS name AWS gives the load balancer)
> > ```
> 
> ### 4\. Security groups
> 
> |   | ALB | NLB |
> | --- | --- | --- |
> | **Supported?** | **Yes (up to 5)** | **Yes (up to 5), since Aug 2023** |
> | **Applied to** | Every node's ENI, including new nodes as it scales | Every ENI |
> | **Can you add them later?** | **Yes** | **Only at creation.** Without one, you have to recreate the NLB |
> | **Why NLBs used to have none** | — | Traffic passed straight through (with the client IP), so filtering was left to the **targets'** security groups |
> | **In EKS** | The controller creates the security groups and opens the target's security group | Same, in controller **v2.6+** |
> 
> **Usual rule pattern:**
> 
> 1.  The load balancer's security group allows inbound traffic from clients on 80 and 443.
> 2.  The target's (node or pod) security group allows the target port **from the load balancer's security group**.
> 
> This keeps working **however the load balancer's IPs change**.
> 
> ### 5\. Where each one lives
> 
> |   | ALB | NLB |
> | --- | --- | --- |
> | **What it is** | A fleet of AWS-run nodes with ENIs in your subnets | A function **built into the VPC network** (Hyperplane) |
> | **Replies** | Come from the ALB | **Always come back through the NLB**, even when the target sees the client's IP. No setup is needed |


## Choosing the right ELB

p. 215


# Using EKS to create and use ELBs

We can use the AWS Load Balancer Controller (ALBC), which is an open source project, to create either an ALB/NLB or use existing ones in our AWS account.

## Installing the ALBC in your cluster

[[installing-ALBC-in-your-cluster]]

## Using an ALB with your application

[[using-ALB-with-your-application]]

## Using an NLB with your application

[[using-NLB-with-your-application]]

## Reusing an existing LB