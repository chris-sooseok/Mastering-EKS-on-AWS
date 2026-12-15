# Introducing kubectl configuration

In order to communicate with the cluster, the cluster details, such as the **API endpoint DNS name** and **server certificate**, need to be added to the `config` file, which is stored in `.kube` with the following command:

```
aws eks update-kubeconfig --name mycluster --region eu-central-1
```

> [!info]aws eks update-config
> 
> First, you need to be authenticated with IAM user with permissions to the AWS EKS API.

The file now contains a reference to the new cluster with the certificate data, API endpoint (server), and name:

```yaml
clusters:
- cluster:
    certificate-authority-data: xxx
    server: https://438682890249BBC9535150FF57F45299.gr7.us-east-2.eks.amazonaws.com
    name: arn:aws:eks:us-east-2:555044956548:cluster/education-eks-pBlzJ2Q6ya
```

> [!note] certificate-authority-data
> 
> `certificate-authority-data` is the cluster CA's public certificate stored in your `kubeconfig`.
> 
> EKS creates this CA when it creates the cluster, and it also signs the API server's TLS certificate.
> 
> `update-kubeconfig` gets it from the EKS `DescribeCluster` API. It isn't a secret; it contains only a public key, and anyone allowed to call the API gets the same value.
> 
> Only when the encrypted channel is trusted by verifying the API server's TLS with this public key, kubectl sends the bearer token, so it knows it is sending the token to a trusted entity.
> 
> Refer to [[Certificate-Authority]] for more details.

It also contains a user section. By default, EKS will use an IAM identity, so there is no actual user data. Instead, the CLI command `aws eks get-token` is used to get the identity token that's used by EKS to map the IAM user to a Kubernetes identity :

```yaml
users:
- name: arn:aws:eks:us-east-2:555044956548:cluster/education-eks-pBlzJ2Q6
  user:
    exec:
      apiVersion: client.authentication.k8s.io/v1beta1
      args:
      - --region
      - us-east-2
      - eks
      - get-token
      - --cluster-name
      - education-eks-pBlzJ2Q6
      - --output
      - json
      command: aws
      env: null
      interactiveMode: IfAvailable
      provideClusterInfo: false
```

> [!info] aws eks get-token
> 
> 3.  `exec` tells kubectl to run `aws eks get-token --cluster-name <cluster> --region <region>`.
> 4.  On each kubectl call, the CLI runs `get-token`. The bearer token is cached and stored in `.aws/`.
> 5.  The bearer token is a pre-signed STS `GetCallerIdentity` request, base64-encoded and prefixed with `k8s-aws-v1`:
> 
> ```
> {
>     "kind": "ExecCredential",
>     "apiVersion": "client.authentication.k8s.io/v1beta1",
>     "spec": {},
>     "status": {
>         "expirationTimestamp": "2026-12-08T21:33:35Z",
>         "token": "k8s-aws-v1...."
>     }
> }
> ```
> 
> 4.  The EKS API server sends that request to STS (Security Token Service), which returns your IAM ARN. EKS then looks up which K8s identity that ARN maps to, using access entries or the older `aws-auth` ConfigMap. The cluster creator gets admin by default.

Finally, a K8s `context` is also created, which links the `cluster` and `user` configuration together:

```yaml
contexts:
- context:
    cluster: arn:aws:eks:us-east-2:555044956548:cluster/education-eks-pBlzJ2Q6
    user: arn:aws:eks:us-east-2:555044956548:cluster/education-eks-pBlzJ2Q6
    name: arn:aws:eks:us-east-2:555044956548:cluster/education-eks-pBlzJ2Q6
    urrent-context: arn:aws:eks:us-east-2:555044956548:cluster/education-eks-pBlzJ2Q6
```

Contexts allow multiple clusters and identities to be configured in the config file for a user to switch between them.

Switching between contexts can be done with:

```
k config --kubeconfig=<config_dir> use-context <context>
```

Then, verify the connectivity with:

```
k version
```


# Deploying a Pod using the kubectl command

You can use the `kubectl run` command to quickly deploy and attach your CLI session to a Pod using:

```
kubectl run -it busybox --image=busybox --restart=Never
```

You can see the API object/kind without sending it to the API server with:

```
k run busybox --image=busybox --restart=Never --dry-run=client -o yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: busybox
  name: busybox
spec:
  containers:
  - image: busybox
    name: busybox
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Never
status: {}
```

The deployment process is as follows:

1.  The `kubectl run` command will create the manifest for the Pod and submit it to the K8s API.
2.  The API server will persist the Pod specification (spec) in etcd.
3.  The scheduler will pick up the new Pod spec, review it, and through a process of filtering and scoring, select a worker node to deploy the resource onto and mark the Pod spec for this node **(for below use)**.
4.  On the node, the kubelet agent is monitoring the cluster etcd, and if a new Pod spec is found, the spec is used to create the Pod on the node.
5.  Once the Pod has started, your kubectl session will attach to the Pod (`-it`).


# Deploying a Pod using a K8s Deployment

A Deployment adds a further layer of abstraction on top of a Pod; it allows you to deploy a Pod specification and supports scaling those Pods and updating the Pod images. 

