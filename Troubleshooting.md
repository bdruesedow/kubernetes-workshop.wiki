## Troubleshooting:

### Docker Installation:

If Docker Desktop needs a newer version of Windows, update Windows or try old Docker Desktop versions [here](https://docs.docker.com/docker-for-windows/release-notes/).

Docker Desktop needs Windows 10 Pro or Enterprise with Hyper-V enabled. ([Hyper-V enable](https://docs.microsoft.com/de-de/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v#enable-the-hyper-v-role-through-settings))

### Registry:

![Jenkins Credentials](https://raw.githubusercontent.com/bdruesedow/kubernetes-workshop/master/lecture/images/registry_error.PNG)

Docker daemon has no permission to pull from an insecure registry, that is not configured in `daemon.json`. To fix this, add the registry as insecure regsitry.

With docker desktop:

![Docker Settings Daemon](https://raw.githubusercontent.com/bdruesedow/kubernetes-workshop/master/lecture/images/daemon.PNG)

or directly the `daemon.json` file:

```               
{                                           
 "registry-mirrors": [],                   
 "insecure-registries": ["<your-ip>:5000"],
 "debug": true,                            
 "experimental": false                     
}                                           
```

### Kubectl can't pull image from local image registry

In your values.yaml file, try to use `pullPolicy: Never`

### Kubernetes/Docker keeps crashing when releasing a helm chart:

Probably the cluster does not have enough resources available.
You can try to increase resources in the Docker Settings.

![Docker Resource Settings](https://raw.githubusercontent.com/bdruesedow/kubernetes-workshop/master/lecture/images/ressources.PNG)


### Docker Cleanup:

* Remove unused containers: `docker container prune`
* Remove unused networks: `docker network prune`
* Remove unused images: `docker image prune`
