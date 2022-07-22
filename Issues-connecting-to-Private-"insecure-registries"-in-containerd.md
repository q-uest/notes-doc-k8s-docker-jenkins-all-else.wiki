1)Make sure the private repository is connectable from "docker"

  ```
  docker login 10.182.0.16:8082  -u admin -p admin
  ```

2) If the above one is not working or connectable, check the the registry connect string is provided in the "insecure-registries" as below:
  
  "insecure-registries" : ["10.182.0.16:8082"] 

3) Did you make any changes to the above files, Restart the Docker service before retrying anything.
 
  ```
  systemctl restart docker
  ```


4) The below entries should be there in the "/etc/containerd/config.toml".

  ```
[plugins.cri.registry.mirrors]
  [plugins.cri.registry.mirrors."10.182.0.16:8082"]
    endpoint = ["http://10.182.0.16:8082"]
```

5) if you make any changes to the above config file, Restart the Containerd service.


6) Create kubernetes secret object 

   ```
   kubectl create secret generic regcred     --from-file=.dockerconfigjson=/root/.docker/config.json     --type=kubernetes.io/dockerconfigjson
   ```

