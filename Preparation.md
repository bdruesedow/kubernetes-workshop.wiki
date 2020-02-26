### Install Docker:

[How to install Docker on Windows](https://www.docker.com/products/docker-desktop)

When you have problems installing Docker, take a look into the [troubleshooting](https://github.com/bdruesedow/kubernetes-workshop/wiki/Troubleshooting).

### Install local Kubernetes Cluster

**Option 1 (recommended):** with Docker-for-Windows

![Kubernetes Setup](https://raw.githubusercontent.com/bdruesedow/kubernetes-workshop/master/lecture/images/kubernetes.PNG)

**Option 2:** use Minikube: [How to install minikube](https://kubernetes.io/docs/tasks/tools/install-minikube/)

### Ressource settings:

![Docker Settings Advanced](https://raw.githubusercontent.com/bdruesedow/kubernetes-workshop/master/lecture/images/ressources.PNG)

![Docker Settings Shared Drives](https://raw.githubusercontent.com/bdruesedow/kubernetes-workshop/master/lecture/images/drives.PNG)

![Docker Settings Daemon](https://raw.githubusercontent.com/bdruesedow/kubernetes-workshop/master/lecture/images/daemon.PNG)

Since there was an update for Docker Desktop, the location of some settings may differ from these pictures.

(Docker Daemon Settings for example can now be found at "Docker Engine")

Docker Daemon Settings can also be found in `.docker/daemon.json`

When asked, grant access to your filesystem:

![Docker grant Access](https://raw.githubusercontent.com/bdruesedow/kubernetes-workshop/master/lecture/images/access.PNG)


### Install `kubectl`: [How to install kubectl on Windows](https://kubernetes.io/de/docs/tasks/tools/install-kubectl/#installation-auf-windows-mit-chocolatey-oder-scoop)

### Install Kubernetes Helm: [How to Setup Kubernetes Helm](https://helm.sh/docs/intro/install/)

### Optional: K9s (Command Line Tool providing a cluster overview): [k9s GitHub](https://github.com/derailed/k9s)