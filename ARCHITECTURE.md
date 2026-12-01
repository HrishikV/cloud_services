# Architecture

This document describes the system architecture of the Home Lab Services.

## 1. Context Diagram

High-level view of external actors interacting with the homelab.

```mermaid
C4Context
    title Homelab Context Diagram
    Person(user, "Home User", "Accesses services over LAN or VPN")
    Person(remote_user, "Remote User", "Connects via WireGuard VPN or HTTPS")
    Person_Ext(ext_dns, "External DNS", "Google 8.8.8.8")
    System_Ext(media_store, "External Storage", "NAS or External Drive")

    System_Boundary(homelab, "Home Lab") {
        System(pihole, "Pi-hole", "DNS resolver and ad blocker")
        System(nginx, "Nginx Proxy Manager", "Reverse proxy and TLS")
        System(nextcloud, "Nextcloud", "File sync and collaboration")
        System(jellyfin, "Jellyfin", "Media streaming")
        System(trilium, "Trilium Notes", "Knowledge base")
        System(rarr, "Rarr Stack", "Radarr Sonarr and Prowlarr")
        System(qbit, "qBittorrent", "Torrent client")
        System(airflow, "Airflow", "Pipeline orchestration")
        System(wg, "WireGuard", "VPN gateway")
    }

    Rel(user, pihole, "DNS queries")
    Rel(user, nginx, "HTTPS requests")
    Rel(remote_user, wg, "VPN tunnel")
    Rel(remote_user, nginx, "HTTPS via VPN")

    Rel_D(ext_dns, pihole, "Forward queries")
    Rel(pihole, nginx, "Resolves hostnames")
    Rel(nginx, nextcloud, "proxy_pass")
    Rel(nginx, jellyfin, "proxy_pass")
    Rel(nginx, trilium, "proxy_pass")
    Rel(nginx, rarr, "proxy_pass")
    Rel(nginx, qbit, "proxy_pass")
    Rel(nginx, airflow, "proxy_pass")

    Rel(rarr, qbit, "triggers downloads")
    Rel(rarr, media_store, "copies media")
    Rel(media_store, jellyfin, "serves media")
    Rel_D(airflow, media_store, "writes to")

    Rel_D(airflow, pihole, "DNS resolution")
```

## 2. Container Diagram

Internal containers and their interconnections.

```mermaid
C4Container
    title Homelab Container Diagram
    Container_Boundary(docker, "Docker Compose - cloud_services") {
        Container(nginx_pm, "Nginx Proxy Manager", "Docker")
        Container(pi_hole, "Pi-hole", "Docker")
        Container(wg_easy, "WireGuard Easy", "Docker")
        Container(jellyfin, "Jellyfin", "Docker")
    }

    Container_Boundary(nextcloud_aio, "Nextcloud AIO") {
        Container(nc_master, "Nextcloud Master", "Docker")
        Container(nc_app, "Nextcloud App", "Docker")
    }

    Container_Boundary(rarr_stack, "Rarr Stack") {
        Container(radarr, "Radarr", "Docker")
        Container(sonarr, "Sonarr", "Docker")
        Container(prowlarr, "Prowlarr", "Docker")
        Container(flaresolverr, "Flaresolverr", "Docker")
    }

    Container_Boundary(qbit, "qBittorrent") {
        Container(qb_app, "qBittorrent", "Docker")
    }

    Container_Boundary(trilium, "Trilium Notes") {
        Container(trilium_app, "Trilium", "Docker")
    }

    Container_Boundary(airflow_stack, "Apache Airflow") {
        Container(airflow_api, "API Server", "Docker")
        Container(airflow_sched, "Scheduler", "Docker")
        Container(airflow_worker, "Celery Worker", "Docker")
        Container(airflow_trig, "Triggerer", "Docker")
        Container(airflow_dag_proc, "DAG Processor", "Docker")
        Container(postgres, "PostgreSQL", "Docker")
        Container(redis, "Redis", "Docker")
    }

    Rel_D(nginx_pm, nc_app, "proxy_pass")

    Rel(radarr, qb_app, "triggers downloads")
    Rel(sonarr, qb_app, "triggers downloads")
    Rel(prowlarr, flaresolverr, "CAPTCHA resolution")
    Rel_D(airflow_api, postgres, "reads/writes")
    Rel(airflow_sched, redis, "broker")
    Rel(airflow_worker, redis, "broker")
```

## 3. Network Topology

Docker networks and their role in service isolation and communication.

