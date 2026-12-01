# Services

Detailed configuration guide for each service in the homelab.

---

## Nginx Proxy Manager

- **Image:** `jc21/nginx-proxy-manager:latest`
- **Container:** `nginx-proxy-manager`
- **Port 80** — Public HTTP
- **Port 443** — Public HTTPS
- **Port 81** — Admin interface (should be restricted)
- **Data:** `./docker/containers/nginx/data/nginx-proxy-manager/`
- **Networks:** `net` (local bridge) + all external networks

### Configuration

```yaml
ports:
  - '80:80'
  - '81:81'
  - '443:443'
volumes:
  - ./data/nginx-proxy-manager/data:/data
  - ./data/nginx-proxy-manager/letsencrypt:/etc/letsencrypt
```

### Purpose

Sits in front of all internal services, providing:
- HTTPS termination with Let's Encrypt automation
- Reverse proxy rules per subdomain
- Basic access authentication on admin panel

### Proxy Rules Needed

| Subdomain | Target | Port |
|-----------|--------|------|
| `cloud.<your-domain>` | Nextcloud AIO | 11000 |
| `trilium.<your-domain>` | Trilium Notes | 8080 |
| `jellyfin.<your-domain>` | Jellyfin | 8096 |
| `radarr.<your-domain>` | Radarr | 7878 |
| `sonarr.<your-domain>` | Sonarr | 8989 |
| `prowlarr.<your-domain>` | Prowlarr | 9696 |
| `qbittorrent.<your-domain>` | qBittorrent | 8080 |
| `airflow.<your-domain>` | Airflow | 8080 |

---

## Pi-hole

- **Image:** `pihole/pihole:latest` (v6.9)
- **Container:** `pihole`
- **Port 53** — DNS (TCP+UDP)
- **Port 8080** — Web admin interface
- **Data:** `./docker/containers/pihole/etc-pihole/`
- **Domain:** `*.lan` (local), `*.<your-domain>` (external)
- **Upstream DNS:** Google (`8.8.8.8`, `8.8.4.4`)
- **Listening mode:** ALL (accepts from all interfaces)

### Key Settings

```toml
dns.listeningMode = "ALL"
dns.blocking.active = true
dns.blocking.mode = "NULL"
dns.cache.size = 10000
dns.domain.name = "lan"
dns.domain.local = true
```

### Custom DNS Rules

```
# Force all <your-domain> queries to homelab IP
server=/<your-domain>/#
address=/.<your-domain>/<host-ip>
```

### Notable Changes from Defaults

| Setting | Value | Default |
|---------|-------|---------|
| `queryLogging` | `false` | `true` |
| `bogusPriv` | `false` | `true` |
| `maxDBdays` | `0` | `91` |
| `rateLimit.count` | `0` | `1000` |
| `listeningMode` | `ALL` | `LOCAL` |

> ⚠️ Pi-hole runs on the host directly (not behind proxy). Admin interface at `http://<host-ip>:8080/admin/`

---

## WireGuard Easy

- **Image:** `ghcr.io/wg-easy/wg-easy:15`
- **Container:** `wg-easy`
- **Port 51820/UDP** — VPN interface
- **Port 51821/tcp** — Management UI (localhost only)
- **Network:** `wg` (10.42.42.0/24, fd00:abcd:ef01:2345::/64)
- **Data:** Named volume `etc_wireguard`

### Key Settings

```yaml
environment:
  - INSECURE=true  # Disable token auth (use VPN for access control)
ports:
  - 127.0.0.1:51821:51821  # Only accessible from host
  - "51820:51820/udp"       # VPN interface - public
```

### Network Config

```
IPv4: 10.42.42.0/24
IPv6: fd00:abcd:ef01:2345::/64
Server: 10.42.42.1 (assumed)
```

---

## Jellyfin

- **Image:** `jellyfin/jellyfin:latest`
- **Container:** `jellyfin`
- **User:** 1000:1000
- **Group:** 987 (video)
- **Hardware Accel:** `/dev/dri/renderD128`
- **Data:**
  - Config: `/internal_hdd/jelly-config/jelly-config/`
  - Cache: `/internal_hdd/jelly-cache/`
  - Media: `/ext_hdd/media/movies/`, `/ext_hdd/media/series/`

