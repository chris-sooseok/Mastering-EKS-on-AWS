# NLB + Ingress controller -> app Service -> app pods

1.  Deploy NGINX Ingress controller integrated with NLB

```
k apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.2.0/deploy/static/provider/aws/deploy.yaml
```

2.   Check the controller

```
k describe service ingress-nginx-controller -n ingress-nginx
```

```yaml
Name:                     ingress-nginx-controller
Namespace:                ingress-nginx
Labels:                   app.kubernetes.io/component=controller
                          app.kubernetes.io/instance=ingress-nginx
                          app.kubernetes.io/name=ingress-nginx
                          app.kubernetes.io/part-of=ingress-nginx
                          app.kubernetes.io/version=1.2.0
Annotations:              service.beta.kubernetes.io/aws-load-balancer-backend-protocol: tcp
                          service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: true
                          service.beta.kubernetes.io/aws-load-balancer-type: nlb
Selector:                 app.kubernetes.io/component=controller,app.kubernetes.io/instance=ingress-nginx,app.kubernetes.io/name=ingress-nginx
Type:                     LoadBalancer
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       172.20.159.241
IPs:                      172.20.159.241
LoadBalancer Ingress:     a48c4aaa5b1f546ebbbdf4164a13843a-8243e5fe96c0866a.elb.us-east-2.amazonaws.com # NLB DNS name
Port:                     http  80/TCP
TargetPort:               http/TCP
AppProtocol:              http
NodePort:                 http  32337/TCP
Endpoints:                10.0.100.170:80
Port:                     https  443/TCP
TargetPort:               https/TCP
AppProtocol:              https
NodePort:                 https  30117/TCP
Endpoints:                10.0.100.170:443
Session Affinity:         None
External Traffic Policy:  Local
Internal Traffic Policy:  Cluster
HealthCheck NodePort:     32688 # health-check every node on port 32688
Events:
  Type    Reason                Age   From                Message
  ----    ------                ----  ----                -------
  Normal  EnsuringLoadBalancer  55s   service-controller  Ensuring load balancer
  Normal  EnsuredLoadBalancer   52s   service-controller  Ensured load balancer
```

*   The NodePorts are on the nodes.
*   Ports 32337 and 30117 are opened on every worker node. The controller pod itself listens on the normal ports 80 and 443.
    *   You can see that in `Endpoints: 10.0.100.170:80` and `:443`, where `10.0.100.170` is the controller pod's IP.

```
HTTP:   NLB :80   →  any node :32337  →  controller pod 10.0.100.170:80
HTTPS:  NLB :443  →  any node :30117  →  controller pod 10.0.100.170:443
```

*   The NLB is reaching the controller through the NodePorts, which is instance mode.

3.  You create an Ingress with class `nginx`.
4.  The controller sees it and loads its rules.
5.  For every request that arrives, the controller checks the host and path and forwards it to the matching Service's pods.

NGINX looks up which pods belong to that Service and sends traffic straight to them. The rule is still written in terms of the Service, so thinking of it as "routes to the Service" is correct.