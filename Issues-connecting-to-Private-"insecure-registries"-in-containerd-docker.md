Some of the errors/issues encountered for not having the proper setup for containerd/docker:

1) 

Failed to pull image "10.182.0.16:8082/appointme-admin-api:34": rpc error: code = Unknown desc = failed to pull and unpack image "10.182.0.16:8082/appointme-admin-api:34": failed to resolve reference "10.182.0.16:8082/appointme-admin-api:34": failed to do request: Head "https://10.182.0.16:8082/v2/appointme-admin-api/manifests/34": http: server gave HTTP response to HTTPS client


2) 


Failed to pull image "10.182.0.16:8082/appointme-admin-api:33": rpc error: code = Unknown desc = failed to pull and unpack image "10.182.0.16:8082/appointme-admin-api:33": failed to resolve reference "10.182.0.16:8082/appointme-admin-api:33": pulling from host 10.182.0.16:8082 failed with status code [manifests 33]: 401 Unauthorized


Check the below, if any of the above errors were received to fix them [IT DOES NOT HAVE TO BE EXECUTED ON ALL THE NODES OF A K8S CLUSTER; RUNNING THE STEP ON MASTER NODE WILL BE ENOUGH; THE SECRET OBJECT IN K8S WILL BE USED BY THE NODES WHICH TAKES CARE OF THE AUTHENTICATION PART OF IT ]:

1)Make sure the private repository is connectable from "docker"

  ```
  docker login 10.182.0.16:8082  -u admin -p admin
  ```

2) If the above one is not working or connectable, check the the registry connect string provided for "insecure-registries" as below in /etc/docker/daemon.json.
  
{  "insecure-registries" : ["10.182.0.16:8082"] }

3) Did you make any of the changes above, Restart the Docker service before retrying anything.
 
  ```
  systemctl restart docker
  ```


4) The below entries should be there in the "/etc/containerd/config.toml".

  ```
[plugins.cri.registry.mirrors]
  [plugins.cri.registry.mirrors."10.182.0.16:8082"]
    endpoint = ["http://10.182.0.16:8082"]
```

5) Restart the Containerd service., if you make any changes to the above config file.

6) Create kubernetes secret object & pass it on as "imagePullSecrets" in your deployment/pod manifest files.

   ```
   kubectl create secret generic regcred     --from-file=.dockerconfigjson=/root/.docker/config.json     --type=kubernetes.io/dockerconfigjson
   ```

