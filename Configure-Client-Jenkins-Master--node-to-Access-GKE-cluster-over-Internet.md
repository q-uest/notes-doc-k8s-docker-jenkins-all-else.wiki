
# Configure Jenkins master to get to access the GKE cluster (without "gcloud" installed on it) 


https://ahmet.im/blog/authenticating-to-gke-without-gcloud/


***

Invoke "Cloud Shell Terminal" and perform the below steps:


1) Create a ServiceAccount


```
gcloud iam service-accounts create gke-access --description="access gke" --display-name="gke-access"
```


2) Grant the required K8s role (here, we grnat "container.admin" role)

```
gcloud projects add-iam-policy-binding 586781687710     --member="serviceAccount:gke-access@nimble-album-352419.iam.gserviceaccount.com"     --role="roles/container.admin"
```

3) create a key file (private key to SA)

```
gcloud iam service-accounts keys create sa-private-key.json     --iam-account=gke-access@nimble-album-352419.iam.gserviceaccount.com
```

4) Create "kubeconfig.yaml" as below:



Replace the "CLUSTER NAME" & "ZONE NAME" with the values of the desired cluster.

```
GET_CMD="gcloud container clusters describe <CLUSTER NAME> --zone=<ZONE NAME>"

e.g:

GET_CMD="gcloud container clusters describe cost-optimized-cluster-1 --zone=us-central1-c"
```


```
cat > kubeconfig.yaml <<EOF
apiVersion: v1
kind: Config
current-context: my-cluster
contexts: [{name: my-cluster, context: {cluster: cluster-1, user: user-1}}]
users: [{name: user-1, user: {auth-provider: {name: gcp}}}]
clusters:
- name: cluster-1
  cluster:
    server: "https://$(eval "$GET_CMD --format='value(endpoint)'")"
    certificate-authority-data: "$(eval "$GET_CMD --format='value(masterAuth.clusterCaCertificate)'")"
EOF
```


This kubeconfig.yaml file does not contain secrets such as your credentials. It only points kubectl to your cluster. You can actually safely check store this file in your git repository.

Note that you can actually rotate both this master IP address and CA certificate by [triggering a manual rotation](https://cloud.google.com/kubernetes-engine/docs/how-to/credential-rotation). If you do that, you need to re-generate this file. (This is the only downside to this approach.)

Execute the below on Jenkins master or the client where you would need to access Jenkins:

5) Download kubeconfig.yaml & sa-private-key.json on to Jenkins Build server.


6) Set the below shell variables & start using the cluster.

```
export GOOGLE_APPLICATION_CREDENTIALS=service-account-key.json
export KUBECONFIG=kubeconfig.yaml
```
kubectl get nodes #← You are authenticated if this works!
