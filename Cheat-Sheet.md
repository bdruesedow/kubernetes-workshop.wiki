# Docker

`docker ps` - shows all running container

`docker images` - shows all docker images

`docker network ls` - shows all docker networks

`docker network create <network-name>` - create network for docker containers

`docker build -t <image-tag>:<version> -f <path-to-file> <path-to-working-folder>` - builds a docker image

`docker run --name <name> --net <network-name> -d -p <outter-port>:<inner-port> <image-tag>:<version>` - runs a container


`docker ps` - shows all containers

`docker logs -f <container>` - shows logs from container

`docker inspect <resource>` - show information about docker resource

`docker stop <container>` - stops the container

`docker start <container>` - starts the container with all previous configuration

`docker rm <container>` - removes container completely

`docker rmi <imagename>` - removes image

# Kubernetes

`kubectl get <resource>` - show specified K8s resource (pods, service, deployment, secrets...)

`kubectl describe <resource>` - show configuration and information of k8s resource

`kubectl logs -f <pod>` - show logs from pod

`kubectl apply -f <yaml-file>` - apply a k8s configuration (create a k8s resource)

`kubectl port-forward <pod> <outer-port>:<inner-port>` - expose port to host

`kubectl scale --replicas=3 pod`

# Helm 

`helm create <chart-name>` - create a new helm chart

`helm lint`- check chart syntax

`helm install <release-name> <path-to-chart>`- install a helm release

`helm upgrade -i <release-name> <path-to-chart>` - update/install a helm release

`helm list` - show all releases

`helm delete <release-name>` - delete the helm release
