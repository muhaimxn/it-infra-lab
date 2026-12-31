# 01 — Infrastructure Architecture

## Purpose
Define the lab's overall design before deploying services. The official design is the Segmented VirtualBox Homelab hosted on the Windows 11 laptop.

## Architecture principles
- Use OPNsense as the central firewall and router between the lab networks.
- Separate management, application, and database traffic.
- Keep the database workload separate from the application/container host.
- Centralize monitoring and backup services on a dedicated Ubuntu Server VM.
- Use least-privilege firewall rules and SSH access.
- Make the optional Windows Server VM on-demand to conserve laptop resources.
- Document actual addresses and interface mappings after deployment; do not assume unverified values.

## Core virtual machines
See [VM allocation](vm-allocation.md).

## Network design
See [Network topology](topology.md) and [IP plan](ip-plan.md).

## Service placement
- **VM1 — OPNsense:** firewall, routing, and inter-network policy.
- **VM2 — Ubuntu App + Docker:** Docker Engine/Compose, Nginx Proxy Manager, Redis, and application workloads.
- **VM3 — Ubuntu PostgreSQL:** dedicated PostgreSQL database service.
- **VM4 — Ubuntu Monitoring + Backup:** Uptime Kuma, Prometheus, Grafana, Node Exporter, and backup jobs/storage.
- **VM5 — Windows Server (optional):** Active Directory Domain Services and DNS for domain join and directory integration exercises.

## Deployment workflow
Build → Verify → Complete → Understand → Master.

The initial phase prioritizes a working end-to-end lab with short verification checkpoints. Detailed theory and deeper troubleshooting follow once the environment is complete.

## Operational requirements
- Record actual VM settings and network interface mappings.
- Restrict traffic between APP and DB to explicitly required ports.
- Keep management access separate from normal workload traffic.
- Back up PostgreSQL, application data, and persistent volumes.
- Automate backups, define retention, and perform restore tests.
- Capture monitoring dashboards and troubleshooting evidence.
- Do not treat a successful backup job as proof of recoverability until restore is tested.
