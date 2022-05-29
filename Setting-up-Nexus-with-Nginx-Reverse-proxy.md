++Nexus with Nginx Reverse proxy++setting up nexus with Nginx Reverse proxy++Use Docker with Reverses proxy++Nexus & Docker with Nginx proxy++

A must Read document:

https://medium.com/@bjammal/install-nexus-repository-manager-behind-nginx-reverse-proxy-using-docker-18f745f207ee


* Create Self-signed certificate.


* Once you have the certificate and private key, you can create an NGINX configuration file to terminate the SSL session and forward traffic in plain HTTP to Nexus. 

```

root@nginx-revproxy2:/etc/nginx/sites-enabled# cat nexus

server {
            listen 443 ssl;
            listen [::]:443 ssl;

            include snippets/self-signed.conf;
            include snippets/ssl-params.conf;
            server_name  nginx-revprxy-4-nexus.com;
            access_log /var/log/nginx/nexus.access.log;
            error_log /var/log/nginx/nexus.error.log;

            location / {
              proxy_pass http://10.128.0.18:8081;
              proxy_set_header Host $host;
              proxy_set_header X-Real-IP $remote_addr;
              proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
              proxy_buffering    off;
              proxy_request_buffering off;
              keepalive_timeout  5 5;
              tcp_nodelay        on;
              proxy_connect_timeout 90;
              proxy_send_timeout 120;
              proxy_read_timeout 300;
              client_max_body_size 10m;
              }

             location /v2/ {
                 proxy_set_header Host $host;
                 proxy_set_header X-Real-IP $remote_addr;
                 proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                 proxy_set_header X-Forwarded-Proto "https";
                proxy_pass http://10.128.0.18:8082;
                          }
              }

             server {
                listen 80;
                listen [::]:80;

                server_name 35.202.196.238;
                return 302 https://$server_name$request_uri;
                }

```

There are 2 server blocks in the above.

In this configuration, the first server block makes NGINX listen to HTTP requests on port 80 and redirects it to HTTPs. The second server block declares a server on port 443 to listen to HTTPs traffic, it points to the certificate and key that the TLS endpoint must use, and it configures two URL locations:

The root ‘/’ corresponds to the Nexus3 UI which listens on TCP port 8081.

The ‘/v2/’ corresponds to the docker registry path and forwards traffic that comes from the docker command line client (docker login, pull or push) to the registry on port 8082. 

Note that 10.128.0.18 is the [private] IP address of the  Nexus host.



* Access the Nexus Web User Interface

To access the web page of Nexus you can now open your browser and enter one of the following URLs:

HTTP: [http://35.202.196.238] (replace with your IP address or DNS name) this will redirect you to [https://35.202.196.238] per the NGINX configuration done above.

HTTPs: [https://35.202.196.238]


* Configure the Docker Client Daemon to Trust the Certificate

Because we have configured HTTPs and we used a self-signed certificate, the docker client will not trust the certificate if we don’t configure it to do so.

For the docker engine to trust the self-signed certificate we used for NGINX, we must place a copy of this certificate in a special directory on the client host. On the Docker clients (including all Kubernetes hosts), create a directory by the IP address of the Reveres proxy under  /etc/docker/certs.d/ and copy the .crt (of the application, no certificate Authority file is required to be copied over) file generated earlier on the reverse proxy host.

This is how Docker client looks on Jenkins host (@/etc/docker/certs.d/35.202.196.238) with the certificates:

```
root@jenkins:/etc/docker/certs.d/35.202.196.238# ls -ltr
total 4
-rwxr-xr-x 1 root root 1712 May 29 16:55 app.crt
```

The same needs to be done on all the Docker/Kubernetes hosts.



* Logging into Docker:

Provide the IP address of the Nginx host.

 ```
docker login -u admin -p password 35.202.196.238
```

**The command adds /v2/ to the IP address automatically above and uses 8082 port as configured in Nginx.**

Try the below to see whether it works

```
docker pull 35.202.196.238/appointme-admin-api:129
```

**Here, the IP address of the reverse proxy prefixed with the image works like an alias (with https) in order to get to the Nexus host (the nginx has been configured to redirect to it).**

