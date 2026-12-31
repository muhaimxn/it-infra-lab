# Virtual Machine Allocation

## Host platform
- Host OS: Windows 11
- Hypervisor: Oracle VirtualBox
- Available laptop resources are shared with the host OS; monitor actual memory pressure during deployment.
- Core VM memory target: approximately 8 GB total.

## Planned VMs

| VM | Role | OS | Planned RAM | Lifecycle |
|---|---|---|---:|---|
| VM1 | Firewall / router | OPNsense | 1.5 GB | Core |
| VM2 | Application + Docker host | Ubuntu Server | 3 GB | Core |
| VM3 | PostgreSQL database | Ubuntu Server | 1.5 GB | Core |
| VM4 | Monitoring + backup | Ubuntu Server | 2 GB | Core |
| VM5 | Active Directory / DNS | Windows Server | 3 GB | Optional, on-demand |

## Service allocation

### VM1 — OPNsense
- Firewall policy between MGMT, APP, and DB.
- Routing between approved lab networks.
- Network services as selected during implementation.

### VM2 — Ubuntu App + Docker
- Docker Engine and Docker Compose.
- Nginx Proxy Manager.
- Redis.
- Application containers and their persistent data.

### VM3 — Ubuntu PostgreSQL
- PostgreSQL database service.
- Database users, roles, permissions, and logical backup practice.
- Keep database workload separate from the application host.

### VM4 — Ubuntu Monitoring + Backup
- Uptime Kuma.
- Prometheus.
- Grafana.
- Node Exporter.
- Automated backup jobs, dedicated backup storage, retention, and restore testing.

### VM5 — Windows Server (optional)
- Active Directory Domain Services.
- DNS and domain integration exercises.
- Start only when practising domain services; it is not part of the always-on core allocation.

## Resource and disk notes
RAM figures are planning targets, not guarantees. Confirm actual VirtualBox requirements and guest memory use as services are deployed. Disk sizes and backup capacity will be decided from observed storage availability and workload needs; no fixed disk allocation is assumed here.

## Build verification
For each VM, record:
- Actual CPU, RAM, and virtual disk allocation.
- Network adapters and attached VirtualBox networks.
- Guest OS version and hostname.
- IP configuration and reachability.
- Service health and resource usage.
