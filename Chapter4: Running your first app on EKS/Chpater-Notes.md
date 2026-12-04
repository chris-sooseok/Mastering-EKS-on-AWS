# ClusterIP Service

While we have deployed the pods using a Deployment, in order for other Pods/Deployment to communicate with these Pods, they must use the Pods IP address. A better way to expose these Pods is by using a service, which means other cluster Pods or external systems can use, and Kubernetes will load balance the requests over all the available Pods.

Deploy a service:

```
k create -f basic-clusterIP-service.yaml
```

The service we create is a ClusterIP service, which means it is only visible from inside the cluster. It will expose port 80 and map that to port 9376 on any Pod that has the label that the selector matches.

Validate the service:

```
k get svc -o wide
```

```
NAME         TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE     SELECTOR
myapp        ClusterIP   172.20.78.52   <none>        80/TCP    18s     app=simple-deployment-app
```

If we look deeper at the service using `k describe service myapp`, we can see the `Endpoints`, which contains the IP addresses of the Pods that selector label matches. Verify that with `k get po -o wide`:

```yaml
Name:                     myapp
Namespace:                default
Labels:                   <none>
Annotations:              <none>
Selector:                 app=simple-deployment-app
Type:                     ClusterIP
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       172.20.78.52
IPs:                      172.20.78.52
Port:                     <unset>  80/TCP
TargetPort:               9376/TCP
Endpoints:                10.0.100.71:9376,10.0.101.236:9376 # Pod IP Addresses
Session Affinity:         None
Internal Traffic Policy:  Cluster
Events:                   <none>
```

This service is visible in the cluster using the cluster DNS, so `myapp.default.svc.cluster.local` will resolve to the `ClusterIP` assigned to this service. To expose the service outside of the cluster, we need Ingress, Ingress controller, and Load Balance.

&nbsp;

# NodePort Service

A `NodePort` service exposes a **public** static port, between 30000-32767 by default on **each worker node** in the cluster, and then maps traffic back to port 80 (look `basic-nodeport-service.yaml`) on **any Pod** that matches the selector.

```
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
myapp-ext    NodePort    172.20.82.251   <none>        80:32691/TCP   33s
```

With NodePort, clients can connect to pods from outside using `curl http://<external-node-IP>:32691`, assuming the nodes have `EXTERNAL-IP` and SG allowing the port from your IP.

Check the node IP with

```
k get nodes -o wide
```

NodePort Service isn't really used on its own. Rather, it's usually used as a building block that other things use.

&nbsp;

# NLB + Ingress controller

Deploy NGINX Ingress controller integrated with NLB:

```
k apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.2.0/deploy/static/provider/aws/deploy.yaml
```

Check the controller:

```
k describe service ingress-nginx-controller -n ingress-nginx
```

This is the Service in front of the Controller Pod, which itself listens on port 80.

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
Type:                     LoadBalancer # Request NLB in front of the service
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       172.20.159.241 # Service ClusterIP
IPs:                      172.20.159.241
LoadBalancer Ingress:     a48c4aaa5b1f546ebbbdf4164a13843a-8243e5fe96c0866a.elb.us-east-2.amazonaws.com
Port:                     http  80/TCP # Port NLB listens
TargetPort:               http/TCP
AppProtocol:              http
NodePort:                 http  32337/TCP # Port node listens
Endpoints:                10.0.100.170:80 # Contoller Pod IP + port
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

*   When AWS creates the NLB, it makes one listener per Service port, so NLB listens on port 80 and 443. The pod itself also listens on those ports given from the Service.
*   The NodePorts are opened on every worker node.
*   `HealthCheck NodePort` health-checks every node on port 32688, so only the node that has the controller running will only receive the requests from NLB.
*   Therefore, the flow is:

```
HTTP:   NLB :80   →  any node :32337  →  controller pod 10.0.100.170:80
HTTPS:  NLB :443  →  any node :30117  →  controller pod 10.0.100.170:443
```

*   The NLB is reaching the controller through the NodePorts, which is instance mode.

3.  You create an Ingress with class `nginx` with routing rules specifications which the controller refers to figure out which pods' Service to forward the requests to.
    *   NGINX looks up which pods belong to that Service and sends traffic straight to them. The rule is still written in terms of the Service, so thinking of it as "routes to the Service" is correct.