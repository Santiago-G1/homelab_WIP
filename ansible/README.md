# Ansible

Configuration management for the LXC containers provisioned by `terraform/`.
Docker Compose projects from `docker-compose/` are deployed to `/opt/docker/<stack>`.

Requires ansible-core >= 2.19 (`callback_result_format` in `ansible.cfg`) and the
collections from `requirements.yml`.

## Layout

| Path | Purpose |
| --- | --- |
| `inventories/hosts.ini` | Hosts grouped by role; `docker_hosts` run Compose stacks. |
| `inventories/group_vars/all/main.yml` | Shared settings (timezone, packages, paths). |
| `inventories/group_vars/all/vault.yml` | Vault-encrypted secrets rendered into each stack `.env`. |
| `inventories/host_vars/<host>.yml` | Stacks deployed on that container, with their env and data dirs. |
| `inventories/host_vars/llm/models.yml` | The only file to edit to change which local models are served. |
| `roles/common` | Timezone, base packages, admin SSH keys, sshd hardening. |
| `roles/docker` | Docker Engine from the official Debian repository. |
| `roles/stacks` | Syncs a Compose project, renders `.env`, creates data dirs, brings it up. |
| `roles/node_exporter` | Prometheus node exporter as a systemd service (binary release). |
| `playbooks/bootstrap.yml` | Installs Python on freshly created containers. |
| `playbooks/site.yml` | Base configuration, Docker and every declared stack. |
| `playbooks/llm-models.yml` | Local llama.cpp model changes, without recompiling. |
| `playbooks/verify.yml` | End-to-end check: running containers and HTTP endpoints. |
| `scripts/check-inventory.py` | Catalogue and terraform/inventory invariants; runs before every play and in CI. |
| `scripts/drift.sh` | Read-only: lists what a deploy would change on the live hosts. |

## Prerequisites

1. **SSH access.** `terraform/modules/lxc` authorizes the control node's own
   public key on every container it creates (`admin_public_key_path`, by default
   `/root/.ssh/id_ed25519.pub` on the machine running Terraform), so a fresh
   container is reachable by Ansible without any manual step. The provider marks
   `initialization.user_account.keys` as ForceNew, so the module seeds it only at
   creation time and ignores later changes; on running containers the key list is
   managed by `admin_authorized_keys` in `group_vars/all/main.yml`.

   Containers created before that key existed (or by a machine that has no such
   key) still need the one-off bootstrap from the Proxmox host:

   ```bash
   pct exec <vmid> -- bash -c "mkdir -p /root/.ssh && echo '<devops pubkey>' >> /root/.ssh/authorized_keys"
   ```

   The GPU control panel on the AI host also needs the *private* key (it drives
   `nvidia-smi` on the PVE node and the other consumers of the card over SSH)
   and the host keys, because it connects non-interactively. Scan them instead
   of copying a `known_hosts` that may still hold a recreated container's old
   key:

   ```bash
   pct push 126 /root/.ssh/id_ed25519 /root/.ssh/id_ed25519 --perms 600
   pct exec 126 -- bash -c "ssh-keyscan -t ed25519 \
     192.168.10.2 192.168.10.21 192.168.10.22 >> /root/.ssh/known_hosts"
   ```

2. **Tank permissions.** Bind mounts under `/tank` are shared with the containers
   through POSIX ACLs keyed by the *mapped* uid: an unprivileged container maps
   uid `N` to host uid `100000 + N`. Examples:

   ```bash
   install -d -o 110000 -g 110000 -m 0775 /tank/obsidian/mori  # a missing bind source stops the CT
   setfacl -m u:101000:rwx -m d:u:101000:rwx /tank/obsidian      # uid 1000 inside
   setfacl -m u:110000:rwx -m d:u:110000:rwx /tank/obsidian/mori # uid 10000 inside
   setfacl -m u:100999:rwx -m d:u:100999:rwx /tank/immich        # uid 999 inside
   ```

3. **Vault password** in `ansible/.vault_pass` (gitignored). Without it the
   secrets in `vault.yml` cannot be decrypted.

4. **rsync on the control node** (the `synchronize` module pushes the Compose
   projects with it).

5. **PVE firewall.** Containers with `firewall=1` (devops) only accept traffic
   from the `admindevices` ipset, so the monitoring container is listed there to
   let Prometheus scrape it:

   ```
   [IPSET admindevices]
   192.168.10.10 # monitoring (Prometheus scrapes the rest)
   ```

## Usage

```bash
cd ansible
ansible-playbook playbooks/bootstrap.yml   # only for fresh containers
ansible-playbook playbooks/site.yml        # base + Docker + stacks
ansible-playbook playbooks/verify.yml      # end-to-end verification
```

Limit a run with `--limit <host>` and preview with `--check --diff`.

## Before a deploy, and drift

`scripts/check-inventory.py` fails on the mistakes Ansible resolves silently: a
second `agent: true` model, two models claiming the same profile, an agent whose
`model_profile` does not exist, or a container whose IP differs between
`terraform/proxmox` and `hosts.ini`. Every play imports it, and CI runs it.

The live hosts drift when a file is edited by hand instead of through the role.
`scripts/drift.sh` runs `stacks.yml --check` and prints the tasks that would
change; no `--diff`, because the rendered `.env` files carry vault values. It
exits 1 on drift, so a timer can report it:

```bash
scripts/drift.sh && echo clean
```

## Adding a local model

Models are declared once in `inventories/host_vars/llm/models.yml`; Bifrost's
model list, the router presets and the agents' model are all derived from it. Add
the `.gguf` to the AI host's models directory, add its name to that file, then:

```bash
ansible-playbook playbooks/llm-models.yml   # no rebuild
```

A full `site.yml --limit llm` is only for a new llama.cpp/CUDA version or changed
build flags, and it can trigger a long compile. Full guide, including the shared
P100 and the agent's model: `docs/llm-models.md`.

## Secrets

Secrets live encrypted in `inventories/group_vars/all/vault.yml` and are rendered
into each stack `.env` at deploy time, so no plaintext secret is committed:

```bash
ansible-vault edit inventories/group_vars/all/vault.yml
```

## Monitoring

- Every container runs `node_exporter` (role `node_exporter`); the scrape targets
  are derived from the inventory (`node_exporter_hosts`).
- `host_vars/monitoring.yml` declares the jobs (node exporter, Blocky's DNS
  metrics on its API port, Prometheus itself) and the Prometheus and Grafana
  stacks.
- `prometheus/rules/homelab.yml` holds three alert rules (host down, low disk,
  high memory). Grafana is provisioned with the Prometheus datasource and the
  `Homelab overview` dashboard, both versioned in the repo.

Alerts are evaluated by Prometheus and shown in Prometheus and Grafana, and
Alertmanager relays them to Telegram: the bot token and the chat id live in the
vault (`vault_alertmanager_telegram_bot_token`, `vault_agent_telegram_user_id`).

Certificates are issued by Let's Encrypt through the Cloudflare DNS-01 challenge
(the token lives in the vault as `vault_cloudflare_api_token`), including the
`*.<vault_domainname_hs>` wildcard, so there is nothing to install on client
devices and a new catalog entry needs no certificate work.

The Grafana admin password is the image default (`admin`/`admin`) until the first
login changes it.
