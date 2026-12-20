# Homelab

A personal self-hosted infrastructure environment for software development, cybersecurity experimentation, media hosting, data storage, and automation.

This repository serves as the central source of documentation, infrastructure configuration, and operational tooling for my homelab.

## Infrastructure

| Host | Hardware | Role |
|---|---|---|
| Ed | HP Z4 G4 | Compute and application server |
| Edd | HP ProDesk 600 G4 Mini | Media server |
| Eddy | HP ProDesk 600 G4 Mini | Virtualization and security lab |
| Rolf | Raspberry Pi | Network-attached storage |

## Services

- LifeTracker — Personal data tracking and analytics
- Bills Portal — Household expense and payment management
- Jellyfin — Self-hosted media streaming
- slskd — Music sharing
- PostgreSQL — Database infrastructure
- Proxmox VE — Virtualization
- Tailscale — Secure remote access
- NAS — Centralized network storage

## Technologies

- Linux
- Docker and Docker Compose
- Proxmox VE
- PostgreSQL
- Tailscale
- NFS
- Bash
- Python
- Git

## Repository Structure

- `hosts/` — Host-specific documentation and configurations
- `docs/` — Network, storage, and service documentation
- `scripts/` — Infrastructure automation and maintenance utilities

## Roadmap

- [ ] Document hardware and host configurations
- [ ] Create network topology diagram
- [ ] Document storage and network shares
- [ ] Centralize infrastructure configurations
- [ ] Automate backups and recovery
- [ ] Implement centralized monitoring and logging
- [ ] Implement infrastructure provisioning with Ansible
- [ ] Establish an isolated cybersecurity lab environment

## Status

This homelab is an ongoing project focused on learning, experimentation, self-hosting, and infrastructure management.
