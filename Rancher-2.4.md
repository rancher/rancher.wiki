# Schedule
* Shipped: Mar 30, 2020

# Milestones

* [2.4 Milestone](https://github.com/rancher/rancher/milestone/182)

# Release Notes

* [2.4.7 Release Notes](https://github.com/rancher/rancher/releases/tag/v2.4.7)
* [2.4.6 Release Notes](https://github.com/rancher/rancher/releases/tag/v2.4.6)
* [2.4.5 Release Notes](https://github.com/rancher/rancher/releases/tag/v2.4.5)
* [2.4.4 Release Notes](https://github.com/rancher/rancher/releases/tag/v2.4.4)
* [2.4.3 Release Notes](https://github.com/rancher/rancher/releases/tag/v2.4.3)
* [2.4.2 Release Notes](https://github.com/rancher/rancher/releases/tag/v2.4.2)
* [2.4.0 Release Notes](https://github.com/rancher/rancher/releases/tag/v2.4.0)

# Release Goals

Rancher 2.4 continues the journey of bringing multi-cluster management and a consistent managed Kubernetes everywhere. 

## Improved Rancher Scalability. 

The proliferation of Kubernetes clusters from branch, data center, cloud and edge.  Rancher 2.4 aims to manage 1,000+ clusters and 100,000 nodes attached to a single control plane.  

## Zero Downtime RKE Cluster Upgrades

Rancher 2.4 is bringing zero downtime cluster upgrades to  your RKE clusters. Starting in 2.4 cluster operators will have control over when etcd, control plane and worker nodes are upgraded. Application workloads will stay running as nodes are upgraded in configurable batch sizes. Leveraging Kubernetes, all system components deployed through add ons will maintain availability throughout the upgrade process. 

## CIS Compliance Scanning and Alerting

The industry has agreed the CIS Kubernetes benchmark is the standard for hardening a Kubernetes cluster. In Rancher 2.4, cluster operators can configure CIS benchmark scans of their clusters to ensure compliance. The results can be shared with auditors and security teams for verification of compliance. Operators can be alerted if any node falls out of compliance within the cluster. 

# Additional Features

## K3s as a supported Rancher HA distribution

New Rancher HA installations can be installed on K3s clusters with external SQL databases. Simplifies cluster administration with no need to operate etcd. Management of the database can be offloaded to hosted solutions like RDS running MySQL. 

## Authorization improvements:

* Admins can create and customize global roles within Rancher.
* Rancher admins can assign groups to global roles. This will allow for the Rancher Admin role to be assigned to a group.
