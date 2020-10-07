```yaml
version: "2"

# Update dynamic IP address on Cloudflare
services:
  ddclient:
    container_name: ddclient
    image: linuxserver/ddclient
    restart: always
    dns:
      - 1.1.1.1
      - 1.0.0.1
    volumes:
      - ./ddclient.conf:/config/ddclient.conf:ro
    environment:
      - TZ=Europe/Zurich
```