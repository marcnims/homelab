# Homelab

My home network built on retired enterprise HP ProDesk 600 mini PCs. Six VLANs, default-deny firewall rules, full Docker stack, and remote access via Tailscale.

---

## Hardware

| Device | Specs | Role |
|--------|-------|------|
| HP ProDesk 600 G4 | i5-8500T · 8GB RAM · 256GB SSD | pfSense router/firewall |
| HP ProDesk 600 G5 | i5-9600T · 16GB RAM · 256GB NVMe + 5TB HDD + 2TB HDD | Ubuntu Server 24.04 — Docker stack |
| HP ProDesk 600 G6 | i5-10500 · 40GB RAM · 512GB SSD + 2TB HDD | Linux Mint Debian Edition 7 — daily driver + KVM VMs |
| Netgear GS308E (x2) | 8-port managed switch | Core LAN switching, VLAN trunking |
| Asus router | — | WiFi AP only (router mode disabled) |
| Raspberry Pi 4B (x2) | 4GB RAM | Kali drop box (VLAN 50) · Home Assistant (VLAN 20) |

---

## Network Design

Six VLANs across pfSense and two Netgear GS308E managed switches. Default policy between VLANs is deny — nothing talks to anything else unless explicitly allowed.

| VLAN | Name | Subnet | Purpose |
|------|------|--------|---------|
| 10 | TRUSTED | 10.0.10.0/24 | Main workstation and trusted devices |
| 20 | SERVERS | 10.0.20.0/24 | Home server, Home Assistant Pi |
| 30 | UNTRUSTED | 10.0.30.0/24 | WiFi AP and all wireless clients |
| 40 | CAMERAS | 10.0.40.0/24 | IP cameras — no internet, isolated |
| 50 | LAB | 10.0.50.0/24 | HTB/THM and pentesting — internet only |
| 99 | MGMT | 10.0.99.0/24 | pfSense and switch management |

### Firewall Rules (highlights)
- TRUSTED → SERVERS: allowed
- UNTRUSTED → everything: blocked except internet
- LAB → everything: blocked except internet
- CAMERAS → everything: blocked; only reachable from SERVERS (Frigate)
- MGMT → everything: blocked; only reachable from TRUSTED

---

## Docker Stack (G5)

See [`docker-compose.yml`](docker-compose.yml) for the full config.

| Service | Purpose |
|---------|---------|
| Jellyfin | Media server with GPU passthrough for hardware transcoding |
| Nginx Proxy Manager | Reverse proxy + SSL termination for all services |
| Portainer | Docker management UI |
| Uptime Kuma | Service monitoring dashboard |
| Cloudflare Tunnel | Public exposure of marcnims.com — no open inbound ports |
| marcnims | Self-hosted portfolio site (nginx:alpine container) |

All services are on an internal `homelab` Docker bridge network. NPM handles routing via `*.server` hostnames resolved through pfSense DNS overrides.

### Storage Layout

| Mount | Device | Purpose |
|-------|--------|---------|
| /mnt/media | 5TB HDD | Jellyfin library + Frigate recordings |
| /mnt/data | 2TB HDD | Docker volumes |

---

## Remote Access

Tailscale running as a subnet router on G5 — advertises all VLAN subnets. Gives secure access to every service on the network from anywhere without opening a single port on the router.

---

## G5 Server Setup Notes

- Ubuntu Server 24.04
- SSH key auth only (ed25519), password auth disabled
- UFW configured: allow Docker bridge (172.18.0.0/16), SSH from trusted hosts only
- Power button disabled via `logind.conf` (HandlePowerKey=ignore)
- Docker volumes at `/mnt/data/docker/`
