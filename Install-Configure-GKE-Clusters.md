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


## Route-Based Cluster vs VPC-Native Cluster

* Refer blog post @ [Google Kubernetes Engine Networking](https://jayendrapatil.com/google-kubernetes-engine-networking/)


### Private Cluster

* Private clusters help isolate nodes from having inbound and outbound connectivity to the public internet by providing nodes with internal IP addresses only.
* External clients can still reach the services exposed as a load balancer by calling the external IP address of the HTTP(S) load balancer
* Cloud NAT or self-managed NAT gateway can provide outbound internet access for certain private nodes
* By default, [Private Google Access](https://jayendrapatil.com/google-cloud-virtual-private-cloud-vpc/#VPC_Private_Access_Options) is enabled, which provides private nodes and their workloads with limited outbound access to Google Cloud APIs and services over Google’s private network.
* The defined VPC network contains the cluster nodes, and a separate Google Cloud VPC network contains the cluster’s control plane.
* The control plane’s VPC network is located in a project controlled by Google. The Control plane’s VPC network is connected to the cluster’s VPC network with VPC Network Peering. Traffic between nodes and the control plane is routed entirely using internal IP addresses.
* Control plane for a private cluster has a private endpoint in addition to a public endpoint
* Control plane public endpoint access level can be controlled

* Public endpoint access disabled
> * Most secure option as it prevents all internet access to the control plane
> * Cluster can be accessed using Bastion host/Jump server or if Cloud Interconnect and Cloud VPN have been configured from the on-premises network to connect to Google Cloud.
> * Authorized networks must be configured for the private endpoint, which must be internal IP addresses
* Public endpoint access enabled, authorized networks enabled:
> * Provides restricted access to the control plane from defined source IP addresses
* Public endpoint access enabled, authorized networks disabled
> * Default and least restrictive option.
> * Publicly accessible from any source IP address as long as you authenticate.
* Nodes always contact the control plane using the private endpoint.




======

Reference:
https://devopscube.com/setup-kubernetes-cluster-google-cloud/


ssh'ing to cluster nodes:

