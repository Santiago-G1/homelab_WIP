> [!WARNING]  
> **Work in Progress:** This repository is currently under active development.

# Homelab
Declarative infrastructure for a Proxmox homelab: Terraform provisions the containers, Ansible configures them, Docker Compose runs the services.

## Project Goal

The goal is a lab that can be rebuilt from this repository. It covers:
- Declarative Infrastructure as Code (IaC)
- Automated node and container configuration
- Containerized service orchestration
## Architecture

![Architecture Diagram](/docs/homelab-visual.drawio.svg#gh-light-mode-only)
![Architecture Diagram](/docs/homelab-visual.drawio.svg#gh-dark-mode-only)

## Hardware:
- **WAN:** Starlink Standard 4 (Bypass Mode)
- **Routing:** Cudy WR3000 (192.168.10.1)
- **Switching:** Mercury 1Gbps 5-port switch
- **Compute:** Main Proxmox VE Server (pve 9.2.3)
- **Backup:** Dedicated Proxmox Backup Server (192.168.10.9)

The infrastructure is segmented into distinct layers managed via automated pipelines:
- **Provisioning Layer:** Proxmox VE managed via Terraform providers to spin up LXC containers dynamically.
- **Configuration Layer:** Ansible playbooks handling base OS hardening, package installations, and Docker daemon setups.
- **Application Layer:** Isolated Docker Compose deployments grouped logically by service types (e.g., Media/Arr suite, Frontend tools).

## Deployed Services
### Management Services
- **Devops (192.168.10.11):** IaC repository, Terraform + Ansible control node

### Network Services
- **Blocky (192.168.10.3):** DNS resolver and ad-blocker, API/DoH/metrics on port 4000
- **Caddy (192.168.10.4):** reverse proxy for every `<host>.<zone>` in the service catalog (ports 80/443, config in `docker-compose/network-services/caddy`; the zone is `vault_domainname_hs`)
- **Tailscale (192.168.10.5):** Tailscale mesh VPN node
- **Cloudflare (192.168.10.6):** Cloudflare Tunnel (Handles external exposure for internal services like Navidrome)

### Monitoring Services
- **Monitor (192.168.10.10):** Prometheus (9090), Grafana (3000), Glance dashboard (8080)
  - Glance is the single entry point for the lab: availability, bookmarks, metrics, releases, the GPU panel and the LocalLLaMA feeds. See [`docs/dashboard.md`](docs/dashboard.md).

### Media Services
- **Arrsuite (192.168.10.20):** qBittorrent (8080), Radarr (7878), Sonarr (8989), Prowlarr (9696), Bazarr (6767), Seerr (5055), Flaresolverr (8191), Slskd (5030)
- **Frontend (192.168.10.21):** Navidrome (4533), Jellyfin (8096), Komga (25600), epub-fetcher (URL to EPUB on a timer, no port)
- **Immich (192.168.10.22):** Immich (2283)

### Productivity Services
- **Vaultwarden (192.168.10.23):** Vaultwarden (8000)
- **Radicale (192.168.10.24):** Radicale (5232)
- **Quantum Filebrowser (192.168.10.25):** Filebrowser (80), Syncthing (8384)
- **AI-Stack (192.168.10.26):** llama.cpp server in router mode (8080), Bifrost (4000), SearXNG (8081), GPU control panel (8099)

---

## Technical Pipeline (Implementation Workflow)

### Service catalog
`ansible/inventories/group_vars/all/services.yml` declares every published web service once (subdomain, host, port, title, icon, dashboard group, availability path, upstream release), and `service_ports` in the same file is the one place the LAN ports live: the host address comes from `hosts.ini`, never from the catalog. Both the Caddy route table and the Glance dashboard are rendered from it, so adding a service is a one-file change.

### 1. Infrastructure Provisioning (Terraform)

Provisioned from `terraform/proxmox` on the control node:

```sh
cd terraform/proxmox
cp terraform.tfvars.example terraform.tfvars   # fill it in; it is gitignored
terraform init
terraform plan
terraform apply
```

The state file stays next to the configuration and is not committed: keep a
backup of it, or every `plan` starts from an empty lab. The provider version is
pinned by `.terraform.lock.hcl`, which is committed.

- **Network Services:** Core DNS, reverse proxies, and networking routing.
- **Media & Arr Suite:** High-throughput storage connections for automated media management.
- **Productivity:** Day to Day tools.
- **Monitoring & Observability:** Isolated instances dedicated to system metrics collection.

### 2. Configuration Management (Ansible)
Once the underlying infrastructure is provisioned, Ansible connects to the newly created hosts to bring them to their desired state without manual intervention. Responsibilities include:
- Establishing secure SSH configurations and user management.
- Installing the Docker runtime engine and dependencies.
- Injecting required environment variables and setting up system mount points.
- Orchestrating the execution of local Docker Compose stacks.

### 3. Checking a change before it lands

CI runs the hostless checks on every push (`.github/workflows/ci.yml`):

```sh
cd ansible
ansible-lint                          # profile min, from ansible/.ansible-lint
ansible-playbook --syntax-check playbooks/site.yml
cd ..
terraform fmt -check -recursive terraform
```

The two that talk to the hosts are for the operator: they need the vault
password (`ansible/.vault_pass`) and SSH reachability.

```sh
cd ansible
ansible-playbook playbooks/site.yml --check     # what a real run would change
ansible-playbook playbooks/verify.yml           # what is actually running now
```

`--check` answers whether the branch changes anything: `changed=0` everywhere
means the hosts already do what the branch says, and anything else is exactly the
diff the next real run applies. `verify.yml` asks the opposite question —
containers up, endpoints answering, the port map and the compose files agreeing —
and is the one to run afterwards.
---

