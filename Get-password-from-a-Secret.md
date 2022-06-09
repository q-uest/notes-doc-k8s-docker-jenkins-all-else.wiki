```
kubectl get secret argocd-initial-admin-secret -n argocd -o yaml
```

The output of the command will be as below:

```
apiVersion: v1
data:
  password: MjkzanQwNmxoakFHemh6Sg==
kind: Secret
metadata:
  creationTimestamp: "2022-06-09T15:24:34Z"
  name: argocd-initial-admin-secret
  namespace: argocd
  resourceVersion: "1300"
  uid: 5b176db7-408b-4cab-a463-caa05c07c102
type: Opaque

```


Decrypt the password:

```
echo MjkzanQwNmxoakFHemh6Sg== |base64 -d
```