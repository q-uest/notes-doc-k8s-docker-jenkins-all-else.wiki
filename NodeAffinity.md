Node affinity is conceptually similar to nodeSelector -- it allows you to constrain which nodes your pod is eligible to be scheduled on, based on labels on the node.

There are currently two types of node affinity, called

1. requiredDuringSchedulingIgnoredDuringExecution ( Hard ) 
      
   specifies rules that must be met for a pod to be scheduled onto a node, similar to node selector

1. preferredDuringSchedulingIgnoredDuringExecution ( Soft )
   
   scheduler will try to enforce but will not guarantee.


Here's an example of a pod that uses node affinity:

```apiVersion: v1
kind: Pod
metadata:
  name: with-node-affinity
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 10
        preference:
          matchExpressions:
          - key: most-pref-node
            operator: In
            values:
            - "yes"
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 1
        preference:
          matchExpressions:
          - key: least-pref-node
            operator: In
            values:
            - "yes"
  containers:
  - name: with-node-affinity
    image: k8s.gcr.io/pause:2.0

```


The weight field in **"preferredDuringSchedulingIgnoredDuringExecution"** has the value in the range 1-100. At the time of Node sorting, the scheduler gives higher weight to nodes having the labels another-node-label-key=another-node-label-value. 