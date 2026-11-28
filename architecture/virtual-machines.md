# Virtual Machine Specifications

## Overview

The DEFYNTEK SOC Home Lab consists of three virtual
machines deployed using Oracle VirtualBox. Each
system serves a dedicated security operations role
within the lab environment.

## VM-01: Wazuh SIEM Server

| Parameter | Configuration |
|---|---|
| Virtual Machine | SOC-WAZUH-01 |
| Operating System | Amazon Linux 2023 |
| Deployment Method | Official Wazuh OVA |
| vCPU | 4 |
| Memory | 10240 MB |
| Virtual Storage | 50 GB |
| Disk Format | VDI |
| Storage Allocation | Dynamically Allocated |
| Firmware | BIOS |
| Network Mode | Host-Only |
| IP Address | 192.168.56.10 |
| Status | Operational |

### Primary Responsibilities

- Centralized security monitoring
- Security event collection
- Alert generation and analysis
- Endpoint agent management
- Security event indexing
- Dashboard visualization

### Core Services

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- Filebeat
- OpenSSH

## VM-02: Windows Monitored Endpoint

| Parameter | Configuration |
|---|---|
| Virtual Machine | SOC-WIN11-01 |
| Operating System | Windows 11 Pro |
| vCPU | 4 |
| Memory | 6144 MB |
| Virtual Storage | 80 GB |
| Disk Format | VDI |
| Storage Allocation | Dynamically Allocated |
| Firmware | UEFI |
| Secure Boot | Enabled |
| Virtual TPM | TPM 2.0 |
| Network Mode | Host-Only |
| IP Address | 192.168.56.20 |
| Status | Operational |

### Primary Responsibilities

- Endpoint security telemetry generation
- Windows security event monitoring
- Process execution monitoring
- Controlled security simulations
- Detection rule validation

### Installed Security Components

- Wazuh Agent
- Microsoft Sysmon
- Microsoft Defender
- Windows Defender Firewall
- Windows Event Viewer

## VM-03: Kali Linux Security Testing

| Parameter | Configuration |
|---|---|
| Virtual Machine | SOC-KALI-01 |
| Operating System | Kali Linux |
| Deployment Method | Official VirtualBox Image |
| vCPU | 2 |
| Memory | 4096 MB |
| Disk Format | VDI |
| Network Mode | Host-Only |
| IP Address | 192.168.56.30 |
| Status | Operational |

### Primary Responsibilities

- Controlled security testing
- Network reconnaissance simulations
- Network traffic analysis
- Security detection validation
- Authorized attack simulations

### Available Security Tools

- Nmap
- Wireshark
- tcpdump
- Metasploit Framework
- Burp Suite
- Hydra

## Resource Allocation Summary

| System | vCPU | Memory |
|---|---:|---:|
| Wazuh SIEM | 4 | 10240 MB |
| Windows 11 | 4 | 6144 MB |
| Kali Linux | 2 | 4096 MB |
| Total VM Allocation | 10 | 20480 MB |
| Remaining Host Memory Budget | N/A | 12288 MB |

The remaining memory budget is calculated before
host operating system usage and virtualization overhead.

## Recovery Points

| Virtual Machine | Lab-Ready Snapshot |
|---|---|
| SOC-WAZUH-01 | SOC-WAZUH-01-LabReady-v1 |
| SOC-WIN11-01 | SOC-WIN11-01-LabReady-v1 |
| SOC-KALI-01 | SOC-KALI-01-LabReady-v1 |

Snapshots provide virtual machine recovery points
but do not replace independent system backups.
