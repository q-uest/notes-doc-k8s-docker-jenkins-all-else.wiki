### Helm Charts

* Create a Helm Chart:

``` 
helm create nginx
```

**This generates templates in the current working directory under a directory name, "nginx"**


```
 helm install first_rel ./nginx
```

* Create a Release/Rollout changes to K8s cluster:


``` 
helm install <RELEASE_NAME> <HELM-CHART-PATH>
helm install frstrel ./nginx```

# This renders the values, generates manifest files and execute it.


* List the Release details of Helm

```
helm list
NAME    NAMESPACE       REVISION        UPDATED                                 STATUS          CHART           APP VERSION
frstrel qa              1               2022-02-12 22:17:08.2694875 +0530 IST   deployed        nginx-0.1.0     1.16.0

```


*Check the changes rolleout on the cluster

```kubectl get all
NAME                                 READY   STATUS    RESTARTS   AGE
pod/dest-nginx                       1/1     Running   0          57m
pod/frstrel-nginx-78d694b884-2cfbf   1/1     Running   0          85s

NAME                    TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
service/frstrel-nginx   ClusterIP   10.111.40.33   <none>        8080/TCP   85s

NAME                            READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/frstrel-nginx   1/1     1            1           85s

NAME                                       DESIRED   CURRENT   READY   AGE
replicaset.apps/frstrel-nginx-78d694b884   1         1         1       85s
```

* Generating templates

helm template <release_name> <helm-chart-path>

helm template newrel ./nginx


# This renders the templates & shows them















