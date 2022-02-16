**Runtime parameters:**

It would be difficult to set/change the required values to those keys defined in  "values.yaml" when we use Helm charts in CI/CD pipelines as the values.yaml needs to be edited. There comes the handy run time parameters. 

Example:


```
helm template test ./test-func/ --set image.repository="k8s/nginx"

```

======

