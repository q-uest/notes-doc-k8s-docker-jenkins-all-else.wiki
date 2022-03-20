++docker++start a container as root user++change default user of an image++run container as a non-default user++


specify the user to be connected as, "--user" option as below with the "docker exec" command:

```
docker run --name postgresql -d -e POSTGRESQL_USERNAME=my_user -e POSTGRESQL_PASSWORD=password123 -e POSTGRESQL_DATABASE=my_database bitnami/postgresql:11.7.0-debian-10-r26

docker exec --user 0 -it postgresql  /bin/bash
```


The above one starts the container as "root" user, instead of the default user, "postgres".

======