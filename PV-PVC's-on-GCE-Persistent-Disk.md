# PV/PVC's on GCE Persistent Disk


**kubectl get sc**

```
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
premium-rwo          pd.csi.storage.gke.io   Delete          WaitForFirstConsumer   true                   9h
standard (default)   kubernetes.io/gce-pd    Delete          Immediate              true                   9h
standard-rwo         pd.csi.storage.gke.io   Delete          WaitForFirstConsumer   true                   9h

```



StatefulSet provides a key named as volumeClaimTemplates. With that, you can request the PVC from the storage class dynamically.

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  replicas: 1
  serviceName: mysql
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      terminationGracePeriodSeconds: 10
      containers:
        - name: mysql
          image: mysql:5.6
          ports:
            - name: tpc
              protocol: TCP
              containerPort: 3306
          env:
            - name: MYSQL_ROOT_PASSWORD
              value: root
          volumeMounts:
            - name: mysql-pvc
              mountPath: /var/lib/mysql
  volumeClaimTemplates:
    - metadata:
        name: mysql-pvc
      spec:
        storageClassName: standard-rwo
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 5Gi
```



**kubectl get pvc**

```
NAME                STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
mysql-pvc-mysql-0   Bound    pvc-10f6fc7d-8d74-4851-91a5-03a7ce882341   5Gi        RWO            standard-rwo   8m27s
```


========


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

