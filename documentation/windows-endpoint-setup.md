# Windows Endpoint Setup

## Overview

The Windows endpoint serves as the primary
monitored system within the DEFYNTEK SOC Home Lab.

The endpoint generates security telemetry for
centralized monitoring, threat detection,
alert triage, and controlled incident response
simulations.

## Virtual Machine Specifications

| Parameter | Configuration |
|---|---|
| Virtual Machine | SOC-WIN11-01 |
| Hostname | SOC-WIN11-01 |
| Operating System | Windows 11 Pro |
| Architecture | x86-64 |
| Processor Allocation | 4 vCPU |
| Memory Allocation | 6144 MB |
| Virtual Disk | 80 GB |
| Disk Format | Dynamically Allocated VDI |
| Firmware | UEFI |
| Secure Boot | Enabled |
| Virtual TPM | TPM 2.0 |
| Graphics Controller | VBoxSVGA |
| Video Memory | 128 MB |
| 3D Acceleration | Disabled |
| Network Mode | Host-Only |
| IP Address | 192.168.56.20 |

## Installation Procedure

1. Downloaded the official Windows 11 ISO.
2. Verified installation image integrity using SHA-256.
3. Created a dedicated VirtualBox virtual machine.
4. Configured processor and memory allocations.
5. Created an 80 GB virtual disk.
6. Configured UEFI, Secure Boot, and TPM 2.0.
7. Installed Windows 11 Pro.
8. Established a local administrative account.
9. Configured the endpoint hostname.
10. Installed Windows operating system updates.
11. Installed VirtualBox Guest Additions.
12. Verified endpoint security controls.
13. Created an initial recovery snapshot.

## Endpoint Security Configuration

| Security Control | Status |
|---|---|
| Microsoft Defender Antivirus | Enabled |
| Windows Defender Firewall | Enabled |
| Secure Boot | Enabled |
| Virtual TPM 2.0 | Enabled |
| Shared Clipboard | Disabled |
| Drag-and-Drop | Disabled |
| Shared Folders | Not Configured |
| Bridged Networking | Not Configured |

Security protections were retained throughout
the endpoint deployment process.

## Network Configuration

The endpoint was initially configured with
temporary NAT connectivity for operating system
updates and software installation.

Following initial preparation, the endpoint
was transitioned to the dedicated host-only
lab network.

| Parameter | Configuration |
|---|---|
| IP Address | 192.168.56.20 |
| Subnet Mask | 255.255.255.0 |
| Prefix Length | /24 |
| Default Gateway | Not Configured |
| External DNS | Not Configured |
| Persistent NAT | Disabled |

## Network Connectivity Validation

PowerShell was used to verify connectivity
between the Windows endpoint and Wazuh server.

```powershell
Test-NetConnection 192.168.56.10 -Port 1514
Test-NetConnection 192.168.56.10 -Port 1515
```

Both TCP connectivity tests were successful.

External connectivity was tested using:

```powershell
ping 8.8.8.8
```

The external connectivity test was unsuccessful,
consistent with the intended network configuration.

IPv4 and IPv6 routing information was also
reviewed to confirm the absence of default routes.

## Windows Firewall Configuration

Scoped inbound ICMPv4 echo request rules were
created to support authorized lab connectivity
validation.

| Firewall Rule | Authorized Source |
|---|---|
| SOC Lab - Allow ICMPv4 from Kali | 192.168.56.30 |
| SOC Lab - Allow ICMPv4 from Wazuh | 192.168.56.10 |

Both rules were restricted to the endpoint's
local lab IP address of 192.168.56.20.

Windows Defender Firewall remained enabled.

## Security Monitoring Components

| Component | Purpose |
|---|---|
| Wazuh Agent | Centralized event collection |
| Microsoft Sysmon | Detailed endpoint telemetry |
| Windows Event Viewer | Local event analysis |
| Windows PowerShell | Administration and controlled testing |
| Microsoft Defender | Endpoint protection |

Detailed Wazuh Agent and Sysmon configuration
procedures are documented separately.

## Implementation Validation

| Validation Activity | Result |
|---|---|
| Windows installation | Passed |
| Hostname configuration | Passed |
| Guest Additions installation | Passed |
| Endpoint security verification | Passed |
| Static IP configuration | Passed |
| Wazuh communication connectivity | Passed |
| Authorized ICMP connectivity | Passed |
| Default route absence | Verified |
| Wazuh agent enrollment | Passed |
| Sysmon telemetry generation | Passed |
| Centralized alert visibility | Passed |

## Recovery Snapshots

The following recovery points were established:

- SOC-WIN11-01-Baseline-v1
- SOC-WIN11-01-Network-v1
- SOC-WIN11-01-Monitored-v1
- SOC-WIN11-01-PreSegmentation-v1
- SOC-WIN11-01-LabReady-v1

These snapshots provide recovery points for
different stages of endpoint configuration.

Snapshots do not replace independent backups.

## Known Limitations

Windows activation remains pending.

The endpoint shares a virtual network segment
with other lab systems and is not fully isolated
from the physical host.

The endpoint is intended for controlled security
simulations and not live malware execution.

## Implementation Status

Operational.

The Windows endpoint successfully generates
security telemetry and forwards configured
events to the Wazuh SIEM platform.
