# the-ansible-attic

Configuration management for my homelab and VPS fleet.

## Layout

| Path | Purpose |
|---|---|
| `ansible.cfg` | Defaults (inventory path, host key checking) |
| `inventory.ini` | Hosts, grouped (`vps`) |
| `group_vars/vps.yml` | Connection settings for the `vps` group |
| `harden.yml` | Preflight checks (patching and SSH hardening to follow) |

## Requirements

- Ansible installed on the control node (my laptop)
- SSH key access to each host as `sakora`
- Passwordless sudo for `sakora` on each host (set up manually, once per host)

## Usage

Run from the repo root:

    ansible-playbook harden.yml

The current playbook only runs read-only checks (SSH reachability, login, sudo) and changes nothing.

## Roadmap

- [ ] Extra preflight checks (disk space, dpkg lock, Docker restart policies)
- [ ] Patching play with reboot only when required
- [ ] SSH hardening (key-only auth, no root login)
- [ ] Firewall rules as code
- [ ] `ansible-lint` in GitHub Actions
- [ ] On-prem Proxmox hosts