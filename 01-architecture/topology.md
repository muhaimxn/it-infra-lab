# Segmented VirtualBox Homelab — Network Topology

## Logical topology

```text
Windows 11 Host
    |
    | VirtualBox Host-only management path
    |
    +------------------- Lab management access -------------------+
                                                                  |
                                                          OPNsense (VM1)
                                                          Firewall / Router
                                                           /      |      \
                                                          /       |       \
                                             MGMT network     APP network   DB network
                                             192.168.10.0/24 192.168.30.0/24 192.168.40.0/24
                                                  |                |              |
                                          Admin interfaces   Ubuntu App VM2  Ubuntu DB VM3
                                                             Docker/Compose   PostgreSQL
                                                             NPM, Redis
                                                                  |
                                                    Monitoring/backup services
                                                    Ubuntu VM4 (network access
                                                    to required targets only)

Optional, on-demand:
Windows Server VM5 — AD DS / DNS
(domain and integration exercises)
```

## Network zones

| Zone | Subnet | Intended use |
|---|---|---|
| MGMT | 192.168.10.0/24 | Management interfaces and administration |
| APP | 192.168.30.0/24 | Application and container workloads |
| DB | 192.168.40.0/24 | Database workload; access restricted to required clients |
| Host-only management | To be confirmed | Host-to-lab management access |

## Traffic policy intent
- Administration should originate from the management path.
- APP-to-DB access should be limited to the database port and only approved source systems.
- Monitoring should reach only the exporters/endpoints it needs to scrape or check.
- Backup jobs should reach only the data sources and storage targets required.
- Deny unnecessary inter-zone traffic by default, then add explicit allow rules as services are deployed.

## Implementation notes
This is the agreed logical design, not a record of a deployed network. Confirm VirtualBox adapter attachment, OPNsense interface mapping, gateway addresses, DHCP/static assignments, and host-only subnet during the build. Update this document with observed values and verification evidence. Do not infer missing addresses from the subnet ranges.
