* Can you restart a failed POD in kubernetes?

Can not be done directly. 

Delete and recreate if yaml file is available.

if the pod is not created as a result of a ReplicaSet or a Deployment object and the pod's spec is not available, use the below method:

* Extract the spec (yaml) & use replace command to recreate it as below:

```
 kubectl get pod/sonarqube-ui-test -o yaml| kubectl replace --force -f -
```


