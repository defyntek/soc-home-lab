# Network Implementation

## Overview

The DEFYNTEK SOC Home Lab utilizes a dedicated
VirtualBox host-only network to support internal
communication between the physical workstation
and the virtualized security infrastructure.

Static IP addressing provides consistent
communication between lab systems without
requiring dynamic address assignment.

## Network Specifications

| Parameter | Configuration |
|---|---|
| Network Type | Host-Only |
| Network Address | 192.168.56.0/24 |
| Subnet Mask | 255.255.255.0 |
| Broadcast Address | 192.168.56.255 |
| DHCP Server | Disabled |
| Address Assignment | Static |
| Guest Default Gateway | Not Configured |
| External DNS | Not Configured |
| Persistent NAT | Disabled |
| Bridged Networking | Not Configured |

## IP Address Assignment

| System | IP Address | Function |
|---|---|---|
| Physical Host | 192.168.56.1 | Administration |
| SOC-WAZUH-01 | 192.168.56.10 | Centralized SIEM |
| SOC-WIN11-01 | 192.168.56.20 | Monitored Endpoint |
| SOC-KALI-01 | 192.168.56.30 | Security Testing |

## VirtualBox Network Implementation

1. Opened VirtualBox Network Manager.
2. Configured a dedicated host-only network.
3. Assigned the host adapter IP address.
4. Configured the subnet mask.
5. Disabled the VirtualBox DHCP server.
6. Attached virtual machines to the host-only network.
7. Configured static guest IP addresses.
8. Removed temporary NAT connectivity.
9. Validated internal network communication.

## Wazuh Network Configuration

The Wazuh server utilizes systemd-networkd
for static network configuration.

Configuration file:

`/etc/systemd/network/20-eth0.network`

```ini
[Match]
Type=ether
Name=eth0

[Network]
DHCP=no
Address=192.168.56.10/24
```

Network configuration can be verified using:

```bash
ip addr show
ip route
ip -6 route
```

## Windows Endpoint Network Configuration

Static IP addressing was configured through
Windows Network Connections.

The network adapter configuration interface
was accessed using:

```powershell
ncpa.cpl
```

The Internet Protocol Version 4 properties
were configured as follows:

| Parameter | Value |
|---|---|
| IP Address | 192.168.56.20 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | Blank |
| Preferred DNS Server | Blank |
| Alternate DNS Server | Blank |

Network configuration can be verified using:

```powershell
ipconfig /all
Get-NetIPConfiguration
Get-NetRoute -AddressFamily IPv4
Get-NetRoute -AddressFamily IPv6
```

## Kali Linux Network Configuration

Kali Linux utilizes NetworkManager for
network interface configuration.

The static network configuration was
implemented using nmcli.

```bash
sudo nmcli connection modify "Wired connection 1" \
ipv4.method manual \
ipv4.addresses 192.168.56.30/24 \
ipv4.gateway "" \
ipv4.dns "" \
ipv4.never-default yes
```

The network connection was reactivated:

```bash
sudo nmcli connection up "Wired connection 1"
```

Network configuration can be verified using:

```bash
ip addr show
ip route
ip -6 route
```

## Windows Firewall Implementation

Windows Defender Firewall remained enabled
throughout network implementation.

Scoped inbound ICMPv4 echo request rules
were created to permit authorized connectivity
testing from the Wazuh and Kali systems.

| Parameter | Kali Rule | Wazuh Rule |
|---|---|---|
| Rule Name | SOC Lab - Allow ICMPv4 from Kali | SOC Lab - Allow ICMPv4 from Wazuh |
| Direction | Inbound | Inbound |
| Protocol | ICMPv4 | ICMPv4 |
| ICMP Type | Echo Request | Echo Request |
| Local IP | 192.168.56.20 | 192.168.56.20 |
| Remote IP | 192.168.56.30 | 192.168.56.10 |
| Action | Allow | Allow |
| Profiles | All | All |

These rules permit specific connectivity
validation without disabling the endpoint
firewall or broadly allowing inbound ICMPv4.

## Communication Matrix

| Source | Destination | Protocol | Port | Purpose |
|---|---|---|---|---|
| Physical Host | Wazuh | TCP | 22 | SSH Administration |
| Physical Host | Wazuh | TCP | 443 | HTTPS Dashboard |
| Windows | Wazuh | TCP | 1514 | Agent Communication |
| Windows | Wazuh | TCP | 1515 | Agent Enrollment |
| Kali | Wazuh | ICMPv4 | N/A | Connectivity Testing |
| Kali | Windows | ICMPv4 | N/A | Connectivity Testing |
| Wazuh | Windows | ICMPv4 | N/A | Connectivity Testing |

This matrix documents validated communication
paths rather than an exhaustive firewall
allowlist.

## Internal Connectivity Testing

### Windows to Wazuh

```powershell
Test-NetConnection 192.168.56.10 -Port 1514
Test-NetConnection 192.168.56.10 -Port 1515
```

### Kali to Wazuh and Windows

```bash
ping -c 4 192.168.56.10
ping -c 4 192.168.56.20
```

### Wazuh to Windows

```bash
ping -c 4 192.168.56.20
```

### Physical Host to Wazuh

```powershell
ssh wazuh-user@192.168.56.10
```

HTTPS dashboard access was also verified
from the physical workstation.

## External Connectivity Testing

External connectivity was tested from
the Windows and Kali virtual machines.

Windows:

```powershell
ping 8.8.8.8
```

Kali Linux:

```bash
ping -c 4 8.8.8.8
```

Both external connectivity tests were
unsuccessful.

Routing information was reviewed to confirm
the absence of default IPv4 and IPv6 routes
on the Windows and Kali systems.

These results support the intended network
configuration but do not independently
establish complete network isolation.

## Implementation Validation

| Validation Activity | Result |
|---|---|
| Host-only network configuration | Passed |
| DHCP disabled | Verified |
| Static IP assignment | Passed |
| Host-to-Wazuh SSH connectivity | Passed |
| Host-to-Wazuh HTTPS connectivity | Passed |
| Windows-to-Wazuh TCP connectivity | Passed |
| Kali-to-Wazuh ICMP connectivity | Passed |
| Kali-to-Windows ICMP connectivity | Passed |
| Wazuh-to-Windows ICMP connectivity | Passed |
| Windows external ping | Unsuccessful as intended |
| Kali external ping | Unsuccessful as intended |
| Windows and Kali default route absence | Verified |
| Endpoint firewall protection | Enabled |

## Known Limitations

The current network architecture utilizes
a shared host-only network segment.

Dedicated inter-VM segmentation has not
been implemented.

Host-only networking permits communication
with the physical host and does not provide
complete security isolation.

Static IP addressing is a network management
practice rather than an independent security
control.

## Planned Network Enhancements

- Dedicated management network.
- Virtual network segmentation.
- Granular inter-system firewall policies.
- Additional network traffic monitoring.
- Controlled update connectivity procedures.
- Network configuration change validation.

## Implementation Status

Operational.

Internal network communication and centralized
security monitoring have been successfully
validated within the deployed lab architecture.
