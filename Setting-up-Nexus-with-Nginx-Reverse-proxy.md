++Nexus with Nginx Reverse proxy++setting up nexus with Nginx Reverse proxy++Use Docker with Reverses proxy++Nexus & Docker with Nginx proxy++

A must Read document:

https://medium.com/@bjammal/install-nexus-repository-manager-behind-nginx-reverse-proxy-using-docker-18f745f207ee


* Create Self-signed certificate.


* Once you have the certificate and private key, you can create an NGINX configuration file to terminate the SSL session and forward traffic in plain HTTP to Nexus. 

'''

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

'''
