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
  persistentVolumeReclaimPolicy: Recycle
  hostPath:
    path: /nexus-data/test
```

In the above, the given path - "/nexus-data/test" is NFS mounted & the given storageClassName - "test-pv" is using "NFS Provisioner".

Here, "/nexus-data" is the NFS mount. The sub-directory - "test" is created every time while creating the above PV.





