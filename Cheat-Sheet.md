# Docker


`docker ps` - shows all running container

`docker images` - shows all docker images

`docker network ls` - shows all docker networks

`docker build -t <image-tag>:<version> -f <path-to-file> <path-to-working-folder>` - builds a docker image

`docker run --name <name> --net <network-name> -d -p <outter-port>:<inner-port> <image-tag>:<version>` - runs a container


`docker ps` - shows all containers

`docker logs -f <container>` - shows logs from container

`docker stop <container>` - stops the container

`docker start <container>` - starts the container with all previous configuration

`docker rm <container>` - removes container completely

`docker rmi <imagename>` - removes image
