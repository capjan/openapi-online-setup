# openapi-online-setup

Run the OpenAPI Generator service locally with Docker Compose.

```sh
docker compose up -d
docker compose logs -f openapi
```

Once the service is ready, stop following the logs with Ctrl+C. The local endpoint is `http://127.0.0.1:8070` (container port 8080). Run `docker compose down` to stop the service.
