# Network Configuration

## Overview

The DEFYNTEK SOC Home Lab utilizes a dedicated
VirtualBox host-only network to support communication
between the host workstation, centralized SIEM,
monitored endpoint, and security testing environment.

## Virtual Network Configuration

| Parameter | Configuration |
|---|---|
| Network Type | Host-Only |
| Network Adapter | VirtualBox Host-Only Ethernet Adapter |
| Network Address | 192.168.56.0 |
| CIDR Prefix | /24 |
| Subnet Mask | 255.255.255.0 |
| Broadcast Address | 192.168.56.255 |
| Usable Host Range | 192.168.56.1 - 192.168.56.254 |
| DHCP Server | Disabled |
| IP Assignment | Static |
| Guest Default Gateway | None |
| Guest DNS Server | None |

## Static IP Address Allocation

| System | IP Address | Subnet Prefix |
|---|---|---|
| Host Virtual Adapter | 192.168.56.1 | /24 |
| SOC-WAZUH-01 | 192.168.56.10 | /24 |
| SOC-WIN11-01 | 192.168.56.20 | /24 |
| SOC-KALI-01 | 192.168.56.30 | /24 |

## Network Configuration Methods

| System | Configuration Method |
|---|---|
| Host Workstation | VirtualBox Network Manager |
| Wazuh Server | systemd-networkd |
| Windows 11 | IPv4 Adapter Properties |
| Kali Linux | NetworkManager (nmcli) |

## Service Communication

| Source | Destination | Protocol | Port | Purpose |
|---|---|---|---|---|
| Host | Wazuh | TCP/HTTPS | 443 | Dashboard access |
| Host | Wazuh | TCP/SSH | 22 | Remote administration |
| Windows 11 | Wazuh | TCP | 1514 | Agent communication |
| Windows 11 | Wazuh | TCP | 1515 | Agent enrollment |
| Kali Linux | Wazuh | ICMP | N/A | Connectivity testing |
| Kali Linux | Windows 11 | ICMP | N/A | Connectivity testing |
| Wazuh | Windows 11 | ICMP | N/A | Connectivity testing |

## Windows Endpoint Firewall Configuration

Windows Defender Firewall remains enabled.

Scoped inbound ICMPv4 echo request rules were
configured to permit connectivity testing from
authorized lab systems.

| Rule | Remote IP | Local IP | Action |
|---|---|---|---|
| SOC Lab - Allow ICMPv4 from Kali | 192.168.56.30 | 192.168.56.20 | Allow |
| SOC Lab - Allow ICMPv4 from Wazuh | 192.168.56.10 | 192.168.56.20 | Allow |

## Connectivity Validation

| Validation Test | Result |
|---|---|
| Host to Wazuh HTTPS | Passed |
| Host to Wazuh SSH | Passed |
| Windows to Wazuh TCP 1514 | Passed |
| Windows to Wazuh TCP 1515 | Passed |
| Kali to Wazuh ICMP | Passed |
| Kali to Windows ICMP | Passed |
| Wazuh to Windows ICMP | Passed |
| Windows external connectivity test | Blocked |
| Kali external connectivity test | Blocked |

## Network Security Considerations

- NAT and bridged network adapters are not active
  in the current operational configuration.
- Static IP addressing provides predictable
  communication between lab systems.
- Guest default gateways are not configured.
- Host and Windows endpoint firewalls remain enabled.
- Host-only networking permits host-to-guest
  and guest-to-guest communication.
- The current architecture does not provide
  complete isolation from the physical host.

## Maintenance Considerations

Temporary external connectivity may be required
for authorized operating system and security
software updates.

Any temporary network configuration changes must
be reverted and connectivity restrictions
revalidated before resuming security simulations.
