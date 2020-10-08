```yaml
version: "2"

# Manage docker containers
services:
  portainer:
    container_name: portainer
    image: portainer/portainer-ce:alpine
    restart: always
    networks:
      - traefik_proxy
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data/:/data/
    labels:
      - traefik.enable=true

      - traefik.http.services.portainer.loadbalancer.server.port=9000

      - traefik.http.routers.portainer0.entrypoints=http
      - traefik.http.routers.portainer0.rule=Host(`${PORTAINER_URL}`)
      - traefik.http.routers.portainer0.middlewares=to_https

      - traefik.http.routers.portainer.entrypoints=https
      - traefik.http.routers.portainer.rule=Host(`${PORTAINER_URL}`)
      - traefik.http.routers.portainer.tls=true
      - traefik.http.routers.portainer.tls.certresolver=le

networks:
  traefik_proxy:
    external: true
```
```ini
PORTAINER_URL=
```