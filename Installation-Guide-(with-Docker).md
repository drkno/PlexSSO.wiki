# Introduction
The following example(s) will be using Ubuntu 18.04 to deploy PlexSSOv2 giving you the ability to add Single Sign-On Authentication to your applications.

# Prerequisites
Install the following applications before proceeding with this guide:
* Nginx: `sudo apt install nginx`
> Guide: [How to Install Nginx - Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04-quickstart)
* Docker: `sudo snap install docker` 
> Guide: [How to Install Docker - Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04)

# Getting Started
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