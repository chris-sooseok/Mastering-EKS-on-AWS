# Service

A Service gives a group of pods one address that doesn't change, and it spreads incoming traffic across them.

*   It picks pods by label through selector.
*   It deals with two ports:
    *   `port` is what clients connect to on the Service
    *   `targetPort` is where the app is listening inside the pod
    *   If you leave `targetPort` out, it's the same as `port`.

The three Service types build on each other:

| Type | Reachable from | Notes |
| --- | --- | --- |
| **ClusterIP (default)** | Inside the cluster only | The default. Used for app-to-app traffic. |
| **NodePort** | Outside, through `NodeIP:port` | Mostly a building block that other things use. |
| **LoadBalancer** | The internet | AWS creates an **NLB** for this Service. Simple, but you get one load balancer per Service. |

"Build on each other" means a LoadBalancer Service also has a NodePort, and a NodePort Service also has a ClusterIP. Each type adds one more way in.

# Ingress

An Ingress is not a Service type. It works one level up, at HTTP (layer 7), and routes requests by hostname and path:

```
shop.example.com/api    →  api Service
shop.example.com/       →  frontend Service
admin.example.com       →  admin Service
```

That gives you one load balancer and one entry point for many apps, instead of a separate load balanacer per app.

It has two parts:

*   The Ingress resource is just **the routing rules**, written in YAML.
*   The Ingress controller is the program that reads the rules and actually forwards the traffic (e.g `NGINX`). Kubernetes doesn't include one, so you install one. The controller itself runs as ordinary pods behind a Service

# How outside traffic flows

## Option A: ALB (the usual choice for web apps)

```
Internet -> ALB -> app Service -> app pods
```

*   ALB  ≈ NLB + Ingress controller
*   You write an Ingress and ClusterIP services for your apps
*   AWS creates the ALB. The ALB is the ingress controller, so it does the routing itself.

## Option B: NLB + Ingress controller

```
Internet → NLB → Ingress controller → app Service -> app pods
```

*   You install the Ingress controller (e.g NGINX).
*   The ingress controller's Service creates a NLB.

Conceptually they're the same: you write **Ingress rules**, something reads them and routes each request by host and path, and the traffic ends up at your app's **Service** and pods. Your `rules:` section would look the same in both.

The difference is **who does the routing, and where**:

|   | Option A | Option B |
| --- | --- | --- |
| Who reads the Ingress rules | The ALB | NGINX (or another in-cluster controller) |
| Where it runs | Outside the cluster, managed by AWS | Inside your cluster, as pods you run |
| Pieces | 1 (ALB) | 2 (NLB + controller) |
| Ingress class | `alb` | `nginx` |
| Annotations | `alb.ingress.kubernetes.io/...` | `nginx.ingress.kubernetes.io/...` |