```mermaid
flowchart TD
    subgraph homelab_net ["Homelab Network Stack"]
        direction TB
        subgraph bridge_nets ["Bridge Networks"]
            net_cloud["cloud_services:net"]
            net_wg["wg-easy:wg"]
        end

        subgraph ext_nets ["External Networks"]
            net_nc["nextcloud-aio"]
            net_trilium["trilum_notes_default"]
            net_qbit["qbit_default"]
            net_airflow["airflow_default"]
            net_openwebui["openwebui_default"]
            net_rawther["rawther_default"]
        end
    end

    net_cloud -.-> net_qbit
    net_cloud -.-> net_nc
    net_cloud -.-> net_trilium
    net_cloud -.-> net_airflow

    wg_easy["wg-easy"] --> net_wg
    net_wg -.-> vpn_clients["VPN Clients"]
    vpn_clients -.-> net_cloud
```

## 4. Data Flow — Torrent Automation

The Rarr stack automation pipeline.

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Sonarr as Sonarr
    participant Radarr as Radarr
    participant Prowlarr as Prowlarr
    participant Flare as Flaresolverr
    participant Qbit as qBittorrent

    User->>Sonarr: Search for TV episode
    Sonarr->>Prowlarr: Query indexers
    Prowlarr->>Flare: Resolve CAPTCHA
    Flare-->>Prowlarr: Search results
    Prowlarr-->>Sonarr: Torrent results
    Sonarr->>Qbit: Send torrent magnet
    Qbit-->>Sonarr: Downloading

    User->>Radarr: Search for movie
    Radarr->>Prowlarr: Query indexers
    Prowlarr->>Flare: Resolve CAPTCHA
    Flare-->>Prowlarr: Search results
    Prowlarr-->>Radarr: Torrent results
    Radarr->>Qbit: Send torrent magnet
    Qbit-->>Radarr: Downloading
```

## 5. DNS Resolution Flow

How DNS queries are routed through the homelab.

```mermaid
flowchart TD
    dev1["LAN Device"] --> q1["1. DNS query"]
    dev2["Remote Device"] --> q2["2. DNS query"]
    q1 --> ftl["FTL DNS Engine"]
    q2 --> ftl
    ftl --> ccheck["3. Check cache"]
    ccheck --> cache["DNS Cache"]
    cache --> chit["4. Cache hit"]
    cache --> cmiss["5. Cache miss"]
    cmiss --> gravity["Gravity List"]
    gravity --> blocked{"Blocked?"}
    blocked --> byes["6. Return 0.0.0.0"]
    blocked --> bno["7. Forward upstream"]
    bno --> google["Google DNS"]
    google --> resolution["8. Resolution"]
    resolution --> ftl
    dev1 --> result["A/AAAA record"]
    dev2 --> result
```

## 6. Deployment Architecture

Service startup order and dependencies.

```mermaid
flowchart TD
    start([Host Boot]) --> docker["Docker daemon start"]

    subgraph dns_layer ["DNS Layer"]
        pihole["Pi-hole"]
    end

    subgraph net_layer ["Network Layer"]
        wg["WireGuard Easy"]
    end

    subgraph proxy_layer ["Proxy Layer"]
        nginx_pm["Nginx Proxy Manager"]
    end

    subgraph core_apps ["Core Apps"]
        nextcloud["Nextcloud AIO"]
        trilium["Trilium Notes"]
        jellyfin["Jellyfin"]
    end

    subgraph media_auto ["Media Automation"]
        qbit["qBittorrent"]
        rarr["Rarr Stack"]
    end

    subgraph data_pipe ["Data Pipelines"]
        airflow["Apache Airflow"]
    end

    docker --> dns_layer
    dns_layer --> net_layer
    net_layer --> proxy_layer
    proxy_layer --> core_apps
    proxy_layer --> media_auto
    proxy_layer --> data_pipe
    pihole -.-> media_auto
    pihole -.-> data_pipe
    qbit -.-> rarr
```

## 7. Security Architecture

Security controls and isolation boundaries.

```mermaid
flowchart LR
    subgraph internet ["Internet"]
        attacker["Potential Threat"]
    end

    subgraph edge_layer ["Edge Protection"]
        pihole["Pi-hole"]
        nginx["Nginx Proxy Manager"]
    end

    subgraph internal ["Internal Services"]
        wg["WireGuard"]
        nc["Nextcloud"]
        trilium["Trilium"]
    end

    attacker -->|"Port scanning"| pihole
    pihole -->|"Blocked domains"| null_node["Drop"]
    attacker -->|"HTTP/HTTPS"| nginx
    nginx -->|"Authenticated"| nc
    nginx -->|"Authenticated"| trilium
    remote["Remote User"] -->|"VPN first"| wg
    wg -->|"Tunneled traffic"| nginx

    classDef edgeStyle fill:#1e3a5f,stroke:#3b82f6,color:#bfdbfe
    classDef internalStyle fill:#1e293b,stroke:#475569,color:#f1f5f9
    classDef dropStyle fill:#451a03,stroke:#ea580c,color:#ffedd5
    class null_node dropStyle
```
