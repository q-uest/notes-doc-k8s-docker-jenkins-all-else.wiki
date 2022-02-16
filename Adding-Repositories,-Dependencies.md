**Adding Repositories:**

The official Helm charts repo:- 
https://bitnami.com/stacks/helm

* Add Repositories

```
helm repo add bitnami https://charts.bitnami.com/bitnami
```

*Download repository onto your machine:

```
helm pull bitnami/mariadb
```

* Download and Untar

```
helm pull bitnami/mariadb --untar
```

* Install Repo:

No need to download (by executing pull) to run the below command.

```
helm install my-release bitnami/mariadb
```


* Push Charts to a Registry

```
helm push [chart] [remote] [flags]
```


