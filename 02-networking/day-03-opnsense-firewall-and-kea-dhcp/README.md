# Day 03 — OPNsense Firewall Deployment & Kea DHCP

## 1. Objective

Deploy the OPNsense firewall VM and establish a working LAN management network for the homelab. Configure Kea DHCPv4 and verify that the Ubuntu Server client receives an address from OPNsense.

This is a **build-phase checkpoint**. Detailed firewall policy, WAN-through-firewall validation, and the final MGMT/APP/DB segmentation remain future tasks.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Firewall VM | OPNsense-FW-01 |
| Firewall OS family | FreeBSD (64-bit) |
| Firewall virtual disk | 20 GB, dynamically allocated |
| Firewall RAM / CPU | 2 GB RAM / 2 vCPUs |
| Firewall WAN | Adapter 1 — NAT |
| Firewall LAN | Adapter 2 — VirtualBox Host-only Adapter |
| OPNsense WAN interface | `em0` |
| OPNsense LAN interface | `em1` |
| LAN subnet in this build checkpoint | `192.168.77.0/24` |
| OPNsense LAN address | `192.168.77.1/24` |
| Ubuntu client | `ubuntu-server-01` |
| Ubuntu LAN interface | `enp0s8` |
| Ubuntu DHCP lease | `192.168.77.100/24` |

**Network design note:** The Host-only network is currently being used as a simple host-to-lab management LAN. The VirtualBox Host-only DHCP server was disabled so that OPNsense Kea is the DHCP server for this subnet. This temporary `192.168.77.0/24` network is an implementation choice for the current build checkpoint; it does not replace the planned MGMT, APP, and DB network design in the project blueprint.

## 3. OPNsense Installation & Interface Assignment

- Installed OPNsense to the VM's 20 GB virtual disk using UFS.
- Assigned `em0` as WAN (VirtualBox Adapter 1 — NAT).
- Assigned `em1` as LAN (VirtualBox Adapter 2 — Host-only).
- Kept the initial setup without LAGG or VLAN configuration.
- Generated a new self-signed Web GUI certificate and retained HTTPS.
- Configured the LAN address as `192.168.77.1/24`.

## 4. Kea DHCPv4 Configuration

Configured the LAN DHCP subnet with these values:

| Setting | Value |
|---|---|
| DHCP service | Kea DHCPv4 |
| Subnet | `192.168.77.0/24` |
| Description | `LAB-LAN-DHCP` |
| Address pool | `192.168.77.100 - 192.168.77.199` |
| Valid lifetime | `4000` seconds |
| Router option (option 3) | `192.168.77.1` |
| DNS server option (option 6) | `192.168.77.1` |
| Domain name | `lab.local` |
| Domain search | `lab.local` |
| Dynamic DNS | Not configured |
| Static routes / NTP / TFTP options | Left blank |
| Reservations | None configured |
| HA peers | None configured |

### DHCP service conflict discovered

Both Kea DHCPv4 and dnsmasq were initially enabled. The Ubuntu lease appeared under dnsmasq rather than Kea.

Resolution:
1. Disabled dnsmasq.
2. Kept Kea DHCPv4 enabled.
3. Restarted the VMs to ensure the updated VirtualBox and DHCP configuration was applied.
4. Renewed/reacquired the Ubuntu DHCP address.
5. Confirmed that the Ubuntu lease appeared under **Services → Kea DHCPv4 → Leases**.

The VirtualBox Host-only DHCP server was also disabled to avoid a competing DHCP server on the same Host-only network.

## 5. Ubuntu DHCP Client Verification

Ubuntu Server uses Netplan with systemd-networkd for network management. The `enp0s8` interface is configured for DHCP.

Verified results:
- `enp0s8` received `192.168.77.100`.
- The address appeared in the OPNsense Kea DHCPv4 Leases page.
- Ubuntu successfully pinged `192.168.77.1`.
- User also reported successful ping tests to `1.1.1.1` and `google.com`.

**Important verification limitation:** Ubuntu's Adapter 1 remains configured as NAT while Adapter 2 is Host-only. Therefore, successful public-IP and DNS ping tests do not yet prove that Internet traffic is passing through OPNsense. The route/interface path must be checked during the WAN, routing, and firewall verification milestone.

## 6. Troubleshooting Record

| Symptom | Cause / investigation | Resolution |
|---|---|---|
| Kea lease page was empty | Lease was visible under dnsmasq; both DHCP services were enabled | Disabled dnsmasq and retained Kea |
| Ubuntu initially received `192.168.118.102` | Old VirtualBox Host-only DHCP configuration was still active | Disabled VirtualBox Host-only DHCP and restarted the VMs |
| `dhclient` command not found | Ubuntu Server uses systemd-networkd; `dhclient` was not installed | Used networkd/Netplan-based DHCP handling; no extra package installed |
| Kea lease not visible at first | DHCP client was receiving its address from the other DHCP service | Disabled dnsmasq, reacquired the lease, and verified it in Kea |

## 7. Current Checkpoint

- [x] OPNsense VM installed.
- [x] WAN and LAN interfaces assigned.
- [x] OPNsense LAN configured as `192.168.77.1/24`.
- [x] VirtualBox Host-only DHCP server disabled.
- [x] Kea DHCPv4 enabled and configured.
- [x] dnsmasq disabled to avoid DHCP service conflict.
- [x] Ubuntu received DHCP address `192.168.77.100`.
- [x] Ubuntu lease visible in Kea DHCPv4 Leases.
- [x] Ubuntu-to-OPNsense LAN ping successful.
- [ ] Verify WAN address and OPNsense outbound connectivity.
- [ ] Verify Ubuntu Internet access specifically through OPNsense (remove/disable direct NAT path only when the next guided network step is ready).
- [ ] Review LAN firewall rules and outbound NAT.
- [ ] Build and verify the planned MGMT, APP, and DB segmentation.

**Status:** OPNsense installation and Kea DHCP LAN checkpoint completed. Firewall policy and routed Internet verification are still pending.

**Project:** IT Infra Lab  
**Module:** Networking  
**Day:** 03 — Build Phase
