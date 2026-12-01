# Security

Security considerations, best practices, and hardening recommendations for the homelab.

---

## Threat Model

```mermaid
flowchart TD
    subgraph external["External Threats"]
        scanner["Port Scanner"]
        brute["Brute Force"]
        exploit["Service Exploit"]
        mitm["MITM / Eavesdropping"]
    end

    subgraph defenses["Defense Layers"]
        dns_filter["Pi-hole - DNS Filtering"]
        firewall["Host Firewall - UFW"]
        tls["TLS Termination - Nginx PM"]
        vpn["WireGuard - Encryption"]
        auth["Application Auth"]
    end

    scanner -.->|ports 53, 80, 443, 81, 51820, 6881, 7070, 8080| defenses
    brute -.->|admin ports, SSH| defenses
    exploit -.->|unpatched services| defenses
    mitm -.->|unencrypted traffic| defenses

    dns_filter --> firewall
    firewall --> tls
    tls --> vpn
    vpn --> auth
```

---

## Layer 1: DNS Filtering (Pi-hole)

### What It Does
- Blocks known malicious/advertising domains at DNS level
- Prevents connections to C2 servers, trackers, malware hosts
- Reduces attack surface by blocking initial payload delivery

### Current Configuration
- **Blocking mode:** NULL (`0.0.0.0`)
- **Cache:** 10,000 entries
- **Local domain:** `*.lan` (never forwarded upstream)
- **Upstream:** Google DNS (`8.8.8.8`, `8.8.4.4`)

### Recommendations

| Action | Priority | Notes |
|--------|----------|-------|
| Add custom blocklists | Medium | Use firebog / oitmc list for additional threats |
| Enable query logging | High | For incident investigation (`queryLogging = true`) |
| Enable DNSSEC | Medium | `dnssec = true` prevents DNS spoofing |
| Rate limiting | High | Re-enable (`rateLimit.count = 1000, interval = 60`) |
| Pi-hole API password | Critical | Already set (password hash present) |

### Custom DNS Rules

```toml
# Force <your-domain> to homelab IP
# Set in docker/containers/pihole/etc-pihole/pihole.toml
FTLCONF_misc_dnsmasq_lines: 'server=/<your-domain>/#;address=/.<your-domain>/<host-ip>'
```

---

## Layer 2: Network Segmentation

### Docker Network Isolation

```
Service          Networks              Risk Level
─────────        ──────────            ────────────
Nginx PM         net + all external    MEDIUM (entry point)
Pi-hole          None (host network)   LOW (DNS only)
WireGuard        wg (isolated)         MEDIUM (VPN endpoint)
Jellyfin         None (host network)   LOW (internal)
Nextcloud        nextcloud-aio (ext)   HIGH (user data)
Trilium          trilum_notes_default  MEDIUM (notes data)
qBittorrent      qbit_default          HIGH (external facing)
Rarr Stack       qbit_default + net    MEDIUM
Airflow          airflow_default       LOW (internal)
```

### Recommendations

1. **Never expose internal services directly** — always route through Nginx Proxy Manager
2. **Use Docker networks for isolation** — services that don't communicate should not share networks
3. **Bind admin interfaces to `127.0.0.1`** where possible (currently done for WireGuard UI)

---

## Layer 3: Reverse Proxy Security (Nginx Proxy Manager)

### TLS Configuration

```yaml
# Required per proxy host
SSL: Enabled (Force)
HTTP/2 Support: Enabled
Forward Host: internal service IP
Block Common Exploits: ✓
HSTS Enabled: ✓
```

### Admin Panel Protection

```
Port 81 (Nginx PM Admin)
  └─ Should be:
     - Behind VPN only (WireGuard)
     - Basic authentication enabled
     - IP whitelist (if static IP)
  └─ Currently: Accessible from LAN
```

> ⚠️ **Action Required:** Restrict port 81 access via firewall rules

### Host-Level Security Headers

Nginx Proxy Manager automatically adds:
```
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

---

## Layer 4: VPN Security (WireGuard)

### Current Setup
- **Image:** `wg-easy/wg-easy:15`
- **Port 51821** — Management UI (bound to `127.0.0.1`)
- **INSECURE=true** — Token authentication disabled
- **Port 51820** — Public VPN endpoint

### Security Concerns

| Issue | Severity | Mitigation |
|-------|----------|------------|
| `INSECURE=true` | High | Token auth disabled; rely on VPN-only access |
| Port 51820 public | Medium | Acceptable (VPN must be reachable) |
| No IP-based restrictions | Low | WireGuard uses key-based auth |

### VPN Access Control

```
Remote User → WireGuard → LAN
                    │
                    ├── DNS → Pi-hole (all traffic filtered)
                    ├── HTTPS → Nginx PM (all services)
                    └── Internal services (direct if needed)
