# Networking

This document covers DNS, network topology, and reverse proxy configuration for the homelab.

---

## DNS Architecture

### Topology

```
Client Device
    │
    ├── LAN DNS → <host-ip> (Pi-hole)
    │                   │
    │                   ├── Local resolution → /etc/hosts / Gravity list
    │                   │
    │                   ├── Cache lookup (10,000 entries)
    │                   │
    │                   ├── Blocked → return 0.0.0.0
    │                   │
    │                   └── Forward → 8.8.8.8 / 8.8.4.4 (Google)
    │                              or <router-ip> for .lan
    │
    └── VPN DNS → 10.42.42.1 (WireGuard → Pi-hole)
```

### DNS Zones

| Domain | Type | Resolver | Notes |
|--------|------|----------|-------|
| `*.<your-domain>` | Hostname | Pi-hole → <host-ip> | All external services |
| `*.lan` | Local | Pi-hole internal | Internal hostnames |
| `pihole.lan` | A record | Pi-hole → <host-ip> | Pi-hole admin |

### Pi-hole Custom DNS Rules

```
# Force all .dedyn.io queries to homelab IP
server=/<your-domain>/#
address=/.<your-domain>/<host-ip>
```

---

## Docker Network Topology

### Local Networks (Defined in This Repo)

#### 1. `cloud_services:net` (Bridge)

```
Purpose: Nginx Proxy Manager + Rarr stack
Subnet: Docker default (172.18.0.0/16 typically)
Services:
  - Nginx Proxy Manager (central hub)
  - Radarr
  - Sonarr
  - Prowlarr
  - Flaresolverr
```

#### 2. `wg-easy:wg` (Bridge with dual-stack)

```
Purpose: WireGuard VPN subnet
IPv4: 10.42.42.0/24
IPv6: fd00:abcd:ef01:2345::/64
Server: 10.42.42.42 (wg-easy container)
VPN clients: 10.42.42.x
```

### External Networks (Defined on Host, Referenced by This Repo)

| Network | Driver | Services | Managed By |
|---------|--------|----------|------------|
| `nextcloud-aio` | bridge | Nextcloud AIO (master + app) | Nextcloud AIO itself |
| `trilum_notes_default` | bridge | Trilium Notes | Trilium compose |
| `qbit_default` | bridge | qBittorrent | qBittorrent compose |
| `airflow_default` | bridge | Apache Airflow stack | Airflow compose |
| `openwebui_default` | bridge | Open WebUI | External |
| `rawther_default` | bridge | RawTherapee | External |

---

## Inter-Network Communication

```mermaid
flowchart TD
    subgraph "External Networks"
        nc["nextcloud-aio"]
        trilium["trilum_notes_default"]
        qbit["qbit_default"]
        airflow["airflow_default"]
    end

    subgraph "Local Network"
        net["cloud_services:net (Nginx PM + Rarr)"]
        wg["wg-easy:wg (VPN subnet)"]
    end

    net -.->|shared Docker socket| nc
    net -.->|network reference| trilium
    net -.->|network reference + volumes| qbit
    net -.->|network reference| airflow

    qbit <-.->|"shared volumes: /ext_hdd/media/"| net

    wg -.->|"tunneled DNS"| net
```

### Volume Sharing Pattern

| Source Volume | Consumers | Mount Point |
|---------------|-----------|-------------|
| `/ext_hdd/media/` | qBittorrent, Radarr, Sonarr, Jellyfin | `/downloads` or `/media` |
| `/ext_hdd/notes/` | Trilium Notes | `/home/node/trilium-data` |
| `/ext_hdd/next_drive/` | Nextcloud AIO | Nextcloud data dir |
| `/internal_hdd/jelly-config/` | Jellyfin | `/config` |

---

## Reverse Proxy Configuration

### Architecture

```
Internet
    │
    ▼
Port 80 (HTTP) ─────────┐
Port 443 (HTTPS) ───────┤
    │                    │
    ▼                   │
Nginx Proxy Manager     │
    │                   │
    ├─ 443 → cloud.<your-domain>    → Nextcloud:11000
    ├─ 443 → trilium.<your-domain>  → Trilium:8080
    ├─ 443 → jellyfin.<your-domain> → Jellyfin:8096
    ├─ 443 → radarr.<your-domain>   → Radarr:7878
    ├─ 443 → sonarr.<your-domain>   → Sonarr:8989
    ├─ 443 → prowlarr.<your-domain> → Prowlarr:9696
    ├─ 443 → qbittorrent.<your-domain> → qBittorrent:8080
    ├─ 443 → airflow.<your-domain>  → Airflow:8080
    │
    └─ 81 → admin interface (basic auth)
```

### Proxy Requirements

Each upstream service needs:

1. **Listen on `127.0.0.1`** (or a Docker-internal IP) to prevent direct exposure
2. **HTTP-only** (TLS handled by Nginx)
3. **Host header pass-through** for apps that validate origins

### Nginx Proxy Manager Settings

```yaml
# Recommended block settings per proxy host:
Forward Hostname: <service-container-ip-or-alias>
Forward Port: <service-port>
Block Common Exploits: ✓
Cache Files: ✗
WebSocket Proxy: ✓ (for Airflow, Nextcloud)
```

---

## Firewall / Port Exposure Summary

| Port | Protocol | Service | Binding | Notes |
|------|----------|---------|---------|-------|
| 53 | TCP+UDP | Pi-hole | 0.0.0.0 | DNS |
| 80 | TCP | Nginx Proxy Manager | 0.0.0.0 | HTTP → HTTPS redirect |
| 81 | TCP | Nginx Proxy Manager Admin | 0.0.0.0 | ⚠️ Should be restricted |
| 443 | TCP | Nginx Proxy Manager | 0.0.0.0 | HTTPS (all services) |
| 51820 | UDP | WireGuard | 0.0.0.0 | VPN interface |
| 51821 | TCP | WireGuard UI | 127.0.0.1 | Host-only |
| 6881 | TCP+UDP | qBittorrent | 0.0.0.0 | BitTorrent (port forward) |
| 7070 | TCP | Nextcloud AIO | 0.0.0.0 | Admin (self-signed) |
| 8080 | TCP | Pi-hole Web, qBittorrent, others | 0.0.0.0 | Various (some behind proxy) |

### Recommended Host Firewall (UFW / iptables)

```bash
# Allow essential services
ufw allow 53/tcp
ufw allow 53/udp
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 51820/udp
ufw allow 6881/tcp  # qBittorrent
ufw allow 6881/udp  # qBittorrent

# Restrict admin interfaces
ufw deny 81/tcp       # Nginx PM admin
ufw deny 7070/tcp     # Nextcloud AIO (use VPN)
ufw deny 8080/tcp     # Pi-hole (internal only)

# Default deny incoming
ufw default deny incoming
ufw default allow outgoing
```
