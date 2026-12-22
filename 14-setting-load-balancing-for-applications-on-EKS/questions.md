> [!question] When the book explains about DSR, it doesn't apply to NBB?
> 
> When the book says NLB "supports DSR mode", it really means pass-through with client IP preservation: the NLB doesn't proxy, and the backend sees the real client IP. In the true DSR sense, where the reply bypasses the LB, NLB doesn't do it.


> [!question] What does it mean for NLB to live in SDN fabric
> 
> "SDN fabric" (software-defined networking fabric) means the VPC network itself. In a VPC there are no real switches and routers that you could point to. The Nitro system and AWS's mapping service decide in software where every packet goes. You've already seen this in your notes: "the VPC has no real ARP broadcast, and it knows which ENI owns each IP".
> 
> |   | ALB | NLB |
> | --- | --- | --- |
> | What it is | A fleet of **proxy servers** that AWS runs for you, with ENIs in your subnets | A function **built into the VPC network layer** (AWS's internal system for this is called **Hyperplane**, which also runs NAT gateways and PrivateLink) |
> | Handles traffic by | Ending connections and opening new ones (L7 proxy) | **Tracking flows** and rewriting addresses as packets pass through (L4) |
> | IPs | Change as it scales, so you use the DNS name (CNAME) | **One static IP per AZ** (optionally an Elastic IP) |
> | Speed and scale | Good | Very low latency, millions of flows |
> 
> Why the book brings it up: replies always come back through the NLB
> 
> \- Even when the backend sees the real client IP and replies to that client IP, the reply doesn't go straight to the client.
> \- The VPC fabric remembers the flow ("this connection came in through the NLB"), so it sends the reply back through the NLB. The NLB swaps the source back to its own IP.
> \- So the client always sees the NLB's IP on replies. There's no asymmetric routing, and you don't need to configure anything.
> \- This is step 24 in your Chapter 4 traffic walk: "the VPC returns the packet through the NLB".