## What does Kontainer Engine v2 (KEv2) refer to
KEv2 refers to our operators for managing cloud provider clusters and their integration into rancher. It is called KEv2 to distinguish it from the old way of provisioning cloud provider clusters, KEv1.

Current operators:
[EKS operator](https://github.com/rancher/eks-operator)
[AKS operator - WIP](https://github.com/rancher/aks-operator)
[GKE operator - WIP](https://github.com/rancher/gke-operator)

KEv1 used pluggable GRPC server (drivers) and dynamic configs (really just interface maps in the CRD with a schema dynamically built depending on values retrieved from their driver).

KEv2 uses "operators" which are separate projects containing controllers that react to a CRD. The project is imported into rancher as a package and the spec of the CRD it uses to provision clusters is added to the rancher Cluster struct as a config.

## How does a KEv2 Operator Work
A KEv2 operator watches a CRD, such as `EKSClusterConfig`. When the CR of that type is created the operator looks at whether the spec indicated it is imported or not. If it is not import then the operator attempts to provision a cluster matching the spec. If it is imported the the cluster attempts