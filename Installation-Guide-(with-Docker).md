# Introduction
The following example(s) will be using Ubuntu 18.04 to deploy PlexSSOv2 giving you the ability to add Single Sign-On Authentication to your applications.

# Prerequisites
Install the following applications before proceeding with this guide:
* Nginx: `sudo apt install nginx`
> Guide: [How to Install Nginx](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04-quickstart)
* Docker: `sudo snap install docker` 
> Guide: [How to Install Docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04)
* Nano: `sudo apt install nano`
> Guide: [The Begineer's Guide to Nano](https://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/)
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
```nginx
server {
        server_name login.example.com;

        client_max_body_size 0;

        location / {
                proxy_pass http://127.0.0.1:4200;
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
        include /config/nginx/ssl.conf;
}

server {
        server_name login.example.com;
        listen 80;
        return 301 https://login.example.com$request_uri;
}
```