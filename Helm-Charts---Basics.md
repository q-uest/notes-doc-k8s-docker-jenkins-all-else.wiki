### Helm Charts

**The 3 important concepts of Helm:**

1. The **_chart_** is a bundle of information necessary to create an instance of a Kubernetes application.
1. The **_config_** contains configuration information that can be merged into a packaged chart to create a releasable object.
1. A **_release_** is a running instance of a chart, combined with a specific config.


*  Install Helm

```
   wget https://get.helm.sh/helm-v3.8.0-linux-amd64.tar.gz
   gunzip helm-v3.8.0-linux-amd64.tar.gz
   tar -xvf helm-v3.8.0-linux-amd64.tar
   sudo mv ./linux-amd64/helm /usr/local/bin/helm
```

====

* Create Helm Chart for the application:

**Command Syntax:**

``` 
helm create <Name> 

This command creates a chart directory along with the common files and directories used in a chart.

```

**Example:**

```
helm create nginx
```

**This generates templates in the current working directory under a directory name, "nginx"**

***

* Install/Rollout Release to K8s cluster:


``` 
helm install <RELEASE_NAME> <HELM-CHART-PATH>
helm install frstrel ./nginx
```

**This renders the values, generates manifest files (if none is there in the given path) and executes the same onto the cluster.**


* List the Helm Releases in the current Namespace(qa):

```
helm list
NAME    NAMESPACE       REVISION        UPDATED                                 STATUS          CHART           APP VERSION
frstrel qa              1               2022-02-12 22:17:08.2694875 +0530 IST   deployed        nginx-0.1.0     1.16.0

```

* List all helm releases in ALL the Namespaces:

```
 helm list -A
```

* Check the changes rolled-out on to the cluster

```
kubectl get all
NAME                                 READY   STATUS    RESTARTS   AGE
pod/frstrel-nginx-78d694b884-2cfbf   1/1     Running   0          85s

NAME                    TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
service/frstrel-nginx   ClusterIP   10.111.40.33   <none>        8080/TCP   85s

NAME                            READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/frstrel-nginx   1/1     1            1           85s

NAME                                       DESIRED   CURRENT   READY   AGE
replicaset.apps/frstrel-nginx-78d694b884   1         1         1       85s
```

**Note:**
The Release_Name & the chart name (given in Charts.yaml) are prefixed with the objects created by the Helm Chart.

***

**Example 2**

Passing the "image name" and the "tag name" which will over-ride what is provided in values.yaml. Here the release name is, "v1". The CHART & APP VERSION (getting to see in the output of the "helm list") are derived from the Chart.yaml.



```
helm install v1 --set image.repository=10.182.0.16:8082/appointme-admin-api --set image.tag=92-DEV ./appointme/
```


```
helm list
```

NAME    NAMESPACE       REVISION        UPDATED                                 STATUS          CHART           APP VERSION
v1      default         1               2022-07-26 19:28:59.375554975 +0000 UTC deployed        charname-0.1.0  1.16.0     


***

* Generating templates

```

Usage:  helm template [NAME] [CHART] [flags]

helm template <release_name> <helm-chart-path>

helm template newrel ./nginx

The objects will be named with the concatenation of the given (release) Name  and the Chart name specified in the "Chart.yaml" in the given path (.nginx above).

```

**This renders the templates **


***

* Rollback


**Example:**

```
helm install secondrel ./nginx

kubectl get all
NAME                                   READY   STATUS    RESTARTS   AGE
pod/dest-nginx                         1/1     Running   1          9h
pod/frstrel-nginx-78d694b884-2cfbf     1/1     Running   1          8h
pod/secondrel-nginx-5ffc7cddc8-nmvn4   1/1     Running   0          27s

NAME                      TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
service/frstrel-nginx     ClusterIP   10.111.40.33   <none>        8080/TCP   8h
service/secondrel-nginx   ClusterIP   10.96.0.164    <none>        8080/TCP   28s

NAME                              READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/frstrel-nginx     1/1     1            1           8h
deployment.apps/secondrel-nginx   1/1     1            1           28s

NAME                                         DESIRED   CURRENT   READY   AGE
replicaset.apps/frstrel-nginx-78d694b884     1         1         1       8h
replicaset.apps/secondrel-nginx-5ffc7cddc8   1         1         1       28s

```

