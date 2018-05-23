Welcome to the sonweb-docker wiki!
======================================
A Docker image for SonWeb. [SonWEB](https://github.com/reloxx13/SonWEB) is a administrative Website for Devices flashed with [Sonoff-Tasmota](https://github.com/arendst/Sonoff-Tasmota).

This image is based on Alpine with Apache2 and PHP7 installed.

## Supported Architectures
* arm    (i.e. Raspberry PI3)
* amd64  (i.e. Synology DSM)

_note:_ docker will detect which architecture you have and downloads the correct image for it.

## Running sonweb
It's highly recommended to use the volume option to persist/store your Sonweb config outside the container.

Syntax:
```
docker run -it -v <directory_host>:<directory_container> -p <host_port:container_port> -e APACHE_SERVER_NAME=<server_name> --name <container_name> raymondmm/sonweb
```

Example:
```
docker run -it -v /host/data:/data -p 80:80 -e APACHE_SERVER_NAME=mysonweb.mydomain --name sonweb raymondmm/sonweb
```

In the above example the url is http://<your_host_ip> which opens SonWEB.

Description:
```
docker run                  - run this container... and build locally if necessary first.
      -it                   - attach a terminal session so we can see what is going on.
      -v /host/data:/data   - /host/data is a host directory which is linked to the /data directory inside the container.
      -p 9999:80            - connect local port 9999 to the exposed internal port 80.
      -e APACHE_SERVER_NAME=mysonweb.mydomain - set apache server name to avoid warning at startup.
      --name sonweb         - give this container a friendly local name.
      raymondmm/sonweb      - the image to base it on
```

### Note

When SonWEB runs for the first time, always run SelfUpdate, even when there is no new version available. This is to update the latest version on GitHub and to store the current git sha to your MyConfig.php.

## Install SonWEB on a Synology NAS running Docker

* Login to DSM
* Go To Docker -> Image
* Click Add -> Add from Url
* Copy / Paste this url : **https://hub.docker.com/r/raymondmm/sonweb/**
* Leave all other fields blank
* Click Add
* Choose Tag: latest and Click Select

Dockerhub: [sonweb on docker hub](https://hub.docker.com/r/raymondmm/sonweb/)
