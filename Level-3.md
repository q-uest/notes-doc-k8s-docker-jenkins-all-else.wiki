**Runtime parameters:**

It would be difficult to set/change the required values to those keys defined in  "values.yaml" when we use Helm charts in CI/CD pipelines as the values.yaml needs to be edited. There comes the handy run time parameters. 

Example:


```
helm template test ./test-func/ --set image.repository="k8s/nginx"

```

======

**Dealing with Multiple Values files**

Scenario:

We've 3 environments such as Dev,QA & Prod, and each environment has unique settings. Each environments has 2 files - values.yaml & config.yaml to store those settings. The application settings are stored in config.yaml which is used to create a configmap object. Each environment has its own directory under the path - ~/config/ to store the "config.yaml".  For example, prod environment has its @ ~/config/prod/config.yaml.


 
**The contents of "~/config/prod/config.yaml":**

```
timeout: 2s
logs: /var/log/app.log
dbip: 34.12.133.64
activeconnections: 600
xms: 16G
xmx: 64G
```

**The contents of "values-prod.yaml":**

```
configfilename: application.proprties
env: prod
imagename: nginx

hpa:
  enabled: true
  max: 10
  min: 2
  utilization: 60
```
The configmap template looks like below:

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql-configmap
  labels:
    app: mysql
data:
  {{ .Values.configfilename }}: |
{{ $path := (printf "config/%v/config.yaml" .Values.env )}}
{{ .Files.Get $path | indent 4 }}
```

* Execute Helm for creating templates:

```
helm template test -f values-prod.yaml ./test 

```

The rendered configmap.yaml :

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql-configmap
  labels:
    app: mysql
data:
  application.properties: |
     timeout: 2s
     logs: /var/log/app.log
     dbip: 34.12.133.64
     activeconnections: 600
     xms: 16G
     xmx: 64G
```