Deploy the Deployment with:

```
k create -f deployment.yaml
```

Verify the deployment with:

```console
$ k get deployment simple-deployment
NAME                READY   UP-TO-DATE   AVAILABLE   AGE
simple-deployment   2/2     2            2           5h6m
```

The Deployment is a composite type, and it contains the Deployment itself, the Pods, and a **ReplicaSet**, which is used to maintain the desired state of the Pods per Deployment.


# Modifying your Deployment

You can scale the deployment with:

```
k scale deployment simple-deployment --replicas=3
```

You can also update the Deployment image with, which will trigger a rolling state:

```
k set image deployment simple-deployment busybox=busybox:1.35.0
```

Then, validate the rollout using:

```
k rollout status deployment/simple-deployment
```


# Exposing your Deployment (Service)

While we have deployed the pods using a Deployment, in order for other Pods/Deployment to communicate with these Pods, they must use the Pods IP address. A better way to expose these Pods is by using a **service**, which means other cluster Pods or external systems can use, and Kubernetes will load balance the requests over all the available Pods.

Deploy a service with:

```
k create -f basic-clusterIP-service.yaml
```

The service we create is a `ClusterIP` service, which means it is only visible from inside the cluster. It will expose port `80` and map that to port `9376` on any Pod that has the label that the selector matches.

Validate the service with:

```shell
$ k get svc -o wide
NAME         TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE     SELECTOR
myapp        ClusterIP   172.20.78.52   <none>        80/TCP    18s     app=simple-deployment-app
```

If we look deeper at the service using `k describe service myapp`, we can see the `Endpoints`, which contains the IP addresses of the **Pods** that selector matched:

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

Verify Pods IP addresses with:

```
k get po -o wide
```

This service is visible in the cluster through the **cluster DNS**, so `myapp.default.svc.cluster.local` will resolve to the `ClusterIP` assigned to this service. To expose the service outside of the cluster, we need Ingress, Ingress controller, and Load Balancer.

> [!info] Service
> 
>  There are different types of Service. Each type follows this pattern:
> 
> *   `selector` picks pods by label
> *   `port` is what clients connect to on the Service
> *   `targetPort` is where the app is listening inside the pod
> *   If you leave `targetPort` out, it's same as `port`
> 
> These three Service types build on each other:
> 
> | Type | Reachable from | Notes |
> | --- | --- | --- |
> | **ClusterIP (default)** | Inside the cluster only | The default. Used for app-to-app traffic. |
> | **NodePort** | Outside, through `NodeIP:port` | Mostly a building block that other things use. |
> | **LoadBalancer** | The internet | AWS creates an **NLB** for this Service. Simple, but you get one load balancer per Service. |
> 
> "Build on each other" means a LoadBalancer Service also has a NodePort, and a NodePort Service also has a ClusterIP. Each type adds one more way in.


# Using a NodePort Service

A `NodePort` service exposes a (public) static port, between `30000-32767` by default on each worker node in the cluster, and then maps traffic back to port 80 on any Pod that matches the selector (look `basic-nodeport-service.yaml`).

Check the service with `kubectl get service`:

```
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
myapp-ext    NodePort    172.20.67.211   <none>        80:32015/TCP   5s
```

> [!note]
> 
> With NodePort, clients can connect to pods from outside using `curl http://<external-node-IP>:32691`, assuming the nodes have `EXTERNAL-IP` and SG allowing the port from the client's IP.

Check the node IP with:

```
k get nodes -o wide
```


# Using an Ingress

An Ingress builds on top of services by providing a mechanism to expose HTTP/HTTPS routes outside of the cluster. An Ingress is independent of the underlying services, so a typical use case is to use a single Ingress to provide a central entry point for multiple (micro) services. To use an Ingress, you need an Ingress controller; this is not provided by Kubernetes, so it must be installed (e.g NGINX Ingress controller).

To install the NGINX Ingress controller with no cloud extensions, you can use the following command:

```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.2.0/deploy/static/provider/baremetal/deploy.yaml
```

Verify it with:

```shell
$ kubectl get service ingress-nginx-controller --namespace=ingress-nginx
NAME                       TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)                      AGE
ingress-nginx-controller   NodePort   172.20.234.123   <none>        80:30098/TCP,443:31986/TCP   5s
```

You can see the Ingress controller is exposed as a NodePort service listening on 30098 for HTTP connections and 31986 for HTTPS connections. Normally, we would place a load balancer in front of this NodePort service.

We can use this Ingress service (controller) to simply expose a URL using the `ingress.yaml`.

The Ingress we create uses `annotations` to configure the Ingress controller we created, with the path rules in the `spec` section. The rule states when a request arrives for `myweb.packt.com/login`, you need to send it to the `myapp` service on port 80 and rewrite `/login` to just `/`.

