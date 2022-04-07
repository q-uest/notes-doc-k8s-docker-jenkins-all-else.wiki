   #PV#PVC#PERSISTENT VOLUME#PERSISTENT VOLUME CLAIMS#

1. Can you delete a PV which is still in use by a Pod?

   No, you can not. Kubernetes uses the "Storage Object in Use Protection feature" to prevent it from happening. The purpose of the this feature is to 
   ensure that PersistentVolumeClaims (PVCs) in active use by a Pod and PersistentVolume (PVs) that are bound to PVCs are not removed from the system, as 
   this may result in data loss.

1. What will happen if you delete a PVC when it is used by a Pod?

   It won't delete the PVC rightaway, it sets the status of the PVC to "Terminating" but waits until the Pod is deleted. You could check the PVC's status 
   by "describe"-ing it. The PVC would be deleted as soon as the Pod which was using it got deleted.

1. Would it possible to recover data from a deleted PVC by mistake?

   It is possible only if the "Reclaim Policy" of the PV which was used by the deleted PVC is "Retain". With "Retain" policy, when the 
   PersistentVolumeClaim (PVC) is deleted, the PersistentVolume still exists (the associated storage asset still exists in its external infrastructure 
   such as AWS EBS, GCE PE, Azure Disk etc.) and the volume is conHosidered "released". But it is not yet available for 
   another claim because the previous claimant's data remains on the volume.

1. How do you manually recover data from a deleted PVC? (the PVC's PV has "Reclaim Policy"="Retain")?

   Delete the PV and create a new one with the same storage asset definition. You could see all the existing data remain there.

1. What option would you go with, if you want to remove the volume and do not need any data on it?

   Choose the Reclaim Policy "Delete". The underlying volumes' plugins support this feature, this removes the PersistentVolume object from Kubernetes, as         
   well as the associated storage asset in the external infrastructure.

1. In what way, while creating a PV only you can ensure it is to be reserved for the intended PVC only that you will create?

   Specify the relevant PersistentVolumeClaim in the claimRef field of the PV so that other PVCs can not bind to it.
   This is useful if you want to consume PersistentVolumes that have their claimPolicy set to Retain, including cases where you are reusing an existing   
   PV
   
1. How do you expand a storage volume of NFS type?

   First of all, the Storage provisioner being used should support the expand operation. If it does, the prerequisites are:

   The steps to be performed,
   
   
   1) The NFS StorageClass & BackendStorageClass must support volume expansion, which can configure by editing the StorageClass definition to have 
      "allowVolumeExpansion: true".

   2) Resize NFS volume by editing backend PVC spec.resources.requests.storage to reflect the newly desired size, which must be greater than the original 
      size.

   3) Wait till success expansion of backend PVC i.e .status.capacity.storage should match with spec.resources.requests.storage.

   4) Update the NFS PV capacity manually, if necessary.

   5) Update the NFS PVC capacity.
   
   Example:
   https://github.com/openebs/dynamic-nfs-provisioner/blob/develop/docs/tutorial/nfs-volume-resize.md.

1. How do you recover a PVC if the "expand" operation against an underlying storage has failed?

   If expanding underlying storage fails, the cluster administrator can manually recover the Persistent Volume Claim (PVC) state and cancel the resize 
   requests. Otherwise, the resize requests are continuously retried by the controller without administrator intervention.

   * Mark the PersistentVolume(PV) that is bound to the PersistentVolumeClaim(PVC) with Retain reclaim policy.
   * Delete the PVC. Since PV has Retain reclaim policy - we will not lose any data when we recreate the PVC.
   * Delete the claimRef entry from PV specs, so as new PVC can bind to it. This should make the PV Available.
   * Re-create the PVC with smaller size than PV and set volumeName field of the PVC to the name of the PV. This should bind new PVC to existing PV.
   * Don't forget to restore the reclaim policy of the PV.


