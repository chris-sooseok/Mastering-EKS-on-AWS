# Deploying pods with Amazon storage

In some cases, you might want to share data between containers in the Pod, maintain the state or content between reboots/re-deployments/crashes, or share data between Pods, in which case you need some sort of persistent storage.

This chapter looks at how you can use **EBS** and **EFS** to persist the container state or content across multiple containers, Pods, or deployments.


> Taking notes or reading this chapter when needed