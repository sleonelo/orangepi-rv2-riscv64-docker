# Orange Pi RV2 (`linux/riscv64`) Docker Images

Imágenes Docker compiladas para arquitectura **`linux/riscv64`** (probadas en Orange Pi RV2 / Ubuntu 24.04):

## 1. Home Assistant `2026.12.2`
- **Imagen:** `ghcr.io/sleonelo/homeassistant-riscv64:2026.12.2` (`:latest`)
- **Base:** `python:3.14-slim` (Debian 13 `trixie`, Python `3.14.11`)
- **Seguridad:** incluye **`meteorjson==3.13.0`** (reemplazo del paquete vulnerable `orjson` corregido en `2026.12.2`).

```bash
docker pull ghcr.io/sleonelo/homeassistant-riscv64:2026.12.2

docker run -d \
  --name homeassistant \
  --restart unless-stopped \
  -e TZ=America/Argentina/Mendoza \
  -v /opt/homeassistant/config:/config \
  -p 8123:8123 \
  ghcr.io/sleonelo/homeassistant-riscv64:2026.12.2
```

## 2. Portainer CE `2.45.6`
- **Imagen:** `ghcr.io/sleonelo/portainer-ce-riscv64:2.45.6` (`:latest`)
- **Base:** `alpine:3.21` (`linux/riscv64`) con binario Go `1.26.12` y frontend oficial compilados desde `portainer/portainer` tag `2.45.6`, más `docker-cli` y `docker-cli-compose`.

```bash
docker pull ghcr.io/sleonelo/portainer-ce-riscv64:2.45.6

docker volume create portainer_data
docker run -d \
  --name portainer \
  --restart unless-stopped \
  -p 8000:8000 \
  -p 9000:9000 \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  ghcr.io/sleonelo/portainer-ce-riscv64:2.45.6
```
