# Using an NLB with your application

We reuse `namespace` and `Deployment` specifications from the [[using-ALB-with-your-application]] example.

1.  As the NLB is an L4 LB, we don't need the **Ingress** object, but we need to modify the **Service** definition. We define the same thing as the ALB annotations, taht is, the type of NLB and target group, but not in Ingress manifest, but in Service manifest. As this is a Service, we then define the ports rather than the paths. In the example below, an external NLB will be created with an IP target group and expose port `80`, which maps to the backend port `80`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nlb-service
  namespace: game-2048
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: external
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
spec:
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
  type: LoadBalancer
  selector:
    app.kubernetes.io/name: app-2048
```

2.  As before, the ALBC controller will see the annotations and make calls to the AWS API to create an external NLB listening on port `80` and a target group with the Pods' IP addresses defined by the `selector` statement.
3.  Now, if we go to the **EC2 | Load Balancers** section of the AWS console, you will see the LB created for the application.
4.  If we review the associated **Target groups** and **Registered targets**, we can see the same Pod IP addresses are associated with the NLB.
5.  Again, a health check has been automatically created, but as this is a Layer 4 LB, the health check is port-based.
6.  If you browse to the DNS name of the NLB, you will see the same game screen as the ALB.