++docker++start a container as root user++change default user of an image++run container as a non-default user++


specify the user to be starting the container as using, "--user" option as below:

```
docker run --name postgresql -d -e POSTGRESQL_USERNAME=my_user -e POSTGRESQL_PASSWORD=password123 -e POSTGRESQL_DATABASE=my_database --user 0 bitnami/postgresql:11.7.0-debian-10-r26
```


The above one starts the container as "root" user, instead of the default user, "postgres".

======