# Home Lab Services

Docker Compose-based homelab orchestration running on a single Linux host. Services are managed through Docker Compose, with Nginx Proxy Manager handling TLS termination and reverse proxy routing.

## Services

| Service | Image | Purpose | Data Path |
|---------|-------|---------|-----------|
| Nginx Proxy Manager | `jc21/nginx-proxy-manager:latest` | Reverse proxy & TLS termination | `./docker/containers/nginx/data/` |
| Pi-hole | `pihole/pihole:latest` | DNS ad-blocking & resolution | `./docker/containers/pihole/etc-pihole/` |
| WireGuard Easy | `wg-easy/wg-easy:15` | VPN access | Named volume `etc_wireguard` |
| Jellyfin | `jellyfin/jellyfin:latest` | Media streaming | `/internal_hdd/jelly-config/` |
| Nextcloud AIO | `nextcloud/all-in-one` | File sync, office, collaboration | `/ext_hdd/next_drive/` |
| Trilium Notes | `triliumnext/trilium:latest` | Knowledge base / notes | `/ext_hdd/notes/` |
| qBittorrent | `linuxserver/qbittorrent:latest` | BitTorrent client | `./docker/containers/qbit/config/` |
| Radarr | `linuxserver/radarr` | Movie management | `/ext_hdd/config/radarr/` |
| Sonarr | `linuxserver/sonarr` | TV show management | `/ext_hdd/config/sonarr/` |
| Prowlarr | `linuxserver/prowlarr:latest` | Indexer manager | `/ext_hdd/prowlarr/config/` |
| Flaresolverr | `flaresolverr/flaresolverr:latest` | CAPTCHA bypass for Prowlarr | `/ext_hdd/config/flaresolver/` |
| Airflow | `apache/airflow:3.1.8` | Pipeline orchestration (Celery+Redis+Postgres) | `./docker/containers/airflow/` |

## Quick Start

```bash
# Start all managed services
cd docker/containers
docker compose -f cloud_services/docker-compose.yml up -d
docker compose -f nginx/docker-compose.yml up -d
docker compose -f pihole/docker-compose.yml up -d
docker compose -f wg-easy/docker-compose.yml up -d

# Start other services individually or via their own compose files
docker compose -f next_cloud/docker-compose.yml up -d
docker compose -f trilum_notes/docker-compose.yml up -d
docker compose -f qbit/docker-compose.yml up -d
docker compose -f rarr/docker-compose.yml up -d
docker compose -f airflow/docker-compose.yaml up -d
```

## Storage Layout

```
/internal_hdd/
  jelly-config/    # Jellyfin config + cache
  jelly-config/
  cache/

/ext_hdd/
  media/           # Movies, Series (shared with Radarr/Sonarr/qBit)
  notes/           # Trilium notes data
  next_drive/      # Nextcloud data directory
  next_backup/     # Nextcloud backup target
  config/          # App-specific configs (Radarr, Sonarr, Flaresolverr, etc.)
  prowlarr/
```

## External Services (hosted separately on same host)

- **Open WebUI** — LLM chat interface (`openwebui_default` network)
- **RawTherapee** — Photo editing (`rawther_default` network)
- **Vaultwarden** — Bitwarden password manager (standalone, not in this repo)

## Documentation

- [ARCHITECTURE](./ARCHITECTURE.md) — System architecture and diagrams
- [SERVICES](./SERVICES.md) — Detailed service configuration guide
- [NETWORKING](./NETWORKING.md) — Network topology, DNS, and proxy setup
- [SECURITY](./SECURITY.md) — Security considerations and hardening