> [!info] Ingress
> 
> Ingress works on one level up, at HTTP (layer 7), and routes requests by hostname and path:
> 
> ```
> shop.example.com/api    →  api Service
> shop.example.com/       →  frontend Service
> admin.example.com       →  admin Service
> ```
> 
> That gives you one load balancer and one entry point for many apps, instead of a separate load balanacer per app.
> 
> It has two parts:
> 
> *   The Ingress resource is just **the routing rules**, written in YAML.
> *   The Ingress controller (e.g `NGINX`) is the program that reads the rules and actually forwards the traffic. Kubernetes doesn't include one, so you install one. The controller itself also runs as ordinary pods behind a Service.


# Using an AWS Load Balancer

As we have an Ingress controller, exposed as a NodePort, and the underlying service(s), we could simply create a load balancer and create a target group for the worker nodes. However, we want to integrate the Ingress controller and load balancer so that as the Ingress controller scales and changes, the load balancer configuration will also change.

Deploy NGINX Ingress controller integrated with AWS load balancer:

```
k apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.2.0/deploy/static/provider/aws/deploy.yaml
```

Verify the controller with `k describe service ingress-nginx-controller -n ingress-nginx`. From the output, we can see the annotations that will create an AWS NLB and also the target group for the Ingress controller running in EKS:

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
Port:                     http  80/TCP
TargetPort:               http/TCP
AppProtocol:              http
NodePort:                 http  32337/TCP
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

We can see the load balancer with `aws elbv2 describe-load-balancers --region us-east-2`:

```yaml
{
    "LoadBalancers": [
        {
            "LoadBalancerArn": "arn:aws:elasticloadbalancing:us-east-2:555044956548:loadbalancer/net/a816d5ed68c6e4345a89fbf858d12617/fcc78129bc86d25a",
            "DNSName": "a816d5ed68c6e4345a89fbf858d12617-fcc78129bc86d25a.elb.us-east-2.amazonaws.com",
            "CanonicalHostedZoneId": "ZLMOA37VPKANP",
            "CreatedTime": "2026-12-08T18:44:01.535000+00:00",
            "LoadBalancerName": "a816d5ed68c6e4345a89fbf858d12617",
            "Scheme": "internet-facing",
            "VpcId": "vpc-02d32456611240269",
...
        }
    ]
}
```

This is a public load balancer (`internet-facing`), so the service is now reacable (through Ingress controller) from the internet.


> [!info] Traffic flow
> 
> ```
> NLB -> controller Service -> health-checked Node -> controller pods -> read Ingress -> pod Service -> pod
> ```
> 
> <span class="comment"></span><!--comment 2026-12-11: Describe in more detail how this traffic reaches from NLB to the node itself-->

> [!info] How the NLB and the Service are connected together
> 
> *   The NLB's name comes from the Service's UID.
> *   The NLB is tagged with the owning Service and cluster:
>     *   `kubernetes.io/service-name=ingress-nginx/ingress-nginx-controller`
>     *   `kubernetes.io/cluster/<cluster>=owned`
> *   The NLB only ever reaches nodes. Once traffic arrives on a NodePort, `kube-proxy` uses the Service's selector to forward it to the controller pods. So "which pods" is decided in K8s, not in AWS.

> [!info] How NLB is created
> 
> *   **Trigger**: You create a Service with `type: LoadBalancer`.
> *   **Watcher**: The service controller running inside the cloud-controller-manager notices the new Service and reads its annotations. It builds an NLB because of `aws-load-balancer-type: nlb`.
> *   **Build**: The controller calls the AWS APIs to create:
>     *   NLB with listeners on 80 and 443;
>     *   a target group whose targets are your worker nodes on the NodePorts;
>     *   a health check on the HealthCheck NodePort `32688`. That port exists because `externalTrafficPolicy: Local`, so only nodes that actually run a controller pod pass the check.
> *   **Write Back**: It writes the NLB's DNS name into the Service's status, which is `LoadBalancer Ingress` line.
> *   **Stay in Sync**: It keeps watching. When nodes join or leave, it updates the target group. When the Service is deleted, it deletes the NLB.


# Several options of Load Balancer <span class="tag"></span><!--tag: custom-note-->

## Option A: ALB (the usual choice for web apps)

```
Internet -> ALB -> app Service -> app pods
```

*   ALB  ≈ NLB + Ingress controller
*   You write an Ingress and ClusterIP services for your apps
*   AWS creates the ALB. The ALB is the ingress controller, so it does the routing itself.

## Option B: NLB + Ingress controller

```
Internet → NLB → Ingress controller pod → app Service -> app pods
```

*   You install the Ingress controller (e.g NGINX).
*   The ingress controller's Service creates a NLB.

Conceptually they're the same: you write Ingress rules, something reads them and routes each request by host and path, and the traffic ends up at your app's Service and pods. Your `rules:` section would look the same in both.

The difference is who does the routing, and where:

|   | Option A | Option B |
| --- | --- | --- |
| Who reads the Ingress rules | The ALB | NGINX (or another in-cluster controller) |
| Where it runs | Outside the cluster, managed by AWS | Inside your cluster, as pods you run |
| Pieces | 1 (ALB) | 2 (NLB + controller) |
| Ingress class | `alb` | `nginx` |
| Annotations | `alb.ingress.kubernetes.io/...` | `nginx.ingress.kubernetes.io/...` |