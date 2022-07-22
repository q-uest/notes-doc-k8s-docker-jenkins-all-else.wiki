1)Make sure the private repository is connectable from "docker"

  ```
  docker login 10.182.0.16:8082  -u admin -p admin
  ```

2) If the above one is not working or connectable, check the the registry connect string is provided in the "insecure-registries" as below:
  
  "insecure-registries" : ["10.182.0.16:8082"] 

3) Did you make any changes to the above files, Restart the Docker service.
 
  ```
  systemctl restart docker
  ```

