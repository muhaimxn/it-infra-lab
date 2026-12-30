# Day 01 — Ubuntu Server Infrastructure Inspection

## 1. Lab Overview

**Project:** IT Infra Lab  
**Lab:** Day 01 — Infrastructure Inspection  
**Platform:** Oracle VirtualBox  
**Operating System:** Ubuntu Server 26.04.1 LTS  
**Server Hostname:** ubuntu-server-01  
**Architecture:** x86_64  
**Kernel:** 7.0.0-56-generic  
**Date:** 30 December 2026

## 2. Learning Objectives

- Understand basic IT infrastructure components.
- Identify Linux server specifications.
- Inspect network interfaces and IP configuration.
- Understand default gateway and routing.
- Test network connectivity.
- Verify DNS resolution.
- Inspect Linux network services.

## 3. Server Information

| Component | Actual Result |
|---|---|
| Hostname | ubuntu-server-01 |
| OS | Ubuntu 26.04.1 LTS |
| Kernel | 7.0.0-56-generic |
| Architecture | x86_64 |

## 4. Network Configuration

| Component | Actual Result |
|---|---|
| Interface | enp0s3 |
| Interface Status | UP |
| IPv4 Address | 10.0.2.15 |
| Subnet Prefix | /24 |
| Network Address | 10.0.2.0/24 |
| Assignment | Dynamic |
| Default Gateway | 10.0.2.2 |
| DNS Server | 8.8.8.8 |

## 5. Commands Used

| Command | Purpose |
|---|---|
| hostname | Display server hostname |
| hostnamectl | Display system information |
| uname -r | Check kernel version |
| uname -m | Check CPU architecture |
| ip -br addr | Inspect network interfaces |
| ip route | Display routing table |
| ip addr show enp0s3 | Inspect interface configuration |
| networkctl status enp0s3 | Check network interface status |
| ping -c 4 10.0.2.2 | Test gateway connectivity |
| ping -c 4 8.8.8.8 | Test external IP connectivity |
| resolvectl status | Inspect DNS configuration |
| resolvectl query google.com | Test DNS resolution |
| systemctl is-active systemd-networkd | Check network management service |
| systemctl is-active systemd-resolved | Check DNS resolver service |

## 6. Verification Results

| Test | Result |
|---|---|
| Gateway Connectivity | PASS — 0% packet loss |
| External IP Connectivity | PASS — 0% packet loss |
| DNS Resolution | PASS |
| systemd-networkd | Active |
| systemd-resolved | Active |
| Network Interface | UP |
| Network State | Routable |

DNS lookup result:

- Domain: google.com
- DNS Server: 8.8.8.8
- Resolved IP: 142.251.223.46

## 7. Technical Knowledge

### IP Address
Identifies a device on an IP network.

### DNS
Translates domain names into IP addresses.

### DHCP
Automatically assigns IP addresses and network configuration to clients.

### Default Gateway
Provides a route to networks outside the local subnet.

### TCP and UDP
Transport layer protocols used for network communication.

### Linux Services
systemd-networkd manages network interfaces, while systemd-resolved handles DNS resolution.

## 8. Troubleshooting Knowledge

A basic network troubleshooting sequence:

1. Check network interface status.
2. Verify IP address configuration.
3. Test default gateway connectivity.
4. Test external IP connectivity.
5. Test DNS resolution.
6. Inspect relevant network services.

Example scenario:

If a client can ping 8.8.8.8 but cannot access google.com, DNS resolution should be investigated.

## 9. Lessons Learned

- Identified Linux server information.
- Understood network interfaces and IPv4 configuration.
- Learned how to inspect routing information.
- Tested gateway and external connectivity.
- Verified DNS resolution.
- Checked Linux network services.

## 10. Lab Conclusion

Successfully completed the initial Ubuntu Server infrastructure inspection.

The server demonstrated working gateway connectivity, external IP connectivity and DNS resolution during the tests.

This lab established the foundation for future Linux administration and network troubleshooting exercises.

## 11. Evidence

Screenshots and additional technical evidence will be added here as the lab progresses.