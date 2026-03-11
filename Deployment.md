# Overview

The application is designed to be deployed in a Docker container. 

# Docker Compose

Docker Compose examples are provided in the project. Here is a simple example. You will want to have volume to maintain your
appsettings file mounted to /app/appsettings. That is where you will deploy your appsettings.user.json file. See Configuration for details on the composition of the settings file.

```yaml
services:
  flex-radio-services:
    image: ghcr.io/jeffu231/flexradioservices:latest
    container_name: flex-radio-api
    restart: unless-stopped
    ports:
      - "4991-4992:4991-4992/udp" # Ports for radio communication
      - "6005-6020:6005-6020/tcp" # Range of CAT ports defined in appsettings
      - 8080:8080   # map API to port 8080
    volumes:
      - flex-radio-api-settings:/app/appsettings

volumes:
  flex-radio-api-settings:
    external: true

```

If you happen to use Traefik as a front end proxy, this example will get you started.

```yaml
services:
  flex-radio-services:
    image: ghcr.io/jeffu231/flexradioservices:latest
    container_name: flex-radio-api
    restart: unless-stopped
    ports:
      - "4991-4992:4991-4992/udp" # Ports for radio communication
      - "6005-6020:6005-6020/tcp" # Range of CAT ports defined in appsettings
    networks:
      - traefik-net
    volumes:
      - flex-radio-api-settings:/app/appsettings
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.flex-radio-services-api.rule=Host(`$HOSTNAME`) && (PathPrefix(`/api/frs/`))"
      - "traefik.http.services.flex-radio-services-api.loadbalancer.server.port=8080"

networks:
  traefik-net:
    external: true

volumes:
  flex-radio-api-settings:
    external: true
```