Note:


* StorageClassName should be provided for both, PV & PVC and it should match.

* The (host) Path with a PV is created, if it does not exist on the host machine at the time of creating a Pod whose PVC is based on the PV.



===

StorageClass:

```
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: test-pv
parameters:
  type: pd-standard
provisioner: cluster.local/nfs-subdir-external-provisioner
allowVolumeExpansion: true
reclaimPolicy: Retain
```


Create PV:

```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: test-pv
  namespace: jenkins
spec:
  storageClassName: test-pv
  accessModes:
  - ReadWriteOnce
  capacity:
    storage: 1Gi
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /nexus-data/test/mypod

```

* In the above, the given path - "/nexus-data/test/mypod" is NFS mounted & the given storageClassName - "test-pv" is using "NFS Provisioner".

* The specified (host)path will be created, if it does NOT exist already, when a Pod is created (which will be using this PV/PVC). The directory has the 
  following permissions:

  drwxr-xr-x 2 root root 4096 Mar 28 03:29 mypod

====

PVC:

```
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: test-pvc
spec:
  accessModes:
    - "ReadWriteOnce"
  resources:
    requests:
      storage: "1Gi"
  volumeName: test-pv
  storageClassName: test-pv
```




