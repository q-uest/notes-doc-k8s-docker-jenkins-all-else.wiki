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

HTTP: [http://35.202.196.238] (replace with your IP address or DNS name) this will redirect you to [https://35.202.196.238] per NGINX configuration.

HTTPs: [https://35.202.196.238]