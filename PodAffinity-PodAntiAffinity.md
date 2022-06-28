Used to schedule new Pods depending on the existing Pods' labels running on a cluster.


Scenarios:
 
- It can be used to co-locate Pods of two different applications. For example, if you want to have the new Pod(s) of an application (Redis Cache) 
  deployed on the nodes where Pods labelled as "front-end" are already running. (#PodAffinity)

- When you want to deploy the Pods of an application - "X" only on Nodes where one or more Pods of the application - "Y" is not running. 
  (#PodAntiAffinity)

- Deploy Pods of an application only on nodes where the pods of the same application is not running already (#PodAntiAffinity). Example, running only a 
  single instance of "Redis Cache" Pods on every node.


### Inter-pod affinity and anti-affinity


Inter-pod affinity and anti-affinity allow you to constrain which nodes your pod is eligible to be scheduled based on labels of the existing pods...

```
apiVersion: v1
kind: Pod
metadata:
  name: with-pod-affinity
spec:
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchExpressions:
          - key: security
            operator: In
            values:
            - S1
        topologyKey: topology.kubernetes.io/zone
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchExpressions:
            - key: security
              operator: In
              values:
              - S2
          topologyKey: topology.kubernetes.io/zone
  containers:
  - name: with-pod-affinity
    image: k8s.gcr.io/pause:2.0
```

- The affinity on this pod defines one pod affinity rule and one pod anti-affinity rule. 
- In this example, the podAffinity is "requiredDuringSchedulingIgnoredDuringExecution" while the podAntiAffinity is 
  "preferredDuringSchedulingIgnoredDuringExecution". 
- The pod affinity rule says that the pod can be scheduled onto a node only if that node is in the same zone as at least one already-running pod that has 
  a label with key "security" and value "S1". (More precisely, the pod is eligible to run on node N if node N has a label with key 
  topology.kubernetes.io/zone and some value V such that there is at least one node in the cluster with key topology.kubernetes.io/zone and value V that 
  is running a pod that has a label with key "security" and value "S1".) 
- The pod anti-affinity rule says that the pod should not be scheduled onto a node if that node is in the same zone as a pod with label having key 
  "security" and value "S2".

**Interpod Affinity and AntiAffinity can be even more useful when they are used with higher level collections such as ReplicaSets, StatefulSets, Deployments, etc. One can easily configure that a set of workloads should be co-located in the same defined topology, eg., the same node.**


### A Practical scenario

In a three node cluster, a web application has in-memory cache such as redis. We want the web-servers to be co-located with the cache as much as possible.

Here is the yaml snippet of a simple redis deployment with three replicas and selector label app=store. The deployment has PodAntiAffinity configured to ensure the scheduler does not co-locate replicas on a single node. **The idea is to have only one redis (cache) pod on each node.**

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-cache
spec:
  selector:
    matchLabels:
      app: store
  replicas: 3
  template:
    metadata:
      labels:
        app: store
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values:
                - store
            topologyKey: "kubernetes.io/hostname"
      containers:
      - name: redis-server
        image: redis:3.2-alpine
```


The below yaml snippet of the webserver deployment has podAntiAffinity and podAffinity configured. This informs the scheduler that all its replicas are to be co-located with pods that have selector label app=store. This will also ensure that each web-server replica does not co-locate on a single node.


```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-server
spec:
  selector:
    matchLabels:
      app: web-store
  replicas: 3
  template:
    metadata:
      labels:
        app: web-store
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values:
                - web-store
            topologyKey: "kubernetes.io/hostname"
        podAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values:
                - store
            topologyKey: "kubernetes.io/hostname"
      containers:
      - name: web-app
        image: nginx:1.16-alpine
```


If we create the above two deployments, our three node cluster should look like below.

| node-1      | node-2       | node-3       |
| ----------- | --------     | --------     |
| webserver-1 | webserver-2  | webserver-3  |
| cache-1     | cache-2	     | cache-3      |


As you can see, all the 3 replicas of the web-server are automatically co-located with the cache as expected.
```
kubectl get pods -o wide
```

The output is similar to this:
```
NAME                           READY     STATUS    RESTARTS   AGE       IP           NODE
redis-cache-1450370735-6dzlj   1/1       Running   0          8m        10.192.4.2   kube-node-3
redis-cache-1450370735-j2j96   1/1       Running   0          8m        10.192.2.2   kube-node-1
redis-cache-1450370735-z73mh   1/1       Running   0          8m        10.192.3.1   kube-node-2
web-server-1287567482-5d4dz    1/1       Running   0          7m        10.192.2.3   kube-node-1
web-server-1287567482-6f7v5    1/1       Running   0          7m        10.192.4.3   kube-node-3
web-server-1287567482-s330j    1/1       Running   0          7m        10.192.3.2   kube-node-2
```


In case, instead of 3, if you try with 4 replicas for the above deployments on the 3 node cluster,  only 3 replicas will be created and 4"th one will go to "PENDING" state. It can not be scheduled due to the given PodAntiAffinity.