```

### Recommendations

1. Restrict port 81 (Nginx PM admin) to VPN subnet `10.42.42.0/24`
2. Consider enabling WireGuard token auth and access VPN UI via the tunnel
3. Rotate client keys periodically

---

## Layer 5: Application-Level Security

### Per-Service Security Checklist

#### Nextcloud AIO
- [x] Run behind reverse proxy
- [ ] Enable Two-Factor Authentication
- [ ] Use app passwords for third-party clients
- [ ] Enable brute-force protection
- [ ] Regular backups to `/ext_hdd/next_backup/`

#### Jellyfin
- [x] No public port exposed
- [ ] Enable HTTPS in Jellyfin settings (self-signed)
- [ ] Restrict user permissions per profile
- [ ] Limit streaming quality for remote access

#### qBittorrent
- [x] Behind reverse proxy (when configured)
- [ ] Set WebUI authentication
- [ ] Limit upload/download speeds to avoid saturation
- [ ] Enable RSS filtering

#### Radarr / Sonarr
- [x] Behind reverse proxy (when configured)
- [ ] Set WebUI authentication (API key)
- [ ] Restrict torrent categories
- [ ] Enable automatic search only within approved indexers

#### Airflow
- [ ] Enable authentication (currently FAB auth, unconfigured)
- [ ] Use JWT secrets (currently default value `airflow_jwt_secret`)
- [ ] Restrict DAG upload permissions
- [ ] Rotate FERNET_KEY periodically

---

## Password Management

### Where Credentials Are Stored

| Credential | Location | Risk |
|-----------|----------|------|
| Pi-hole API password hash | `etc-pihole/pihole.toml` | Low (hashed) |
| Nextcloud admin | Nginx PM / Nextcloud UI | Medium |
| Airflow admin | `airflow/.env` or default | Medium |
| WireGuard client keys | `etc_wireguard/` named volume | High |
| Rarr API keys | App config in `/ext_hdd/config/` | Medium |

### Recommendations

1. Store sensitive credentials in a password manager (e.g., Vaultwarden)
2. Rotate credentials quarterly
3. Use `.env` files for sensitive values — never hardcode in compose files
4. Back up WireGuard config (`/etc/wireguard/wg0.conf`) externally

---

## Host Hardening

### Firewall (UFW)

```bash
# Recommended rules
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh                     # Your SSH port
sudo ufw allow 53/tcp                  # Pi-hole DNS
sudo ufw allow 53/udp                  # Pi-hole DNS
sudo ufw allow 80/tcp                  # Nginx PM (HTTP)
sudo ufw allow 443/tcp                 # Nginx PM (HTTPS)
sudo ufw allow 51820/udp               # WireGuard
sudo ufw allow 6881/tcp                # qBittorrent
sudo ufw allow 6881/udp                # qBittorrent
sudo ufw enable
```

### Docker Security

```bash
# Recommended daemon settings (/etc/docker/daemon.json)
{
  "dns": ["1.1.1.1"],
  "icc": false,
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

### System Updates

| Component | Update Frequency | Method |
|-----------|-----------------|--------|
| Docker images | Monthly | `docker compose pull && docker compose up -d` |
| Host OS | As released | `apt update && apt upgrade` |
| Kernel | As released | Reboot required |

---

## Incident Response

### Key Files to Preserve

```
/var/log/docker/          # Docker daemon logs
docker/containers/nginx/data/nginx-proxy-manager/data/nginx/ # Nginx proxy logs
/var/log/syslog           # Host syslog
pihole.log                # Pi-hole query log (when enabled)
```

### Compromised Service Checklist

1. **Isolate** — Stop the compromised container
2. **Identify** — Review logs for entry point
3. **Contain** — Block source IPs via Pi-hole or firewall
4. **Rebuild** — Recreate container from fresh image
5. **Restore** — Restore data from last known-good backup
6. **Rotate** — Change all passwords/keys for affected services
