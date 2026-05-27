# infra-dns

[![Ansible Lint](https://github.com/OneLiteFeatherNET/infra-dns/actions/workflows/lint.yml/badge.svg)](https://github.com/OneLiteFeatherNET/infra-dns/actions/workflows/lint.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Ansible playbooks for provisioning and configuring an authoritative [Knot DNS](https://www.knot-dns.cz/) server on Proxmox. Part of the OneLiteFeather infrastructure stack.

Orchestrated via [Semaphore](https://semaphoreui.com/) — see [`SEMAPHORE.md`](SEMAPHORE.md) for project setup.

## What this does

1. **Provisions** a Debian VM on Proxmox via Cloud-Init (`olf.infra.vm_provision`)
2. **Configures SSH** access via opkssh / Microsoft Entra ID (`olf.infra.opkssh`)
3. **Installs and configures** Knot DNS with forward and reverse zones

## Playbooks

| Playbook | Description |
|----------|-------------|
| `playbooks/10-provision-dns-vm.yml` | Create the DNS VM on Proxmox |
| `playbooks/20-install-knot-dns.yml` | Install Knot DNS and deploy zone config |
| `playbooks/site.yml` | Full end-to-end deployment |

## Requirements

- Ansible >= 2.15
- Access to a Proxmox host with a Debian Cloud-Init template
- Semaphore with `olf-proxmox` and `olf-dns` environments configured (see [`SEMAPHORE.md`](SEMAPHORE.md))

Install dependencies:

```bash
ansible-galaxy collection install -r requirements.yml
```

## Configuration

All sensitive values (IPs, credentials, Entra ID group IDs) are supplied via **Semaphore environments** — nothing is hard-coded in this repository. See [`SEMAPHORE.md`](SEMAPHORE.md) for the full variable reference.

The DNS zone content (A-records, CNAMEs) is driven by variables in `inventory/group_vars/dns/main.yml`.

## Roles

| Role | Source |
|------|--------|
| `olf.infra.vm_provision` | [infra-ansible-roles](https://github.com/OneLiteFeatherNET/infra-ansible-roles) |
| `olf.infra.opkssh` | [infra-ansible-roles](https://github.com/OneLiteFeatherNET/infra-ansible-roles) |
| `knot_dns` | local (`roles/knot_dns`) |

## License

[MIT](LICENSE) © OneLiteFeather