> 📌 Ports commented out — served through Nginx Proxy Manager when configured

---

## Nextcloud AIO

- **Image:** `nextcloud/all-in-one`
- **Container:** `nextcloud-aio-mastercontainer`
- **Port 7070** — AIO admin interface (HTTPS, self-signed)
- **Apache internal:** 11000 on `127.0.0.1`
- **Data:**
  - Nextcloud data: `/ext_hdd/next_drive/`
  - Backups: `/ext_hdd/next_backup/`
- **Network:** `nextcloud-aio` (external)

### Key Environment Variables

```yaml
DNS: 1.1.1.1
APACHE_PORT: 11000
APACHE_IP_BINDING: 127.0.0.1
NEXTCLOUD_DATADIR: /ext_hdd/next_drive
NEXTCLOUD_MOUNT: /ext_hdd/
SKIP_DOMAIN_VALIDATION: true
```

> ⚠️ Configure via `https://<host-ip>:7070` — set domain, then proxy via Nginx

---

## Trilium Notes

- **Image:** `triliumnext/trilium:latest`
- **Container:** `trilium`
- **Default port:** 8080 (commented out — behind proxy)
- **Data:** `/ext_hdd/notes/`
- **Network:** `trilum_notes_default` (external)

---

## qBittorrent

- **Image:** `lscr.io/linuxserver/qbittorrent:latest`
- **Container:** `qbittorrent`
- **Port 6881/TCP+UDP** — BitTorrent
- **WebUI:** port 8080
- **Data:**
  - Config: `./docker/containers/qbit/config/`
  - Downloads: `/ext_hdd/media/`

### Category Structure

Categories defined in config for automated media sorting (movies, series, etc.).

---

## Rarr Stack

All services run on user PUID=1000 / PGID=1000 and share the `qbit_default` network.

| Service | Image | Config Path | Default Port |
|---------|-------|-------------|--------------|
| Radarr | `linuxserver/radarr` | `/ext_hdd/config/radarr/` | 7878 |
| Sonarr | `linuxserver/sonarr` | `/ext_hdd/config/sonarr/` | 8989 |
| Prowlarr | `linuxserver/prowlarr:latest` | `/ext_hdd/prowlarr/config/` | 9696 |
| Flaresolverr | `ghcr.io/flaresolverr/flaresolverr:latest` | `/ext_hdd/config/flaresolver/` | 8194 |

### Network Configuration

```yaml
networks:
  net:              # Local bridge (Nginx PM visibility)
  qbit_default:     # External (shared with qBittorrent)
```

Both `net` and `qbit_default` networks allow services to reach qBittorrent while remaining visible to the proxy.

---

## Apache Airflow

Full CeleryExecutor stack with PostgreSQL and Redis backends.

### Components

| Component | Image | Profile | Port |
|-----------|-------|---------|------|
| PostgreSQL | `postgres:16` | — | 5432 (internal) |
| Redis | `redis:7.2-bookworm` | — | 6379 (internal) |
| API Server | `apache/airflow:3.1.8` | — | — |
| Scheduler | `apache/airflow:3.1.8` | — | 8974 (health) |
| DAG Processor | `apache/airflow:3.1.8` | — | — |
| Worker (Celery) | `apache/airflow:3.1.8` | — | — |
| Triggerer | `apache/airflow:3.1.8` | — | — |
| CLI | `apache/airflow:3.1.8` | `debug` | — |
| Flower (monitoring) | `apache/airflow:3.1.8` | `flower` | 5555 |

### Environment

```bash
AIRFLOW_UID=1000
# Default admin: airflow / airflow
# JWT secret: airflow_jwt_secret
```

### Volumes

```
./dags/      -> /opt/airflow/dags
./logs/      -> /opt/airflow/logs
./config/    -> /opt/airflow/config
./plugins/   -> /opt/airflow/plugins
```

### Network

- Uses `airflow_default` external network
- Data dir mounted at `${AIRFLOW_PROJ_DIR:-.}/`

---

## External Services (Not in This Repo)

| Service | Network | Notes |
|---------|---------|-------|
| Open WebUI | `openwebui_default` | LLM chat interface |
| RawTherapee | `rawther_default` | Photo editing |
| Vaultwarden | Standalone | Password manager |
