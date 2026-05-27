# Semaphore Project Setup: olf-dns

## 1. Key Store (once, org-wide)

**Semaphore → Key Store → New Key**

| Name                 | Type    | Content                                          |
|----------------------|---------|--------------------------------------------------|
| `olf-ansible-deploy` | SSH Key | Content of `~/.ssh/id_ed25519_semaphore_ansible` |

---

## 2. Environment `olf-proxmox` (shared across all olf-* projects)

**Semaphore → Key Store → New Key → Type: None**, Name: `olf-proxmox`

```yaml
pve_api_host: REPLACE_WITH_PROXMOX_IP
pve_api_user: ansible@pam
pve_api_token_id: ansible
pve_api_token_secret: "REPLACE"
pve_node: REPLACE_WITH_NODE_NAME
pve_pool: onelite.feather
pve_storage: REPLACE_WITH_STORAGE_NAME
pve_bridge: REPLACE_WITH_BRIDGE_NAME
pve_backup_storage: REPLACE_WITH_PBS_STORAGE
pve_backup_schedule: "0 2 * * *"
pve_backup_retention: "keep-daily=7,keep-weekly=4,keep-monthly=2"
vm_gateway: REPLACE_WITH_GATEWAY_IP
vm_dns_servers: "REPLACE_WITH_DNS_IP"
vm_searchdomain: onelite.feather
vm_user: themeinerlp
vm_ssh_pubkey_file: ~/.ssh/id_ed25519_semaphore_ansible.pub
proxmox_ssh_pass: "REPLACE"
```

## 3. Environment `olf-dns`

**Semaphore → Key Store → New Key → Type: None**, Name: `olf-dns`

```yaml
# IP addresses for DNS zone generation and Ansible connectivity
proxmox_host_ip: REPLACE_WITH_PROXMOX_IP
semaphore_host_ip: REPLACE_WITH_SEMAPHORE_IP

# dns01 - authoritative Knot DNS
dns_host_ip: REPLACE_WITH_DNS01_IP
dns_ip_cidr: REPLACE_WITH_DNS01_IP/CIDR   # e.g. 10.0.0.10/24

# resolver01 - Knot Resolver (recursive)
resolver_host_ip: REPLACE_WITH_RESOLVER01_IP
resolver_ip_cidr: REPLACE_WITH_RESOLVER01_IP/CIDR   # e.g. 10.0.0.11/24

# opkssh - Entra ID Security Group Object ID for DNS admins
opkssh_admin_group_object_id: REPLACE_WITH_GROUP_OBJECT_ID
```

---

## 4. Project: `olf-dns`

**Semaphore → Projects → New Project**, Name: `olf-dns`

### Repository

| Field   | Value                                                  |
|---------|--------------------------------------------------------|
| Name    | `infra-dns`                                            |
| URL     | `https://github.com/OneLiteFeatherNET/infra-dns.git`   |
| Branch  | `main`                                                 |
| SSH Key | `olf-ansible-deploy`                                   |

### Inventory

| Field   | Value                 |
|---------|-----------------------|
| Name    | `olf-dns-hosts`       |
| Type    | File                  |
| Path    | `inventory/hosts.yml` |
| SSH Key | `olf-ansible-deploy`  |

### Task Templates

| Name                    | Playbook                                | Environments          | When                        |
|-------------------------|-----------------------------------------|-----------------------|-----------------------------|
| `provision-dns-vm`      | `playbooks/10-provision-dns-vm.yml`     | olf-proxmox + olf-dns | Initial dns01 provisioning  |
| `provision-resolver-vm` | `playbooks/11-provision-resolver-vm.yml`| olf-proxmox + olf-dns | Initial resolver01 provision|
| `install-knot-dns`      | `playbooks/20-install-knot-dns.yml`     | olf-proxmox + olf-dns | Update Knot DNS config       |
| `install-knot-resolver` | `playbooks/25-install-knot-resolver.yml`| olf-proxmox + olf-dns | Update Knot Resolver config  |
| `deploy-dns`            | `playbooks/site.yml`                    | olf-proxmox + olf-dns | Full deployment (all VMs)   |

All templates: Repository `infra-dns`, Inventory `olf-dns-hosts`, SSH Key `olf-ansible-deploy`.
