# 09 — Backup and Disaster Recovery

## Scope
Protect PostgreSQL databases, application data, and persistent container volumes.

## Planned approach
- PostgreSQL logical dumps.
- Backups of required application data and Docker volumes.
- Dedicated backup storage on the Monitoring + Backup VM4.
- Automated backup scheduling.
- Retention policy and backup job logging.
- Periodic restore tests.

## Practical outcomes
- Define what is backed up, where it is stored, and how often.
- Verify backup file integrity and job results.
- Restore a database and selected application data into a test/recovery target.
- Record recovery steps and observed recovery results.

A backup is not considered validated until a restore test succeeds.