There are currently 2 releases installed. 

**For this test, edit "values.yaml" in the chart directory to change the container's port# now from 8080 to 90**. 

**helm upgrade secondrel ./nginx**

```
kubectl get all
NAME                                   READY   STATUS    RESTARTS   AGE
pod/dest-nginx                         1/1     Running   1          9h
pod/frstrel-nginx-78d694b884-2cfbf     1/1     Running   1          8h
pod/secondrel-nginx-5ffc7cddc8-nmvn4   1/1     Running   0          9m11s

NAME                      TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
service/frstrel-nginx     ClusterIP   10.111.40.33   <none>        8080/TCP   8h
service/secondrel-nginx   ClusterIP   10.96.0.164    <none>        90/TCP     9m11s

NAME                              READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/frstrel-nginx     1/1     1            1           8h
deployment.apps/secondrel-nginx   1/1     1            1           9m11s

NAME                                         DESIRED   CURRENT   READY   AGE
replicaset.apps/frstrel-nginx-78d694b884     1         1         1       8h
replicaset.apps/secondrel-nginx-5ffc7cddc8   1         1  

```

This command rolls-back not only the deployments, but also the application level changes done (like changing the port#)

***

** Made another revision/change to the service's port, this time, changing the port# from 90 to 9090  in "values.yaml"**

```
helm list
NAME            NAMESPACE       REVISION        UPDATED                                 STATUS          CHART      APP VERSION
frstrel         qa              1               2022-02-12 22:17:08.2694875 +0530 IST   deployed        nginx-0.1.01.16.0
secondrel       qa              3               2022-02-13 07:14:34.0461201 +0530 IST   deployed        nginx-0.2.01.17.1
```


**Rollback to the first Revision**

```
helm rollback <RELEASE_NAME> <REVISION#>

helm rollback secondrel 1

```

**Check the helm list**

```
helm list

NAME            NAMESPACE       REVISION        UPDATED                                 STATUS          CHART      APP VERSION
frstrel         qa              1               2022-02-12 22:17:08.2694875 +0530 IST   deployed        nginx-0.1.01.16.0
secondrel       qa              4               2022-02-13 07:18:01.5227246 +0530 IST   deployed        nginx-0.2.01.17.0

```


**Check to see whether the service port# is changed to how it was with revision#1, when it was rolled out:**

```
kubectl get svc
NAME              TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
frstrel-nginx     ClusterIP   10.111.40.33   <none>        8080/TCP   9h
secondrel-nginx   ClusterIP   10.96.0.164    <none>        8080/TCP   17m
```

* Checking revision history or the current status of a particular Release

```
helm history secondrel
REVISION        UPDATED                         STATUS          CHART           APP VERSION     DESCRIPTION
1               Sun Feb 13 07:00:28 2022        superseded      nginx-0.2.0     1.17.0          Install complete
2               Sun Feb 13 07:04:12 2022        superseded      nginx-0.2.0     1.17.0          Upgrade complete
3               Sun Feb 13 07:14:34 2022        superseded      nginx-0.2.0     1.17.1          Upgrade complete
4               Sun Feb 13 07:18:01 2022        deployed        nginx-0.2.0     1.17.0          Rollback to 1
```

***

* Uninstall/Delete Releases



```
 helm uninstall/del <RELEASE_NAME>:
    It removes all of the resources associated with the last release of the chart as well as the release history, freeing it up for future use.

 helm del frstrel
```

***

* Command to Upgrade a Release, only if it is there already, else Install it:

helm upgrade --install firsthelm ./nginx

This command is very helpful to use from your ci/cd pipelines....

***


* Add Jenkins to Helm Charts Repo:

```
  helm repo add jenkinsci https://charts.jenkins.io
  helm repo list
  helm repo update
```


* Get the Chart Name by Searching the Repo for Jenkins which only could be used to pass on to the pull command  to Download scripts:

```
  helm search repo jenkinsci  
  helm pull jenkinsci/jenkins
```
