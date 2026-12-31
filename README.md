# IT Infra Lab

**Building, Deploying, Managing, Monitoring & Automating IT Infrastructure**

## About This Project

IT Infra Lab is a hands-on System Administration and Infrastructure Engineering portfolio. The lab uses a segmented VirtualBox environment to practise building, operating, securing, monitoring, backing up, and automating a small but realistic IT infrastructure.

The project is designed around practical competence: build the environment, verify that it works, complete the infrastructure, then revisit each component to understand and master the concepts and troubleshooting methods.

## Project Blueprint

The official lab design is a **Segmented VirtualBox Homelab** hosted on a Windows 11 laptop.

### Planned virtual machines

| VM | Role | Operating system | Planned RAM |
|---|---|---|---:|
| VM1 | Firewall and inter-network routing | OPNsense | 1.5 GB |
| VM2 | Application and Docker host | Ubuntu Server | 3 GB |
| VM3 | Database server | Ubuntu Server | 1.5 GB |
| VM4 | Monitoring and backup server | Ubuntu Server | 2 GB |
| VM5 | Optional Active Directory server (on demand) | Windows Server | 3 GB |

The four always-on/core VMs have a combined planned allocation of approximately **8 GB RAM**. VM5 is optional and should only be started when practising directory services and domain integration. Actual resource use will be checked during deployment and adjusted if required.

### Network segmentation

The lab separates infrastructure into these networks:

| Network | Subnet | Purpose |
|---|---|---|
| MGMT | 192.168.10.0/24 | Infrastructure management |
| APP | 192.168.30.0/24 | Application and service workloads |
| DB | 192.168.40.0/24 | Database workloads |
| Host-only management | To be confirmed during implementation | Host-to-lab administration path |

OPNsense is the planned gateway/firewall between the segmented networks. Inter-network access should be allowed only where required. Exact interface assignments, host-only addressing, and per-VM addresses will be recorded in the network plan during implementation rather than guessed in advance.

## Technology Stack

| Category | Tools / technologies |
|---|---|
| Virtualization | Oracle VirtualBox |
| Firewall and routing | OPNsense |
| Server OS | Ubuntu Server |
| Optional directory services | Windows Server, Active Directory Domain Services, DNS |
| Networking | TCP/IP, subnetting, routing, VLAN/network segmentation concepts, OpenSSH, Wireshark |
| Containers | Docker Engine, Docker Compose |
| Application services | Nginx Proxy Manager, Redis |
| Database | PostgreSQL |
| Monitoring and availability | Uptime Kuma, Prometheus, Grafana, Node Exporter |
| Backup and recovery | PostgreSQL logical dumps, Restic, rsync, dedicated backup storage, restore testing |
| Security | OPNsense firewall rules, UFW, SSH hardening, least privilege, Fail2ban |
| Scripting | Bash first, then PowerShell |
| Configuration management | Ansible |
| Infrastructure as Code | Terraform |
| Version control and portfolio | Git, GitHub |

Tools will be introduced in stages. Kubernetes is outside the current core scope; it can be considered later after the container and infrastructure foundations are solid.

## Learning Roadmap

The repository is organized into 15 learning modules:

1. Infrastructure architecture
2. Networking
3. Linux administration
4. Server management
5. Storage management
6. Patching and updates
7. Virtualization
8. Docker and containerization
9. Backup and disaster recovery
10. Monitoring and logging
11. Security
12. Automation
13. Cloud fundamentals
14. Troubleshooting
15. Technical documentation and portfolio evidence

Ansible and Terraform are required parts of the roadmap. The intended sequence is to build Bash and PowerShell foundations first, introduce Ansible for configuration management and server automation, then learn Terraform for infrastructure provisioning and Infrastructure as Code after virtualization, networking, storage, and cloud fundamentals.

## Learning Method

The agreed workflow is:

**Build → Verify → Complete → Understand → Master**

- **Build:** Follow guided steps to assemble the working environment efficiently.
- **Verify:** Run short checks at each milestone and capture evidence.
- **Complete:** Finish the end-to-end lab before going deep into theory.
- **Understand:** Revisit each component to learn its concepts, commands, configuration, and design decisions.
- **Master:** Practise troubleshooting, recovery, security, automation, and explain the work clearly.

During build sessions, documentation should capture the purpose, steps, commands, verification result, and important issues without slowing down the build with lengthy theory.

## Backup and Recovery Principles

The planned backup scope includes PostgreSQL logical backups, important application data and persistent Docker volumes, dedicated backup storage, automated schedules, retention, and periodic restore tests. A backup is not considered verified until a restore has been tested.

## Repository Structure

The 15 module directories are numbered to keep the learning sequence clear. Each module will contain practical lab notes, commands, verification results, troubleshooting records, and evidence as the work progresses.

Existing Linux learning records are preserved:
- `03-linux-administration/day-01-infrastructure-inspection/README.md`
- `03-linux-administration/day-02-linux-fundamentals/README.md`

## Current Status

- [x] Repository created and connected to the GitHub workflow
- [x] Day 01 — Ubuntu Server Infrastructure Inspection
- [x] Day 02 — Linux Fundamentals
- [x] Segmented VirtualBox Homelab selected as the official lab blueprint
- [x] Repository structure and architecture documentation
- [ ] Deploy and verify the segmented virtual network
- [ ] Deploy core server VMs and services
- [ ] Configure monitoring, backup, and restore testing
- [ ] Apply security hardening
- [ ] Implement Bash/PowerShell and Ansible automation
- [ ] Introduce Terraform and cloud fundamentals

See [15-documentation/progress-tracker.md](15-documentation/progress-tracker.md) for the detailed project checklist.

---

*This repository is continuously updated with hands-on work, verified configurations, troubleshooting notes, and portfolio evidence.*
