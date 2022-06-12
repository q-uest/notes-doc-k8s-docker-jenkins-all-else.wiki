Argocd ok GKE (with LoadBalancer)

Error:

curl https://35.239.199.23:443
curl: (35) error:1408F10B:SSL routines:ssl3_get_record:wrong version number


https://deploy.seldon.io/en/v1.2/contents/getting-started/production-installation/gitops.html

Solution:


As a general choice, we recommend to handle SSL termination at the ingress / load balancer level. This simplifies the components setup within the cluster.

Following this approach, we will need to disable the SSL termination in ArgoCD. Otherwise, ArgoCD will expect to receive SSL traffic by default. To do this, we can ask ArgoCD to run in insecure mode by running the command below:

kubectl patch deploy argocd-server \
    -n argocd \
    -p '[{"op": "add", "path": "/spec/template/spec/containers/0/command/-", "value": "--insecure"}]' \
    --type json