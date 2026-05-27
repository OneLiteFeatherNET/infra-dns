# Semaphore Project Setup: olf-dns

## 1. Key Store (once, org-wide)

**Semaphore → Key Store → New Key**

| Name                 | Type    | Content                                          |
|----------------------|---------|--------------------------------------------------|
| `olf-ansible-deploy` | SSH Key | Content of `~/.ssh/id_ed25519_semaphore_ansible` |

---

## 2. Environment `olf-proxmox` (shared across all olf-* projects)

**Semaphore → Key Store → New Key → Type: None**

Name: `olf-proxmox`, Content (YAML):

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
proxmox_ssh_pass: "REPLACE"
```

## 3. Environment `olf-dns` (DNS-specific variables)

**Semaphore → Key Store → New Key → Type: None**

Name: `olf-dns`, Content (YAML):

```yaml
# IP addresses for DNS zone generation
dns_host_ip: REPLACE_WITH_DNS_VM_IP
semaphore_host_ip: REPLACE_WITH_SEMAPHORE_IP
proxmox_host_ip: REPLACE_WITH_PROXMOX_IP

# VM provisioning
vm_ip_cidr: REPLACE_WITH_DNS_VM_IP/CIDR

# opkssh - Entra ID Security Group Object ID for DNS admins
opkssh_admin_group_object_id: REPLACE_WITH_GROUP_OBJECT_ID
```

---

## 4. Project: `olf-dns`

**Semaphore → Projects → New Project**: Name `olf-dns`

### Repository
| Field   | Value                                                  |
|---------|--------------------------------------------------------|
| Name    | `infra-dns`                                            |
| URL     | `git@github.com:OneLiteFeatherNET/infra-dns.git`       |
| Branch  | `main`                                                 |
| SSH Key | `olf-ansible-deploy`                                   |

### Inventory
| Field     | Value                 |
|-----------|-----------------------|
| Name      | `olf-dns-hosts`       |
| Type      | File                  |
| Path      | `inventory/hosts.yml` |
| SSH Key   | `olf-ansible-deploy`  |

### Task Templates

| Name               | Playbook                              | Environment              | When                     |
|--------------------|---------------------------------------|--------------------------|--------------------------|
| `provision-dns-vm` | `playbooks/10-provision-dns-vm.yml`   | olf-proxmox + olf-dns    | Initial VM provisioning  |
| `install-knot-dns` | `playbooks/20-install-knot-dns.yml`   | olf-proxmox + olf-dns    | Update Knot DNS config   |
| `deploy-dns`       | `playbooks/site.yml`                  | olf-proxmox + olf-dns    | Full deployment          |

All templates: Repository `infra-dns`, SSH Key `olf-ansible-deploy`.
