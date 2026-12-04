# Understanding key Kubernetes concetps

Kubernetes clusters have two categories of users: **service accounts** managed by Kubernetes, and **normal users** (administrators, developers, etc). K8s is extensible by design and supports multiple authentication plugins.

Using the client certificates' plugin, users are considered authenticated when they furnish a valid certificate signed by the cluster's **certificate authority** (CA).

With a valid certficate, K8s determines the username from the common name field in the **Subject** (e.g., `/CN=bob`) while the group information is provided by the Organization field (e.g., `/O=dev`). From this point onwards, the **RBAC** sub-system will determine whether the user is authorized to perform a particular operation on a resource.

In order to generate the certificate for a normal user, you need to generate a PKI private key and CSR (CertificateSigningRequest object) using an operating system tool such as OpenSSL and then export the CSR request in base64 encoding for **signing by the cluster CA**.

> To even submit that CSR object to the API server, you need to already be authenticated with RBAC rights to `create` CSRs