# Kali Linux Setup

## Overview

Kali Linux serves as the dedicated security
testing platform within the DEFYNTEK SOC Home Lab.

The system supports controlled security simulations,
network reconnaissance, traffic analysis, and
detection validation against authorized lab systems.

## Virtual Machine Specifications

| Parameter | Configuration |
|---|---|
| Virtual Machine | SOC-KALI-01 |
| Hostname | SOC-KALI-01 |
| Operating System | Kali Linux |
| Architecture | x86-64 |
| Deployment Method | Official VirtualBox Image |
| Processor Allocation | 2 vCPU |
| Memory Allocation | 4096 MB |
| Disk Format | VDI |
| Graphics Controller | VMSVGA |
| Video Memory | 128 MB |
| 3D Acceleration | Disabled |
| Network Mode | Host-Only |
| IP Address | 192.168.56.30 |

## Installation Procedure

1. Downloaded the official Kali Linux VirtualBox image.
2. Verified image integrity using SHA-256.
3. Extracted the compressed virtual machine files.
4. Registered the virtual machine in VirtualBox.
5. Configured processor and memory allocations.
6. Started the virtual machine.
7. Changed the default account password.
8. Configured the system hostname.
9. Installed available operating system updates.
10. Configured static network addressing.
11. Verified security tool availability.
12. Created virtual machine recovery snapshots.

## Operating System Configuration

The system hostname was configured using:

```bash
sudo hostnamectl set-hostname SOC-KALI-01
```

The local hosts file was updated to reflect
the configured hostname.

Configuration file:

`/etc/hosts`

Operating system updates were completed using
temporary NAT connectivity before transitioning
to the host-only lab network.

## Network Configuration

| Parameter | Configuration |
|---|---|
| IP Address | 192.168.56.30 |
| Subnet Mask | 255.255.255.0 |
| Prefix Length | /24 |
| Default Gateway | Not Configured |
| External DNS | Not Configured |
| Address Assignment | Static |
| Network Management | NetworkManager |

Static network addressing was configured using
the NetworkManager command-line utility.

The following commands represent the applied
network configuration:

```bash
sudo nmcli connection modify "Wired connection 1" \
ipv4.method manual \
ipv4.addresses 192.168.56.30/24 \
ipv4.gateway "" \
ipv4.dns "" \
ipv4.never-default yes
```

The network connection was reactivated to
apply the configuration.

```bash
sudo nmcli connection up "Wired connection 1"
```

## Security Testing Tools

| Tool | Intended Purpose |
|---|---|
| Nmap | Network discovery and port analysis |
| Wireshark | Network protocol and packet analysis |
| tcpdump | Command-line packet capture |
| Metasploit Framework | Controlled security validation |
| Burp Suite | Web application security testing |
| Hydra | Authorized authentication testing |

Tool availability was verified during initial
system preparation.

Operational testing and detection validation
will be documented in future investigations.

## Connectivity Validation

Connectivity to the Wazuh server was verified:

```bash
ping -c 4 192.168.56.10
```

Connectivity to the monitored Windows endpoint
was verified:

```bash
ping -c 4 192.168.56.20
```

Both internal connectivity tests were successful.

External connectivity was tested using:

```bash
ping -c 4 8.8.8.8
```

The external connectivity test was unsuccessful.

Routing information was reviewed using:

```bash
ip route
ip -6 route
```

No default routes were present during validation.

## Security Configuration

The following security practices were implemented:

- Verified installation image integrity.
- Changed default account credentials.
- Disabled shared clipboard functionality.
- Disabled drag-and-drop functionality.
- Avoided shared folder configurations.
- Avoided bridged networking.
- Removed persistent NAT connectivity.
- Configured static private IP addressing.
- Established virtual machine recovery snapshots.

## Implementation Validation

| Validation Activity | Result |
|---|---|
| Installation image integrity | Passed |
| Virtual machine deployment | Passed |
| Default password replacement | Completed |
| Hostname configuration | Completed |
| Initial operating system updates | Completed |
| Static IP configuration | Passed |
| Wazuh server connectivity | Passed |
| Windows endpoint connectivity | Passed |
| Default route absence | Verified |
| Security tool availability | Verified |
| Recovery snapshot creation | Passed |

## Recovery Snapshots

The following recovery points were established:

- SOC-KALI-01-Baseline-v1
- SOC-KALI-01-LabReady-v1

Snapshots support configuration recovery but
do not replace independent backups.

## Authorized Testing Scope

All security testing activities must remain
within the authorized SOC lab environment.

The Kali Linux system must not be used to
target production systems, unauthorized
networks, or external infrastructure.

Live malware execution is outside the scope
of the current lab architecture.

## Known Limitations

The Kali Linux virtual machine shares a
network segment with the monitored endpoint,
Wazuh server, and physical host.

Dedicated network segmentation has not yet
been implemented.

Kali Linux is not currently configured as
a monitored Wazuh endpoint.

## Implementation Status

Operational.

The Kali Linux virtual machine is prepared
for controlled security testing, threat
detection validation, and future SOC
investigation exercises.
