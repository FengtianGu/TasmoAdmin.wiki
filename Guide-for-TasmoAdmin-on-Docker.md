A Docker image for TasmoAdmin. [TasmoAdmin](https://github.com/reloxx13/TasmoAdmin) is an administrative Website for Devices flashed with [Sonoff-Tasmota](https://github.com/arendst/Sonoff-Tasmota).

This image is based on Linux Alpine with Nginx and PHP7 installed.

## Supported Architectures
* arm32v6    (i.e. Raspberry PI 1, 2, 3 and Zero)
* amd64  (i.e. Synology DSM)

_note:_ docker will detect which architecture you have and downloads the correct image for it.

## Running TasmoAdmin
It's highly recommended to use the volume option to persist/store your TasmoAdmin config outside the container.

Syntax:
```
docker run -it -v <directory_host>:<directory_container> -p <host_port>:<container_port> --name <container_name> raymondmm/tasmoadmin
```

Example:
```
docker run -it -v /host/data:/data -p 80:80 --name tasmoadmin raymondmm/tasmoadmin
```

In the above example the url is http://<your_host_ip> which opens TasmoAdmin.

Example with autostart and automatically restart 
```
sudo docker run -d --restart unless-stopped -v /home/hass/.homeassistant/docker:/data -p 8124:80 --name tasmoadmin raymondmm/tasmoadmin
```
Above example starts the docker image on port 8124.The path has to be adapted to your installation

Description:
```
docker run                  - run this container... and build locally if necessary first.
      -it                   - attach a terminal session so we can see what is going on.
      -v /host/data:/data   - /host/data is a host directory which is linked to the /data directory inside the container.
      -p 9999:80            - connect local port 9999 to the exposed internal port 80.
      --name tasmoadmin     - give this container a friendly local name.
      raymondmm/tasmoadmin  - the image to base it on
```

## Install TasmoAdmin on a Synology NAS running Docker

* Login to DSM
* Go To Docker -> Image
* Click Add -> Add from Url
* Copy / Paste this url : **https://hub.docker.com/r/raymondmm/tasmoadmin/**
* Leave all other fields blank
* Click Add
* Choose Tag: latest and Click Select

Dockerhub: [TasmoAdmin on docker hub](https://hub.docker.com/r/raymondmm/tasmoadmin/)
