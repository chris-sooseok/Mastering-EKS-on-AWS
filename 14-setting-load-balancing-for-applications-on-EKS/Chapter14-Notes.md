# Load balancers in AWS

There are a number of different types of LBs available in AWS, but we will focus on the two types of ELBs commonly used with EKS: the **ALB** and the **NLB**.

An ELB can be either external or internal, but not both. External means that it is accessible from the internet, and internal means it can only be accessed from the VPC or internal addresses that have a route to the VPC hosting the ELB. The following diagram illustrates both ELB options:

![AWS ELB](images/Screenshot-2026-12-21-at-3.28.33-PM.png)