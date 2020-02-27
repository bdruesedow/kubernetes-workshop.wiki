## Deployment with Compose (20 min):

1. Run deployment with docker compose:

```
cd compose
docker-compose up -d
```

2. Test the application:

```
curl localhost:8080/greeting?name=World
curl localhost:8080/getGreetings
```

3. Stop the container:

```
docker-compose down
```

4. Edit `docker-compose.yaml` to deploy the helloworld-service.
