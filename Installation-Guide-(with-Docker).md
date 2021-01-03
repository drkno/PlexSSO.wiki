# Introduction
The following example(s) will be using Ubuntu 18.04 to deploy PlexSSOv2 giving you the ability to add Single Sign-On Authentication to your applications.

# Prerequisites
Install the following applications before proceeding with this guide:
* Nginx: `sudo apt install nginx`
> Guide: [How to Install Nginx](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04-quickstart)
* Docker: `sudo snap install docker` 
> Guide: [How to Install Docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04)
* Nano: `sudo apt install nano`
> Guide: [The Beginner's Guide to Nano](https://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/)
# Getting Started
## Step 1
We will begin by running the following command to Download, Configure, and Start the Docker Container to run PlexSSOv2:
```bash
docker run -p 4200:4200/tcp \
--name plexsso \
-ti drkno/plexsso:latest \
--server 9ma2s71x24374b863a228hu4a0cb8551428c7eed \
--cookie-domain .plex-domain.com
```
* **Replace `--server` with your own Plex Server Machine Identifier**.
> You can get the Machine Identifier for your Plex Server by navigating to one of these URLs:\
> http://plex-server:32400/ **OR** https://plex-domain.com/?X-Plex-Token=aIWbR7ww2Z75WDWX523W - **machineIdentifier**="x"
* **Replace `--cookie-domain` with your domain (the above command will apply to all services running on *.plex-domain.com)**.

## Step 2
We will be editing the Nginx Configuration with nano:
```bash
nano /etc/nginx/sites-enabled/default
```
Add the following server block to your Nginx Configuration:
### Cloudflare Nginx Configuration
```nginx
server {
        server_name login.plex-domain.com;

        client_max_body_size 0;

        location / {
                # IP Address of Docker Container [docker inspect plexsso]
                proxy_pass http://172.17.0.2:4200;
                proxy_http_version 1.1;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header Host $host;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
                proxy_set_header X-Upstream-Host $host;
                proxy_set_header X-Upstream-Protocol $scheme;
                proxy_redirect off;
                proxy_buffering off;
        }

        listen 443 ssl http2;
        listen [::]:443 ssl http2;
        # Use Cloudflare Certificate
        ssl_certificate /etc/nginx/ssl/cloudflare-origin-cert.pem;
        ssl_certificate_key /etc/nginx/ssl/cloudflare-origin-key.key;
        # verify chain of trust of OCSP response using Root CA and Intermediate certs
        ssl_trusted_certificate /etc/nginx/ssl/cloudflare_origin_rsa.pem;
        ssl_client_certificate /etc/nginx/ssl/origin-pull-ca.pem;
                ssl_verify_client on;
                ssl_prefer_server_ciphers on;
                ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:ECDHE-RSA-DES-CBC3-SHA:ECDHE-ECDSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:AES:CAMELLIA:DES-CBC3-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK:!aECDH:!EDH-DSS-DES-CBC3-SHA:!EDH-RSA-DES-CBC3-SHA:!KRB5-DES-CBC3-SHA';
				ssl_protocols TLSv1.2 TLSv1.3;

        # OCSP Stapling ---
        # fetch OCSP records from URL in ssl_certificate and cache them
        ssl_stapling on;
        ssl_stapling_verify on;

        #Use: openssl dhparam -out dhparam.pem 2048 - 4096 is better but for overhead reasons 2048 is enough for Plex.
        ssl_dhparam /etc/nginx/ssl/dhparam.pem;
        ssl_ecdh_curve auto;
}

server {
        server_name login.plex-domain.com;
        listen 80;
        return 301 https://login.plex-domain.com$request_uri;
}
```
## Step 3
Add **login.plex-domain.com** to your Domain Provider DNS and point it to this machines external IP Address.