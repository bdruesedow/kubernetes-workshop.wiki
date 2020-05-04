## Deployment to Kubernetes with Helm (90 min):

a) First release:

1. Deploy the local docker registry:

    ```
    cd environment/registry
    docker-compose up -d
    curl localhost:5000/v2/_catalog
    ```

2. Build and Push the images into the local registry:

    ```
    cd greeting-service/
    ./gradlew bootJar
    docker build -t greeting-service:latest -f docker/dockerfile-app .

    cd helloworld-service/
    ./gradlew bootJar
    docker build -t helloworld-service:latest -f docker/dockerfile-app .

    docker tag greeting-service:latest localhost:5000/greeting-service:latest
    docker push localhost:5000/greeting-service:latest

    docker tag helloworld-service:latest localhost:5000/helloworld-service:latest
    docker push localhost:5000/helloworld-service:latest
    ```
    
    Alternative:
    
    ```
    cat ~/TOKEN.txt | docker login docker.pkg.github.com -u USERNAME --password-stdin

    docker pull docker.pkg.github.com/bdruesedow/kubernetes-workshop/greeting-service
    docker tag docker.pkg.github.com/bdruesedow/kubernetes-workshop/greeting-service localhost:5000/greeting-service:latest
    docker push localhost:5000/greeting-service:latest
    ```

3. Apply database secrets into cluster:

    ```
    cd helm/demo
    kubectl apply -f secrets.yaml
    ```

4. Edit your `values.yaml` and fill your registry ip for `greetingservice.image.repository` and `helloworld.image.repository`.

4. Release Helm Chart:

    ```
    helm install <release-name> <path-to-chart>
    ```
    
    For example:
    ```
    cd helm/demo
    helm install my-demo-release .
    ```

   Naming Conventions: https://helm.sh/docs/chart_best_practices/conventions/#chart-names  

5. Look into the cluster:

    Run `k9s`

    or use `kubectl` commands:

    ```
    kubectl get deployments
    kubectl get pods
    kubectl get services

    kubectl logs -f <pod>
    kubectl describe <ressource>
    ```

6. Expose greeting-service pod.

    ```
    kubectl port-forward <pod-name> <outer-port>:<inner-port>

    e.g. kubectl port-forward demo-greeting-service-554f587f4c-ztm2q 8080:8080
    ```
7. Test the application.



b) Update the release:

1. Create new templates directory under `templates/`
2. Create a deployment.yaml, and service.yaml for the helloworld-service.
3. Update `values.yaml` to work with your new templates.
4. Validate the helm chart with `helm lint`
5. Rollout a release (`helm upgrade <release-name> <path-to-chart>`)
6. Forward the ports of your services
7. Check the outputs of:
    * `localhost:<forwarded-port-of-greeting-service>/greeting?name=World`
    * `localhost:<forwarded-port-of-greeting-service>/getGreetings`
    * `localhost:<forwarded-port-of-helloworld-service>/hello`