1. The PV's volume access modes, such as ReadWriteOnce, ReadOnlyMany, ReadWriteMany & ReadWriteOncePod are set at what level? Node or Pod?
   
   While the PV's with ReadWriteMany & ReadOnlyMany could be mounted and used by multiple nodes, the ReadWriteOnce could be used only by a single node 
   which may have multiple pods pointing to the PV.

   ReadWriteOncePod works at a Pod level and could be mounted and used by a single Pod in the cluster.
  
1. What is the use case for access modes, "ReadWriteOnce" & "ReadWriteMany"?

             **   NEED TO CHECK**


1. How to ensure a particular PVC is read & write by a single Pod in a cluster?

   Setting the accessmode of a PV  to "ReadWriteOncePod" ensures the volume can be mounted as read-write by a single Pod only. Use this,  if you want to 
   ensure that only one pod across whole cluster can read that PVC or write to it.

1. Can you find out whether a Pod is using a PVC and what it's name?
   The field - "Used By" from the below command will have the Pod's name which is currently using the PVC.

   ```
   kubectl describe pvc <PVC-NAME>
   ```
   
   #secret#
1. Can you update/change a key's value of a secret object which is already mounted onto a Pod?

   No, it is not possible. The Pod needs to be recreated after updating the secret.

   #pod behaviour#restart pod#

1. Can you restart a failed POD in kubernetes?

   Can not be done directly. 

   Delete and recreate if yaml file is available.

   if the pod is not created as a result of a ReplicaSet or a Deployment object and the pod's spec is not available, use the below method:

     * Extract the spec (yaml) & use replace command to recreate it as below:

     ```
     kubectl get pod/sonarqube-ui-test -o yaml| kubectl replace --force -f -
     ```

1. What is init containers in Kubernetes? 

   https://kubernetes.io/docs/concepts/workloads/pods/init-containers/ 
   The containers that are started up to complete certain prerequisite  conditions before starting up those regular/app containers in a POD. 
 
    The one or more init containers will run sequentially. Each init  container must succeed before the next can run. When all of the init containers have run to completion, kubelet  initializes the application containers for the pod and runs them as usual. 
    The usage examples of init containers:  
    1) Starting the application containers only after confirming the  required database & application services are started  up. 
    2) Clone the static web application files from a SCM like Github to a  shared volumes before starting up the web server  container to serve the same. 



1. Are existing labels assigned to a Pod are modifiable? 
   yes, they're modifiable with "--overwrite" option as in the below  example. 

   kubectl label po kubia-manual-v2 env=debug --overwrite 

1. What is canary release? 

     A canary release is when you deploy a new version of an application  next to a stable version, and      only let a small fraction of users hit the new version to see how it behaves befor  rolling out to      all users. This prevents a bad 
 release from being exposed to too many users. 

1. How do you list pods that do not have a particular label,for  example env included? 

    kubectl get po -l "|env" 
 
1. How do you list all the pods categerized by providing 2 different  values using labels? 

   ```
   kubectl get po -l env in (prod,devel) 
   ```

1. How do you schedule a pod on  specific nodes? 

   Nodes also could be labeled like Pods. So, adding a label to the  concerned nodes and specifying it in the 
   "nodeSelector" clause while creating the pod will do. 


1. How do you schedule a pod to a specific node? 

   Each node has a unique label with the key kubernetes.io/hostname and  value set to the actual hostname of the node.  But, setting the nodeSelector to a specific node by using this may  lead to pod being unscheduleable if the node is  offline. Hence, it is recomended to use label selectors which  logically group the nodes. 

1. Can annotations be used in place labels? 
   No, though annotations are similar to labels but they are not mean  for that. Annotations can hold much larger 
 information and primarily meant to be used by tools. 

1. What is the need for namespaces? 

   It is used to split complex systems with numerous components into  smaller distinct groups. They can also be used to separate resources in a multi-tenant environment, splitting up  resources into production,development, and QA  environments, or in any other way needed. 

