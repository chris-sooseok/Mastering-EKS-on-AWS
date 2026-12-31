# Using an ALB with your application

1.  The first thing we will do is create the **namespace** for the application components

```yaml
kind: Namespace
apiVersion: v1
metadata:
  name: game-2048
  labels:
    name: game-2048
```

2.  Next, we will create a **deployment** of three Pods using the official Docker image and expose port `80` on each of the Pods in the deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: game-2048
  name: deployment-2048
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: app-2048
  replicas: 3
  template:
    metadata:
      labels:
        app.kubernetes.io/name: app-2048
    spec:
      containers:
      - image: public.ecr.aws/l6m2t8p7/docker-2048:latest
        imagePullPolicy: Always
        name: app-2048
        ports:
          - containerPort: 80
```

3.  Finally, we create a **`NodePort`** service to expose the Pod outside of the EKS cluster:

```yaml
apiVersion: v1
kind: Service
metadata:
  namespace: game-2048
  name: service-2048
spec:
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
  type: NodePort
  selector:
    app.kubernetes.io/name: app-2048
```

4.  So far, we haven't done anything different to many of the services we have deployed throughout the book. The key difference is in the following snippet, where the Ingress uses the `alb.ingress` annotations to define the type of ALB to create, in this case, an external ALB with a target group based on IP addresses. The ALB is a Layer 7 proxy, so we also have to define what path and port to register.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  namespace: game-2048
  name: ingress-2048
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing # exterma;
    alb.ingress.kubernetes.io/target-type: ip # target group based on IP
spec:
  ingressClassName: alb
  rules:
    - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: service-2048 # target group is the Service we just created
            port:
              number: 80
```

> [!note] ALB listener's rules
> 
> The above Ingress `rules` are what [[Chapter14-Notes#^afo458|↗]] points out.
> 
> You don't edit listener rules yourself, but the controller **owns** them.
> 
> *   You change the **Ingress YAML**, and the controller updates the listener rules to match.
> *   If you edit the rules in the console, the controller overwrites your changes when it syncs.
> 
> You can also have more than one Ingress for one ALB, for example, when teams or namespaces are sharing it, in which case you will use `IngressGroup`.

5.  The ALBC controller will see the annotations in the manifest and **make calls to the AWS API** to create an external ALB listening on port `80` and a target group with the Pod's IP addresses defined as targets, which are registered with the service we created as part of the manifest.
6.  If we look at the deployed Pods using the `kubectl` command, we can see their IP addresses:

```
$ kubectl get po -o wide -n game-2048
NAME                              READY   STATUS    RESTARTS   AGE   IP               ...
deployment-2048-7ff458c9f-fwx6h   1/1     Running   0          26m   192.168.9.154
deployment-2048-7ff458c9f-k5ns5   1/1     Running   0          26m   192.168.42.16
deployment-2048-7ff458c9f-v6mqw   1/1     Running   0          26m   192.168.87.245
```

7.  Now, if we go to the **EC2 | Load Balancers** section of the AWS console, you will see the ALB created for the application.
8.  If we look at the associated **Target groups**, we can see the spec configuration we configured on the manifest: an IP target group listening on port `80`.
9.  If we open up the target group and look at **Registered targets**, we will se the IP addresses of the targets, which corresponds to the Pod IP addresses. Under **Health checks**, you can also see the ALB sends traffic to the pods at `/` on port `80` for health checks.
10.  If you now browse to the **ALB DNS** name, you will be presented with the game screen.