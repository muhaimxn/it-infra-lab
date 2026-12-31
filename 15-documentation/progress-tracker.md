# IT Infra Lab — Progress Tracker

**Official blueprint:** Segmented VirtualBox Homelab  
**Learning workflow:** Build → Verify → Complete → Understand → Master  
**Last updated:** 31 December 2026

## Completed learning records
- [x] Day 01 — Ubuntu Server Infrastructure Inspection
- [x] Day 02 — Linux Fundamentals

## Project preparation
- [x] GitHub repository created: `muhaimxn/it-infra-lab`
- [x] Official segmented homelab blueprint agreed
- [x] Core VM roles and planned RAM allocation defined
- [x] MGMT, APP, and DB network ranges selected
- [x] Complete architecture and topology documentation
- [ ] Confirm VirtualBox host-only network and adapter mapping
- [ ] Confirm final IP assignment method and record actual addresses

## Infrastructure build
- [ ] Deploy OPNsense VM1
- [ ] Configure and verify MGMT network
- [ ] Configure and verify APP network
- [ ] Configure and verify DB network
- [ ] Deploy Ubuntu App + Docker VM2
- [ ] Deploy Ubuntu PostgreSQL VM3
- [ ] Deploy Ubuntu Monitoring + Backup VM4
- [ ] Verify required inter-network flows and firewall restrictions
- [ ] Optional: deploy Windows Server VM5 for AD DS/DNS exercises

## Services
- [ ] Docker Engine and Docker Compose
- [ ] Nginx Proxy Manager
- [ ] Redis
- [ ] PostgreSQL
- [ ] Uptime Kuma
- [ ] Prometheus
- [ ] Grafana
- [ ] Node Exporter

## Storage, backup, and recovery
- [ ] Plan and configure persistent application/database storage
- [ ] Configure dedicated backup storage
- [ ] Automate PostgreSQL logical backups
- [ ] Back up required application data and Docker volumes
- [ ] Define retention and backup logging
- [ ] Perform and document restore tests

## Security and operations
- [ ] SSH hardening and least-privilege accounts
- [ ] OPNsense firewall rules reviewed
- [ ] Linux host firewall and service exposure reviewed
- [ ] Patching routine documented
- [ ] Monitoring checks and dashboards verified
- [ ] Troubleshooting case studies documented

## Automation and cloud
- [ ] Bash fundamentals and practical scripts
- [ ] PowerShell fundamentals and practical scripts
- [ ] Ansible configuration management and automation
- [ ] Cloud fundamentals
- [ ] Terraform and Infrastructure as Code

## Learning method for each milestone
- [ ] Build the component
- [ ] Verify expected behaviour
- [ ] Complete the end-to-end workflow
- [ ] Revisit concepts, commands, and design decisions
- [ ] Practise troubleshooting and recovery
- [ ] Add evidence and update this tracker

## Notes
- The four core VM RAM targets total approximately 8 GB.
- Windows Server VM5 is optional and should be started on demand.
- Disk sizes, host-only subnet, exact interface mappings, gateways, and per-VM IPs remain to be confirmed from the actual deployment.
- Kubernetes is outside the current core scope.
- Keep the existing Day 01 and Day 02 Linux notes intact.