1. What are those different mechanisms that Kubernetes adopt to do liveness probe against a container? 

    a) HTTP GET : Performs an HTTP GET request on the container's IP  address, a port and path. If it receives a response and the response code does not represent an error, the probe is  considered successful. 
    b) TCP socket probe: If the TCP connection to the specied port of the  container is established successfully, the probe is successful. 
    c) EXEC Probe: Executes an arbitrary command inside the container and  checks the command's exit status code. If it is  0, the probe is successful, else it's considered as a failure. 

1. What are the additional properties that can be used for liveness  probe? 

   The main ones are DELAY, TIMEOUT,PERIOD, FAILURE &  initialDelaySeconds. 
 For example,  Setting the DELAY=0 dictates the probing begins immediately after the  container is started.  The TIMEOUT=1 dictates the container must returns the response in 1  second, otherwise the probe is considered as a 
 failure. The PERIOD=10 dictates the probe should occur for every 10  seconds. The FAILURE=3 dictates, the container 
 gets restarted after 3 consecutive failures. And, the  INITIALDELAYSECONDS to set intial delay, to avoid the starting 
 of probing as soon as the container starts . 
 
1. How do you obtain the log of a crashed container? 

   ```kubectl logs <POD> --previous ```

1. What happens to the existing Pods when you change the label  selector such that those Pods fall out of the scope of a replication  controller? 

   The replication controller stops caring about those pods. It will  continue to create and manage the pods as per the changed label. 

1. What are the use cases for Daemon set? 

   Log collector and resource monitor on every node. 
 
1. What do you do if you want to run a batch job for every 30  minutes? 

   Create a cronjob (kind) providing schedule in the spec like how a  typical cronjobs are setup in Linux and all. 

 
1. Is it possible to make a service to support multiple port numbers? 

   Yes, it is. The required ports that a Pod listens on could be  configured to support in a service. 
 
1. What is the advantage of defining names for ports in a service? 

   It enables you to change the port number in a Pod without having to  change the service spec. 

   Example: 

   ```
   apiVersion: v1  
   kind: Service  
   metadata:  
     name: kubia  
     spec:  
       ports:  
       - name: http  
         port: 80  
         targetPort: http  
       - name: https  
         port: 443  
         targetPort: https 
      ```

1. How do you use your service with FQDN to access your application,  instead of using Service's Cluster-IP? 

   Use the following format: 
   <SERVICE_NAME>.<domain suffix> 
    Look for domain suffixes inside a container in /etc/resolv.conf. 
    example: 
      kubia.default.svc.cluster.local 
    Use it as below in a command: 
 
    ```
    kubectl exec -it kubiars-ltpmv -- curl  http://kubia.default.svc.cluster.local 
    ```
 
1. Why a curl command works with the service name & domain suffix  combo while ssh or ping do not work ? 

   It is because the service's cluster IP is virtual IP, and only has  meaning when it is combined with the service port. 

1. What happens when a new Pod/ReplicaSet is created with the same  selector that an existing service is supporting? For 
 example, while a service was configured to support a replicaset with  2 replicas having selector label as "myname: 
 kubia", another replicaset with 2 replicas with the same label is  configured. 
 
  The service goes by the selector label and will start supporting the  new replicasets too. It will include the end 
 points of both the replicasets and eventually will have 4 end points.  Hence, we should exercise caution while providing selector labels to  the objects. 

 
1. How will the front-end pods connect/reach to the backend database  pod? 

   The database backend pod is exposed by a service which is used by the  frontend pods.  The front-end pods will get the IP address and port of the backend  service via environment variables or DNS lookups.  The DNS is configured in /etc/resolv.conf file inside the pod's  container. 

1. How a service redirects the incoming connections to the  corresponding pods? 

   Although the pod selector is configured in the service spec, it's not  used directly when redirecting incoming connections. Instead, the  selector is used to build a list of IPs and ports, which is then  stored in the endpoints resource. When a client connects to the  service, the service proxy selects one of those IP and port pairs and  redirects to the corresponding server. 
