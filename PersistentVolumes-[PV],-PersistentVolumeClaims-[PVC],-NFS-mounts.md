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

In the above, the given path - "/nexus-data/test/mypod" is NFS mounted & the given storageClassName - "test-pv" is using "NFS Provisioner".
The specified (host)path will be created, if it does NOT exist already, when a Pod which will be using the PVC based on the above PV is created.





