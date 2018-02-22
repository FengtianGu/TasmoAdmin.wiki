# Running SonWEB in a Docker Container on Raspberry PI
You can either use rpi-sonweb-alpine or rpi-sonweb-ubuntu, which you prefer the most. The main difference is that rpi-sonweb-alpine (70MB extracted) is about 4 times smaller than rpi-sonweb-ubuntu (271MB extracted), which is recommended for running on a Raspberry.

## Requirements
* Docker is running on your Raspberry Pi.

## Running rpi-sonweb-alpine
It's highly recommended to use the volume option to persist/store your Sonweb config outside the container.

Syntax:
```
docker run -it -v <directory_host>:<directory_container> -p <host_port:container_port> -e APACHE_SERVER_NAME=<server_name> --name <container_name> raymondmm/rpi-sonweb
```

Example:
```
docker run -it -v /host/data:/data -p 80:80 -e APACHE_SERVER_NAME=mysonweb.mydomain --name sonweb raymondmm/rpi-sonweb-alpine
```

In the above example the url is http://<your_host_ip> which opens SonWEB.

Description:
```
docker run                  - run this container... and build locally if necessary first.
      -it                   - attach a terminal session so we can see what is going on.
      -v /host/data:/data   - /host/data is a host directory which is linked to the /data directory inside the container.
      -p 9999:80          - connect local port 9999 to the exposed internal port 80.
      -e APACHE_SERVER_NAME=mysonweb.mydomain - set apache server name to avoid warning at startup.
      --name sonweb         - give this container a friendly local name.
      raymondmm/rpi-sonweb-alpine  - the image to base it on
```

### Note
When SonWEB runs for the first time, always run SelfUpdate, even when there is no new version available. This is to update the latest version on GitHub and to store the current git sha to your MyConfig.php. 


Dockerhub: [rpi-sonweb-alpine on docker hub](https://hub.docker.com/r/raymondmm/rpi-sonweb-alpine/)

Github: [rpi-sonweb-alpine on git hub](https://github.com/RaymondMouthaan/rpi-sonweb-alpine)


***


## Running rpi-sonweb-ubuntu
It's highly recommended to use the volume option to persist/store your Sonweb config outside the container.

Syntax:
```
docker run -it -v <directory_host>:<directory_container> -p <host_port:container_port> --name <container_name> raymondmm/rpi-sonweb-ubuntu
```

Example:
```
docker run -it -v /host/data:/data -p 9999:9999 --name sonweb raymondmm/rpi-sonweb-ubuntu
```

In the above example the url is http://<your_host_ip>:9999 which opens SonWEB.

Description:
```
docker run                  - run this container... and build locally if necessary first.
      -it                   - attach a terminal session so we can see what is going on.
      -v /host/data:/data   - /host/data is a host directory which is linked to the /data directory inside the container.
      -p 9999:9999          - connect local port 9999 to the exposed internal port 9999.
      --name sonweb         - give this container a friendly local name.
      raymondmm/rpi-sonweb-ubuntu  - the image to base it on
```

### Note
When SonWEB runs for the first time, always run SelfUpdate, even when there is no new version available. This is to update the latest version on GitHub and to store the current git sha to your MyConfig.php. 

Dockerhub: [rpi-sonweb-ubuntu on docker hub](https://hub.docker.com/r/raymondmm/rpi-sonweb-ubuntu/)

Github: [rpi-sonweb-ubuntu on git hub](https://github.com/RaymondMouthaan/rpi-sonweb-ubuntu)