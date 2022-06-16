# PV/PVC's on GCE Persistent Disk



**Persistent Volume(PV on GCE Persistent Disk)**


```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mongo-pv1
spec:
  accessModes:
    - ReadWriteOnce
  capacity:
    storage: 5Gi
  gcePersistentDisk:
    pdName: mongodb-disk1
    fsType: ext4
```

PVC:

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongo-pvc1
metadata:
  name: mongo-pvc1
spec:
  storageClassName: ""
  accessModes:
    - ReadWriteOnce
  volumeName: mongo-pv1
  resources:
    requests:
      storage: 5Gi
```

