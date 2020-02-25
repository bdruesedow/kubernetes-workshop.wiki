## Troubleshooting:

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

## Docker Cleanup

* Remove unused containers: `docker container prune`
* Remove unused networks: `docker network prune`
* Remove unused images: `docker image prune`
