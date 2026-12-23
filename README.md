# Homelab

May I introduce you to Ed, Edd, Eddy, and Rolf — four machines, each with their own personality and responsibilities, working together to keep my digital cul-de-sac running.

- **Ed — The Muscle:** An HP Z4 G4 workstation responsible for the heavy lifting, application hosting, databases, and AI workloads.
- **Edd (Double D) — The Brains:** An HP ProDesk Mini that keeps services organized and running, including my self-hosted media infrastructure.
- **Eddy — The Schemer:** A repurposed HP ProDesk Mini running Proxmox, where I experiment with virtualization, cybersecurity, and questionable technical ideas.
- **Rolf — The Keeper of the Shed:** A Raspberry Pi-powered NAS responsible for storing and sharing data. Everything has its place in Rolf's shed.

Together, they form my personal homelab — an ever-evolving environment for self-hosting, software development, infrastructure automation, and cybersecurity experimentation.

This repository documents their configurations, architecture, operations, and ongoing adventures.


## Infrastructure

| Host | Hardware | Role |
|---|---|---|
| Ed | HP Z4 G4 | Compute and application server |
| Edd | HP ProDesk 600 G4 Mini | Media server |
| Eddy | HP ProDesk 600 G4 Mini  | Virtualization and security lab |
| Rolf | Raspberry Pi | Network-attached storage |

## Services

- LifeTracker — Personal data tracking and analytics
- Bills Portal — Household expense and payment management
- Jellyfin — Self-hosted media streaming
- slskd — Media sharing
- PostgreSQL — Database infrastructure
- Proxmox VE — Virtualization
- Tailscale — Secure remote access
- NAS — Centralized network storage

## Backup and Disaster Recovery

Critical application data is backed up nightly from Ed to a dedicated internal backup drive and replicated to Rolf over Tailscale using restricted SSH keys and rsync.

The backup infrastructure includes:

- PostgreSQL database dumps and global role definitions
- LifeTracker-generated assets and life fingerprints
- Bills Portal uploaded attachments
- Application environment and deployment configurations
- SHA-256 integrity verification
- Backup freshness and retention checks
- Mount point and disk UUID validation
- Automated nightly scheduling through cron

| Backup Location | Storage | Retention |
|---|---|---|
| Ed | Dedicated 1 TB internal HDD | 30 days |
| Rolf | Dedicated 1 TB NAS backup HDD | 90 days |

Database and application file recovery procedures have been successfully tested using isolated recovery environments.

See [Backup and Disaster Recovery](docs/backups.md) for implementation details and recovery procedures.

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
- [x] Automate backups and recovery
- [ ] Implement centralized monitoring and logging
- [ ] Implement infrastructure provisioning with Ansible
- [ ] Establish an isolated cybersecurity lab environment

## Status

This homelab is an ongoing project focused on learning, experimentation, self-hosting, and infrastructure management.
