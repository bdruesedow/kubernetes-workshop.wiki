## Deployment with Docker (45 min)

a) greeting-service:

1. Build greeting-service with gradlew

```
./gradlew.bat bootJar
```

2. Build Dockerimage for greeting-service

    ```
    docker build -t <service-name>:<tag> -f <path-to-dockerfile> <path-to-folder>
    ```
For example:
    ```
    docker build -t greeting-service:latest -f docker/dockerfile-app .
    ```

3. Create Docker network to ensure communication between the services:

    ```
    docker network create <network-name>
    docker network ls
    ```

4. Deploy MySQL database:

    ```
    docker run --name mysqldb --net <network-name> -e MYSQL_ROOT_PASSWORD=s1ch3r -d mysql:5.7.14
    ```

5. Deploy greeting-service:

    ```
    docker run --name greeting-service --net <network-name> -d -p 8080:8080 greeting-service:latest
    docker logs -f greeting-service
    ```

6. Test the services:

    ```
    curl localhost:8080/greeting?name=World
    curl localhost:8080/getGreetings
    ```

b) helloworld-service

1. Build helloworld-service with gradlew

2. Create a Dockerfile for helloworld-service and build docker image.

3. Deploy the container:

    ```
    docker run --name helloworld-service --net <network-name> -d -p 8081:8080 helloworld-service:latest
    docker logs -f helloworld-service
    ```

4. Test the service:

    ```
    curl localhost:8081/hello
    ```

c) Stop and delete containers:

```
docker stop greeting-service mysqldb
docker rm greeting-service mysqldb
```
