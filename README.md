# Homelab Evolution

A Proxmox-based homelab designed for reliably self-hosting services along with experimenting with new technologies via disposable VM environments. The setup is heavily focused on Infrastructure-as-Code and automation.


## Architecture

> [!NOTE]
> Details:
> - [Network](/docs/network.md)



## Hardware

#### Compute
| Logo | Device | Specs | Role |
|-|-|-|-|
| ![HP](https://cdn.simpleicons.org/hp?size=32) | HP EliteDesk 800 G2 SFF [1] |i5-6500 8GB RAM| NAS |
| ![HP](https://cdn.simpleicons.org/hp?size=32) | HP EliteDesk 800 G2 SFF [2] |i5-6500 8GB RAM |  Proxmox/k3s Node |
| ![Lenovo](https://cdn.simpleicons.org/lenovo?size=32) | Lenovo Thinkcentre M710q |i3-7100T 8GB RAM| Proxmox/k3s Node |
| ![Lenovo](https://cdn.simpleicons.org/lenovo?size=32) | Lenovo Thinkcentre M700 |i3-6100T 16GB RAM| Proxmox/k3s Node |

#### Networking

| Logo | Device | Role |
|-|-|-|
| ![tplink](https://cdn.simpleicons.org/tplink?size=32) | TP-Link Archer C6 | Wi-Fi |
| ![tplink](https://cdn.simpleicons.org/tplink?size=32) | TP-Link TL-SG108E | Managed Switch |
| ![tplink](https://cdn.simpleicons.org/tplink?size=32) | TP-Link TL-SG1006PP | PoE Switch powering the Cameras |

## Services

| | Service | Category | Purpose |
|:-:|---|---|---|
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/proxmox.png" width="32"> | [Proxmox](https://www.proxmox.com) | Infrastructure | Virtualization |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/truenas.png" width="32"> | [TrueNAS](https://www.truenas.com) | Infrastructure | NAS / Storage |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/postgresql.png" width="32"> | [PostgreSQL](https://www.postgresql.org) | Infrastructure | Central Database |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/k3s.png" width="32"> | [K3s](https://k3s.io) | Platform | Kubernetes distribution |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/flux-cd.png" width="32"> | [Flux](https://fluxcd.io) | Platform | GitOps |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/terraform.png" width="32"> | [Terraform](https://developer.hashicorp.com/terraform) | Platform | Infrastructure provisioning |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/ansible.png" width="32"> | [Ansible](https://www.ansible.com) | Platform | Configuration management |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/docker.png" width="32"> | [Docker](https://www.docker.com) | Platform | Container runtime |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/traefik.png" width="32"> | [Traefik](https://traefik.io) | Networking | Ingress |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/cloudflare.png" width="32"> | [cloudflared](https://github.com/cloudflare/cloudflared) | Networking | Tunnel |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/cert-manager.png" width="32"> | [cert-manager](https://cert-manager.io) | Networking | TLS certificates |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/prometheus.png" width="32"> | [Prometheus](https://prometheus.io) | Observability | Metrics |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/alertmanager.png" width="32"> | [Alertmanager](https://github.com/prometheus/alertmanager) | Observability | Alert routing |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/grafana.png" width="32"> | [Grafana](https://grafana.com) | Observability | Dashboards |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/loki.png" width="32"> | [Loki](https://grafana.com/oss/loki/) | Observability | Logs |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/alloy.png" width="32"> | [Alloy](https://grafana.com/oss/alloy/) | Observability | Telemetry collector |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/beszel.png" width="32"> | [Beszel](https://beszel.dev) | Observability | Host monitoring |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/headlamp.png" width="32"> | [Headlamp](https://headlamp.dev) | Dashboards | Kubernetes UI |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/glance.png" width="32"> | [Glance](https://github.com/glanceapp/glance) | Dashboards | Start page |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/dashboard.png" width="32"> | Evolution Dashboard | Dashboards | Custom dashboard |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="32"> | [Status API](https://github.com/kristiangogov/go-server) | Dashboards | Custom Go status API |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/docmost.png" width="32"> | [Docmost](https://docmost.com) | Productivity | Wiki |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/silverbullet.png" width="32"> | [SilverBullet](https://silverbullet.md) | Productivity | Notes |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/karakeep.png" width="32"> | [Karakeep](https://karakeep.app) | Productivity | Bookmarks |
| <img src="https://cdn.jsdelivr.net/gh/selfhst/icons/png/kaneo.png" width="32"> | [Kaneo](https://kaneo.app) | Productivity | Project management |
| <img src="https://cdn.jsdelivr.net/gh/selfhst/icons/png/norish.png" width="32"> | [Norish](https://github.com/norish-recipes/norish) | Home | Recipes |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/frigate.png" width="32"> | [Frigate](https://frigate.video) | Home | NVR |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/mosquitto.png" width="32"> | [Mosquitto](https://mosquitto.org) | Home | MQTT broker |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/ntfy.png" width="32"> | [ntfy](https://ntfy.sh) | Home | Notifications |