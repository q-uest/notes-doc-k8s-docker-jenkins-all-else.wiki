Go through this first:
https://jayendrapatil.com/google-kubernetes-engine-gke/





# Google Kubernetes Engine – GKE

* Google Kubernetes Engine – GKE  provides a managed environment for deploying, managing, and scaling containerized applications using Google infrastructure.


### Standard vs Autopilot Cluster

**Standard**

* Provides advanced configuration flexibility over the cluster’s underlying infrastructure.
* Cluster configurations needed for the production workloads are determined by you

**Autopilot**

* Provides a fully provisioned and managed cluster configuration.
* Cluster configuration options are made for you.
* Autopilot clusters are pre-configured with an optimized cluster configuration that is ready for production workloads.
* GKE manages the entire underlying infrastructure of the clusters, including the control plane, nodes, and all system components.



<img width="879" alt="GKE-Autopilot-vs-Standard-Clusters" src="https://user-images.githubusercontent.com/33920550/178143040-86f420cf-c569-40bf-a17a-f0c1a537442a.png">



## Zonal vs Regional Cluster

### Zonal clusters

* Zonal clusters have a single control plane in a single zone.
* Depending on the availability requirements, nodes for the zonal cluster can be distributed in a single zone or in multiple zones.

### Single-zone clusters

* Master -> Single Zone & Workers -> Single Zone
* A single-zone cluster has a single control plane running in one zone
* Control plane manages workloads on nodes running in the same zone

### Multi-zonal clusters

* Master -> Single Zone & Workers -> Multi-Zone
* A multi-zonal cluster has a single replica of the control plane running in a single zone and has nodes running in multiple zones.
* During an upgrade of the cluster or an outage of the zone where the control plane runs, workloads still run. However, the cluster, its nodes, and its workloads cannot be configured until the control plane is available.
* Multi-zonal clusters balance availability and cost for consistent workloads.

### Regional clusters

* Master -> Multi Zone & Workers -> Multi-Zone
* A regional cluster has multiple replicas of the control plane, running in multiple zones within a given region.
* Nodes also run in each zone where a replica of the control plane runs.
* Because a regional cluster replicates the control plane and nodes, it consumes more Compute Engine resources than a similar single-zone or multi-zonal cluster.



![image](https://user-images.githubusercontent.com/33920550/178143166-e1871eaf-2b05-46b3-9489-d9c4804041e8.png)


======

Reference:
https://devopscube.com/setup-kubernetes-cluster-google-cloud/


ssh'ing to cluster nodes:

