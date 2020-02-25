## Deployment with Compose (20 min):

* Run deployment with docker compose:

```
cd compose
docker-compose up -d
```

* Test application:

```
curl localhost:8080/greeting?name=World
curl localhost:8080/getGreetings
```

* Stop container:

```
docker-compose down
```
