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
We will begin by running the following command to Download, Configure, and Start the Docker Container to run PlexSSOv2:
```yaml
docker run -p 4200:4200/tcp \
--name plexsso \
-ti drkno/plexsso:latest \
--server 9ma2s71x24374b863a228hu4a0cb8551428c7eed \
--cookie-domain .example-domain.com
```
* **Replace `--server` with your own Plex Server Machine Identifier**.
> You can get the Machine Identifier for your Plex Server by navigating to one of these URLs:\
> http://plex-server:32400/ **OR** https://example-domain.com/?X-Plex-Token=aIWbR7ww2Z75WDWX523W - **machineIdentifier**="x"
* **Replace `--cookie-domain` with your domain (the above command will apply to all services running on *.example-domain.com)**.

### Docker Compose
In order to use the Docker Compose (**Recommended**) you have create a file named: `docker-compose.yaml`, you can create the file and edit the text with nano like this:
`nano docker-compose.yaml`
Add the following text to
```yaml
version: '3.4'
services:
    # other services here *
    # === Single sign on ===
    # List of Time Zones: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
    sso:
        container_name: plexsso
        image: drkno/plexsso:latest
        restart: unless-stopped
        environment:
            - TZ=America/New_York
        volumes:
            - /etc/localtime:/etc/localtime:ro
            - ./config/sso:/config
        command: -s 9ma2s71x24374b863a228hu4a0cb8551428c7eed -c .example-domain.com
        stop_grace_period: 120s
```
Close and save with **CTRL+X**, **Y**, **Enter**. \
Run the following: `sudo docker-compose up -d`
## Step 1
### Edit the Nginx Configuration File:
```bash
sudo nano /etc/nginx/nginx.conf
```

Add the following under `http {`:
```nginx
upstream sso_backend {
        server 172.21.0.2:4200;
}
```

## Step 2
Edit the Nginx Site Configuration:
```bash
nano /etc/nginx/sites-enabled/default
```
Add the following server block to your Nginx Configuration:
### Cloudflare Nginx Login Page Configuration
```nginx
server {
        server_name login.example-domain.com;

        client_max_body_size 0;

        location / {
                # IP Address of Docker Container [docker inspect plexsso]
                proxy_pass http://sso_backend;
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
                ssl_protocols TLSv1.2 TLSv1.3;
                ssl_prefer_server_ciphers on;
                ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256';

        # OCSP Stapling ---
        # fetch OCSP records from URL in ssl_certificate and cache them
        ssl_stapling on;
        ssl_stapling_verify on;

        #Use: openssl dhparam -out dhparam.pem 2048 - 4096 is better but for overhead reasons 2048 is enough for Plex.
        ssl_dhparam /etc/nginx/ssl/dhparam.pem;
        ssl_ecdh_curve auto;
}

server {
        server_name login.example-domain.com;
        listen 80;
        return 301 https://login.example-domain.com$request_uri;
}
```
Close and save with **CTRL+X**, **Y**, **Enter**.

## Step 3
Add **login.example-domain.com** to your Domain Provider DNS and point it to this machines external IP Address.
### Verify you can reach the address externally.
![PlexSSOv2 Login Screen](https://i.imgur.com/Y4H8n3l.png)

### Edit the Nginx Site Configuration:
```bash
sudo nano /etc/nginx/sites-enabled/default
```
Add the following under an existing `server {` block:
```nginx
location = /api/v2/sso {
    internal;

#    if ($remote_addr ~ ^10.254.253.) {
 #       return 200;
  #  }

    proxy_pass http://sso_backend;
    proxy_set_header Content-Length "";
    proxy_set_header X-PlexSSO-For $sso_service;
    proxy_set_header X-PlexSSO-Original-URI $request_uri;
    proxy_set_header X-Upstream-Host $host;
    proxy_set_header X-Upstream-Protocol $scheme;
#   include /config/nginx/common/proxy.conf;
}

error_page 401 = @error;
error_page 403 = @error;
location @error {
    expires off;
    #add_header Cache-Control "";
    #more_clear_headers 'Cache-Control';
    #more_clear_headers 'Expires';
    return 302 https://login.example-domain.com/$sso_service$request_uri;
}
```
Close and save with **CTRL+X**, **Y**, **Enter**.

Add the following to an existing `location / {` block:
```nginx
set $sso_service application; # Optional: Replace 'application' with sonarr/radarr
auth_request /api/v2/sso; # magic happens here
```

Example Sonarr Location Block:
```nginx
        location /sonarr {
        set $sso_service sonarr;
        auth_request /api/v2/sso; # magic happens here
        proxy_pass http://192.168.0.24:8989/sonarr;
        proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header    X-Forwarded-Host    $server_name;
            proxy_set_header    X-Forwarded-Proto   $scheme;
            proxy_set_header    X-Forwarded-Ssl     on;
            proxy_read_timeout      360s; # Timeout after # minutes
        }
```