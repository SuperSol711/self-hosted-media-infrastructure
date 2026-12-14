# Self-Hosted Media & Network Infrastructure

## Overview

This project is a self-hosted media server built on a headless Dell OptiPlex running Linux.

The system uses Docker Compose to deploy and manage multiple containerized applications that work together to provide automated media management, centralized streaming, and secure remote access.

The infrastructure integrates a WireGuard VPN gateway through Gluetun to isolate application network traffic, while Tailscale provides encrypted remote connectivity for authorized devices without requiring publicly exposed router ports.

The goal was to build a reliable, remotely accessible media infrastructure that can be maintained and expanded through a centralized Linux server.
## Technology Stack

| Technology | Purpose |
|---|---|
| Debian/Linux | Server operating system |
| Docker | Application containerization |
| Docker Compose | Multi-container orchestration |
| Gluetun | VPN gateway and network firewall |
| WireGuard | Encrypted VPN tunnel |
| AirVPN | VPN provider |
| Tailscale | Secure remote access |
| Jellyfin | Media streaming |
| Seerr | Media request management |
| Radarr | Movie management |
| Sonarr | TV series management |
| Prowlarr | Indexer management |
| qBittorrent | Download client |
| FlareSolverr | Browser challenge handling |
## System Architecture

### Host Infrastructure

The media server runs on a headless Dell OptiPlex running Linux. Docker Compose manages the application stack, while SSH provides remote command-line administration.

### Container Networking

The application containers share the network namespace of the Gluetun VPN container using Docker's `network_mode: "container:vpn"` configuration.

This architecture routes application network traffic through a centralized WireGuard VPN connection.

The VPN container also provides firewall rules designed to prevent application traffic from escaping through the normal network connection if the VPN tunnel becomes unavailable.

### Remote Access

Tailscale is installed directly on the Linux host and provides encrypted remote connectivity between authorized devices.

Application ports are published through the Gluetun container, with firewall rules allowing traffic from the Tailscale network.

This allows remote devices to access Jellyfin and Seerr without exposing application ports directly to the public internet.

### Media Storage

Persistent application configurations are stored in dedicated directories.

Media files and downloads are stored separately from application configurations, allowing the containers to be recreated without losing their persistent application data.

### Hardware Acceleration

Jellyfin receives access to the host's Intel graphics device through `/dev/dri`, enabling Intel Quick Sync Video hardware acceleration for supported transcoding workloads.
## Architecture Diagram

```mermaid
flowchart TD
    A["Dell OptiPlex - Linux Host"] --> B["Docker Compose"]

    B --> C["Gluetun VPN Gateway"]
    C --> D["WireGuard Tunnel"]
    D --> E["AirVPN"]

    C --> F["Jellyfin"]
    C --> G["Seerr"]
    C --> H["Radarr"]
    C --> I["Sonarr"]
    C --> J["Prowlarr"]
    C --> K["qBittorrent"]
    C --> L["FlareSolverr"]

    M["Remote Devices"] --> N["Tailscale"]
    N --> O["Linux Host / Gluetun Published Ports"]
    O --> F
    O --> G

    F --> P["Media Storage"]
    H --> P
    I --> P
    K --> P

    A --> Q["Intel Quick Sync"]
    Q --> F
