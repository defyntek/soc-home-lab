# VirtualBox Configuration

## Overview

Oracle VirtualBox serves as the virtualization
platform for the DEFYNTEK SOC Home Lab.

The platform supports three virtual machines
dedicated to centralized security monitoring,
Windows endpoint monitoring, and controlled
security testing.

## Hypervisor Configuration

| Parameter | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Host Operating System | Windows 11 Pro |
| Host Architecture | x86-64 |
| Hardware Virtualization | Intel VT-x |
| Virtualization Management | Expert Mode |
| Extension Pack | Not Installed |
| Default Machine Folder | C:\SOC-Lab\Virtual-Machines |

## Virtual Machine Inventory

| Virtual Machine | vCPU | Memory (MB) | Role |
|---|---:|---:|---|
| SOC-WAZUH-01 | 4 | 10240 | SIEM Server |
| SOC-WIN11-01 | 4 | 6144 | Monitored Endpoint |
| SOC-KALI-01 | 2 | 4096 | Security Testing |
| Total | 10 | 20480 | |

## Host Resource Allocation

| Resource | Allocation |
|---|---:|
| Total Host Memory | 32768 MB |
| Allocated Guest Memory | 20480 MB |
| Remaining Nominal Host Memory | 12288 MB |

Remaining memory represents the nominal allocation
before accounting for hypervisor overhead and
other host operating system processes.

## Virtual Storage Configuration

| Virtual Machine | Disk Format | Capacity |
|---|---|---|
| SOC-WAZUH-01 | VDI | 50 GB |
| SOC-WIN11-01 | VDI | 80 GB |
| SOC-KALI-01 | VDI | Preconfigured Image |

Virtual machine storage is maintained separately
from the GitHub project repository.

## Virtual Network Configuration

| Parameter | Configuration |
|---|---|
| Network Type | Host-Only |
| Network Adapter | VirtualBox Host-Only Ethernet Adapter |
| Network Address | 192.168.56.0/24 |
| Host Address | 192.168.56.1 |
| Subnet Mask | 255.255.255.0 |
| DHCP Server | Disabled |
| Guest Address Assignment | Static |
| Bridged Networking | Not Configured |
| Persistent NAT Connectivity | Not Configured |

Temporary NAT connectivity was used where necessary
for initial operating system preparation, software
installation, and updates.

## Virtual Machine Security Configuration

The following configuration practices were applied
to reduce unnecessary guest integration and
network exposure:

- Disabled shared clipboard functionality.
- Disabled drag-and-drop functionality.
- Avoided shared folder configurations.
- Avoided bridged network connections.
- Removed temporary external network connectivity.
- Retained host operating system security controls.
- Established virtual machine recovery snapshots.

## Virtual Machine Deployment Methods

| Virtual Machine | Deployment Method |
|---|---|
| SOC-WAZUH-01 | Official Wazuh OVA appliance |
| SOC-WIN11-01 | Windows 11 installation ISO |
| SOC-KALI-01 | Official Kali VirtualBox image |

Installation image integrity was verified using
published cryptographic checksums before deployment.

## Implementation Validation

| Validation Activity | Result |
|---|---|
| Hardware virtualization availability | Passed |
| VirtualBox installation | Passed |
| Virtual machine deployment | Passed |
| Host-only network configuration | Passed |
| Static IP communication | Passed |
| Virtual machine snapshot creation | Passed |

## Security Limitations

Host-only networking does not provide complete
isolation from the physical host or other guests
connected to the same virtual network.

The environment is intended for controlled security
simulations and is not designed for live malware
execution.

## Implementation Status

Completed.

Oracle VirtualBox provides the virtualization
foundation supporting the DEFYNTEK SOC Home Lab.
