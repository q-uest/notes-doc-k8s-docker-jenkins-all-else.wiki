**Runtime parameters:**

It would be difficult to set/change the required values to those keys defined in  "values.yaml" when we use Helm charts in CI/CD pipelines as the values.yaml needs to be edited. There comes the handy run time parameters. 

Example:


```
helm template test ./test-func/ --set image.repository="k8s/nginx"

```

======

**Dealing with Multiple Values files**

Scenario:

We've 3 environments such as Dev,QA & Prod, and each environment has unique settings. Those settings are passed via configmap object, and are kept in a file named, "config.yaml". Each environment has its own directory under the path - ~/config/ and where the corresponding config.yaml is kept.  For example, prod environment has its @ ~/config/prod/config.yaml.

 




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
