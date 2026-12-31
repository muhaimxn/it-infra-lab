# IP Address Plan

## Reserved lab networks

| Network | Subnet | Purpose | Gateway / interface |
|---|---|---|---|
| MGMT | 192.168.10.0/24 | Infrastructure management | To be assigned and verified |
| APP | 192.168.30.0/24 | Application workloads | To be assigned and verified |
| DB | 192.168.40.0/24 | Database workloads | To be assigned and verified |
| Host-only management | To be confirmed | Host-to-lab access | To be measured during setup |

## Address assignment register

| Device | Network/interface | Planned address | Actual address | Status |
|---|---|---|---|---|
| OPNsense VM1 | MGMT | TBD | TBD | Not deployed |
| OPNsense VM1 | APP | TBD | TBD | Not deployed |
| OPNsense VM1 | DB | TBD | TBD | Not deployed |
| Ubuntu App VM2 | APP | TBD | TBD | Not deployed |
| Ubuntu PostgreSQL VM3 | DB | TBD | TBD | Not deployed |
| Ubuntu Monitoring + Backup VM4 | MGMT / required service networks | TBD | TBD | Not deployed |
| Windows Server VM5 (optional) | MGMT / required domain network | TBD | TBD | Optional / not deployed |
| Windows 11 host-only adapter | Host-only management | TBD | TBD | To be confirmed |

## Addressing rules
1. Confirm the actual VirtualBox host-only network before assigning host-only addresses.
2. Decide DHCP reservations versus static addressing during implementation.
3. Record gateways, DNS servers, and interface names from the deployed system.
4. Avoid address conflicts with the host, home LAN, VPNs, and VirtualBox NAT networks.
5. Update this table only with values that have been checked from the actual configuration.
