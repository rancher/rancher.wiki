## What does Kontainer Engine v2 (KEv2) refer to
KEv2 refers to our operators for managing cloud provider clusters and their integration into rancher. It is called KEv2 to distinguish it from the old way of provisioning cloud provider clusters, KEv1.

Current operators:

* [EKS operator](https://github.com/rancher/eks-operator)

* [AKS operator - WIP](https://github.com/rancher/aks-operator)

* [GKE operator - WIP](https://github.com/rancher/gke-operator)

KEv1 used pluggable GRPC server (drivers) and dynamic configs (really just interface maps in the CRD with a schema dynamically built depending on values retrieved from their driver).

KEv2 uses "operators" which are separate projects containing controllers that react to a CRD. The project is imported into rancher as a package and the spec of the CRD it uses to provision clusters is added to the rancher Cluster struct as a config.

## How does a KEv2 Operator Work
A KEv2 operator watches a CRD, such as `EKSClusterConfig`. When the CR of that type is created the operator looks at whether the spec indicated it is imported or not. If it is not import then the operator attempts to provision a cluster matching the spec. If it is imported the controller attempts to apply any non-nil fields to the upstream cluster. As the cluster goes through the provisioning lifecycle the `phase` field on `status` should change. The states for clusters are as follows:

* `""`: lifecycle is just beginning

* `provisioning`: the cluster is being provisioned

* `active`: the cluster is active and no updates are being processed

* `updating`: the cluster is currently processing an update and will return to `active` once finished

The status contains a field called `failureMessage`, if it is not empty then the cluster is failing in which ever state it is in. Updates can still be applied to the spec to try to resolve the failure.

## How does rancher integrate with the KEv2 Operators:
Each operator project is imported into rancher as a package in go mods. Each operator's spec struct that it uses for provisioning is added to the rancher Cluster struct/CRD a config field. For example, the Cluster struct contains the field:

```
EKSConfig                            *EKSClusterConfigSpec          `json:"eksConfig,omitempty" yaml:"eksConfig,omitempty"
````