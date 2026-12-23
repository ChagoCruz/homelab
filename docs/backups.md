# Backup and Disaster Recovery

## Overview

Ed hosts the production LifeTracker and Bills Portal applications and their PostgreSQL databases. Critical application data is backed up to a dedicated internal HDD and replicated to Rolf for secondary storage.

The system is designed to provide recovery from production disk failure, accidental data loss, and individual machine failure.

## Architecture

```mermaid
flowchart TD
    A["Ed - Production NVMe"]
    B["Ed - 1 TB Backup HDD"]
    C["Rolf - 1 TB Backup HDD"]

    A -->|"pg_dump / tar"| B
    B -->|"Tailscale / SSH / rsync"| C
    C --> D["Integrity verification and retention"]
```

## Storage

| Host | Drive Label | Mount Point | Retention |
|---|---|---|---|
| Ed | EdBackups | `/srv/backups` | 30 days |
| Rolf | RolfBackups | `/srv/backups` | 90 days |

Both backup drives use ext4 and are mounted persistently using filesystem UUIDs.

Backup scripts verify that the expected filesystem is mounted before writing data.

## Directory Structure

### Ed

```text
/srv/backups/
├── postgres/
│   ├── lifetracker/
│   ├── billing_portal/
│   ├── globals/
│   └── legacy/
├── applications/
│   ├── lifetracker/
│   └── bills_portal/
└── configuration/
```

### Rolf

```text
/srv/backups/ed/
├── postgres/
│   ├── lifetracker/
│   ├── billing_portal/
│   ├── globals/
│   └── legacy/
├── applications/
│   ├── lifetracker/
│   └── bills_portal/
└── configuration/
```

## Backup Inventory

| Component | Backup Method | Format |
|---|---|---|
| LifeTracker database | pg_dump | Custom PostgreSQL dump |
| Bills Portal database | pg_dump | Custom PostgreSQL dump |
| PostgreSQL global roles | pg_dumpall | SQL |
| LifeTracker static assets | tar | tar.gz |
| Bills Portal uploads | tar | tar.gz |
| Application configurations | tar | tar.gz |

Each newly generated backup has an accompanying SHA-256 checksum file.

Historical PostgreSQL backups are preserved separately from the automated retention process.

## Automation

All scheduled jobs are executed using cron.

| Time | Host | Operation |
|---|---|---|
| 00:01 | Ed | LifeTracker weather ingestion |
| 00:30 | Ed | PostgreSQL backup and replication |
| 00:40 | Ed | Application backup and replication |
| 01:00 | Rolf | PostgreSQL verification and retention |
| 01:15 | Rolf | Application verification and retention |

Replication runs only after successful completion of the corresponding local backup.

## Backup Scripts

Application-specific backup scripts are maintained in the LifeTracker repository under `ops/backups/`.

| Script | Purpose |
|---|---|
| `backup_postgres.sh` | Database and global role backups |
| `replicate_postgres.sh` | PostgreSQL replication to Rolf |
| `backup_applications.sh` | Application assets and configuration backups |
| `replicate_applications.sh` | Application archive replication to Rolf |

Receiver and maintenance scripts are installed on Rolf under `/usr/local/bin/`.

| Script | Purpose |
|---|---|
| `ed-backup-receiver` | Restricted PostgreSQL backup receiver |
| `ed-app-backup-receiver` | Restricted application backup receiver |
| `ed-backup-maintenance` | PostgreSQL verification and retention |
| `ed-app-backup-maintenance` | Application verification and retention |

## Security and Integrity

- Dedicated SSH keys for automated backup replication.
- Restricted rsync receivers using forced SSH commands.
- Backup replication prohibits deletion and overwriting of existing files.
- Private backup directory and file permissions.
- SHA-256 checksum verification.
- Backup disk UUID and mount point validation.
- File locking to prevent overlapping backup operations.
- Backup freshness checks.
- Minimum retention of seven verified backups per category on Rolf.
- Automated backup directories are kept outside ordinary Samba shares.

## Recovery Testing

Initial disaster recovery testing was completed on December 22, 2026.

### PostgreSQL Recovery

Backups were retrieved from Rolf and restored into an isolated PostgreSQL 16 Docker container with no external network access.

| Test | Result |
|---|---|
| LifeTracker database restoration | Passed |
| Bills Portal database restoration | Passed |
| PostgreSQL role restoration | Passed |
| All 25 application table row counts | Matched production |
| Bills Portal balance view | Passed |

### Application File Recovery

Application archives were retrieved from Rolf and extracted into an isolated recovery directory.

| Component | Recovered Files | Result |
|---|---:|---|
| LifeTracker static assets | 130 | Matched production |
| Bills Portal attachments | 9 | Matched production |
| Application configuration | 10 | Matched production |
| Total | 149 | Passed |

Production applications were not interrupted during recovery testing.

## Recovery Overview

In the event of production storage failure:

1. Prepare a replacement Linux host with Docker and Docker Compose.
2. Clone the LifeTracker and Bills Portal repositories.
3. Retrieve the required backups from Ed or Rolf.
4. Verify the backup checksums.
5. Restore the application environment and deployment configuration.
6. Restore PostgreSQL roles and databases using the appropriate PostgreSQL tools.
7. Restore application assets and uploaded attachments.
8. Verify filesystem ownership and permissions.
9. Start the application containers.
10. Validate application functionality and data integrity.

Custom-format PostgreSQL dumps must be restored using pg_restore rather than directly through psql.

## Known Limitations

- Backups are not encrypted at rest.
- Both backup hosts are located at the same physical site.
- Backup storage is not fully immutable.
- Automatic failure notifications are not configured.
- Database and application file backups are separate snapshots.
- Full application redeployment and retention expiration have not yet been tested.
- Initial scheduled overnight execution is pending verification.

## Future Improvements

- Offsite or offline backup storage
- Backup encryption
- Centralized monitoring and failure notifications
- Periodic disaster recovery exercises
- Version-controlled infrastructure provisioning
