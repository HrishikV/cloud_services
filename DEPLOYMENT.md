# Deployment Guide

Step-by-step instructions for setting up and maintaining the homelab.

---

## Prerequisites

- Linux host with Docker Engine 24+ and Docker Compose v2
- External storage mounted at `/ext_hdd/` and optionally `/internal_hdd/`
- Domain name with wildcard DNS (e.g., `*.<your-domain>`) pointing to host
- User with PUID=1000 and PGID=1000

---

## Initial Setup

### 1. Clone Repository

```bash
git clone <repo-url> home_lab_services
cd home_lab_services
git remote add origin <remote-repo-url>
git push -u origin main
```

### 2. Create External Networks

Services that use external networks must have them created on the host before starting their compose files.

```bash
# Create networks used by services in this repo
docker network create nextcloud-aio
docker network create trilum_notes_default
docker network create qbit_default
docker network create airflow_default
docker network create rawther_default
docker network create openwebui_default
```

### 3. Create Required Directories

```bash
# NextCloud AIO data
mkdir -p /ext_hdd/next_drive
mkdir -p /ext_hdd/next_backup

# Jellyfin
mkdir -p /internal_hdd/jelly-config/jelly-config
mkdir -p /internal_hdd/jelly-cache

# Trilium Notes
mkdir -p /ext_hdd/notes

# Media (for qBittorrent, Radarr, Sonarr)
mkdir -p /ext_hdd/media/movies
mkdir -p /ext_hdd/media/series

# App configs
mkdir -p /ext_hdd/config/radarr
mkdir -p /ext_hdd/config/sonarr
mkdir -p /ext_hdd/config/flaresolver
mkdir -p /ext_hdd/prowlarr/config

# Nginx Proxy Manager
mkdir -p docker/containers/nginx/data/nginx-proxy-manager/data
mkdir -p docker/containers/nginx/data/nginx-proxy-manager/letsencrypt

# qBittorrent
mkdir -p docker/containers/qbit/config
```

### 4. Set Ownership

```bash
# Ensure all data dirs are owned by PUID/PGID (1000:1000)
sudo chown -R 1000:1000 /ext_hdd/
sudo chown -R 1000:1000 /internal_hdd/
```

### 5. Start Services (Order Matters)

```bash
# Step 1: Start DNS (foundation)
cd docker/containers/pihole
docker compose up -d

# Step 2: Start WireGuard VPN
cd ../wg-easy
docker compose up -d

# Step 3: Start Nginx Proxy Manager (needs all networks)
cd ../nginx
docker compose up -d

# Step 4: Start external-network services
cd ../next_cloud
docker compose up -d

cd ../trilum_notes
docker compose up -d

cd ../qbit
docker compose up -d

cd ../airflow
docker compose up -d

# Step 5: Start Rarr stack (shares networks with qbit)
cd ../rarr
docker compose up -d

# Step 6: Start Jellyfin (separate, no special network needs)
cd ../cloud_services
docker compose up -d
```

---

## Post-Deployment Configuration

### Nginx Proxy Manager

1. Access admin: `http://<host-ip>:81`
2. Default credentials: `admin@example.com` / `changeme`
3. **Change password immediately**
4. Create proxy hosts:

| Subdomain | Forward Host | Forward Port | SSL |
|-----------|-------------|--------------|-----|
| `cloud.<your-domain>` | `nextcloud-aio-mastercontainer` or app IP | 11000 | Force + Issue |
| `trilium.<your-domain>` | `trilium` or container IP | 8080 | Force + Issue |
| `radarr.<your-domain>` | `radarr` or container IP | 7878 | Force + Issue |
| `sonarr.<your-domain>` | `sonarr` or container IP | 8989 | Force + Issue |
| `prowlarr.<your-domain>` | `prowlarr` or container IP | 9696 | Force + Issue |
| `qbittorrent.<your-domain>` | `qbittorrent` or container IP | 8080 | Force + Issue |
| `airflow.<your-domain>` | `airflow-apiserver` or container IP | 8080 | Force + Issue |
| `jellyfin.<your-domain>` | `jellyfin` or container IP | 8096 | Force + Issue |

> For "Forward Host", use the container name from the respective compose file, or look up the IP with `docker inspect <container>`.

### Nextcloud AIO

1. Access admin: `https://<host-ip>:7070`
2. Set your domain (e.g., `cloud.<your-domain>`)
3. Configure storage (already set to `/ext_hdd/next_drive/`)
4. Wait for Nextcloud to initialize (may take 5-10 minutes)
5. Access: `https://cloud.<your-domain>`

### WireGuard

1. Access UI: `http://<host-ip>:51821`
2. Create clients and download `.conf` files
3. Distribute to devices

### qBittorrent

1. Configure WebUI authentication
2. Set download directories:
   - Movies → `/downloads/movies/`
   - Series → `/downloads/series/`
3. Add category-based rules for auto-sorting

### Rarr Stack

1. **Prowlarr** — Add indexer(s)
2. **Radarr** — Connect Prowlarr, set movie root path (`/media/movies`)
3. **Sonarr** — Connect Prowlarr, set series root path (`/media/series`)
4. **Flaresolverr** — Set URL to `http://flaresolverr:8194`
5. Connect qBittorrent to Sonarr/Radarr

### Airflow

1. Access: `http://airflow.<your-domain>` or direct port
2. Default credentials: `airflow` / `airflow`
3. **Change password immediately**
4. Upload DAGs to `docker/containers/airflow/dags/`

---

## Maintenance

### Update All Services

```bash
# Pull latest images for all compose files
cd docker/containers
for dir in */; do
  cd "$dir"
  docker compose pull 2>/dev/null
  cd ..
done

# Restart services that have new images
for dir in */; do
  cd "$dir"
  docker compose up -d --remove-orphans 2>/dev/null
  cd ..
done
```

### Update Individual Service

```bash
cd docker/containers/<service>
docker compose pull
docker compose up -d --remove-orphans
```

### Backup Procedure

```bash
# Full homelab backup
tar czf /backup/homelab-$(date +%Y%m%d).tar.gz \
  docker/containers/pihole/etc-pihole \
  docker/containers/nginx/data \
  docker/containers/qbit/config \
  docker/containers/airflow/dags \
  docker/containers/airflow/config \
  /ext_hdd/next_backup/  # Nextcloud has its own backup

# WireGuard config backup
cp docker/containers/wg-easy/etc_wireguard /path/to/backup/
```

### Monitor Disk Space

```bash
df -h /ext_hdd
df -h /internal_hdd

# Check Docker container disk usage
docker system df
```

---

## Troubleshooting

### Services Can't Resolve DNS

```bash
# Check Pi-hole is running
docker ps | grep pihole

# Verify Pi-hole network connectivity
docker exec pihole ping 8.8.8.8

# Check DNS resolution for internal domains
docker exec <container> ping cloud.<your-domain>
```

### Nginx Proxy Manager Can't Reach Services

```bash
# Verify all networks exist
docker network ls | grep -E "cloud_services|nextcloud|trilum|qbit|airflow"

# Check if service container has the right network
docker network inspect cloud_services:net
```

### Nextcloud AIO Not Starting

```bash
# Check master container logs
docker logs nextcloud-aio-mastercontainer

# Verify Docker socket is mounted
docker run --rm --privileged -v /var/run/docker.sock:/var/run/docker.sock alpine ls /var/run/docker.sock
```
