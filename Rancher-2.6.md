# Schedule
* target Fall 2021

# Milestones

* [2.6 Milestone](https://github.com/rancher/rancher/milestone/186)

# Release Notes
TBD

# Targeted Release Goals _(subject to change at any time)_
### Redesigned Rancher User Experience

Rancher 2.6 will feature a new user experience to enable both Kubernetes operators and application teams to leverage the power of Kubernetes. Application teams will be able to use the redesigned cluster dashboard to quickly deploy and observe Kubernetes workloads and services. Users will have a choice to default to a new home page, a specific cluster, or the last cluster they logged into. Admins and operators will have a new UX for configuring settings, auth providers, and provisioning clusters.

### Full lifecycle management for hosted Kubernetes clusters on Microsoft and Google.

Rancher 2.6 will extend lifecycle management capabilities introduced in Rancher 2.5 to AKS and GKE clusters. Users will be able to deploy, upgrade, observe, secure, and configure clusters directly through a single pane of glass. Additionally, Rancher will be able to register existing GKE and AKS clusters so that users can upgrade and configure Kubernetes through Rancher. 


### GitOps Based Cluster Provisioning (Tech Preview)

A new provisioning framework has been built on top of cluster API to enable the provisioning of new RKE 2 clusters. The new provisioning system can be consumed from the UI and GitOps. To standardize RKE2 clusters administrators can create cluster templates using Helm charts and the Rancher Catalog framework. 

## Additional Features
* Rancher and Kubernetes audit logs now contain username as a key.
* Initial support for SLE BCI.
* RKE 2 supports Multus, Calico, and Cillium CNI options.
* Keycloak with OIDC backend auth provider.  
* Logo and color branding options in new UX.
* Ability to add custom links to the cluster navigation menu. 

