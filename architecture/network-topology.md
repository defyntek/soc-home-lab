# Network Topology

## Overview

The DEFYNTEK SOC Home Lab operates within a dedicated
VirtualBox host-only network that supports centralized
security monitoring, endpoint telemetry collection,
and controlled security testing.

## Logical Network Diagram

```mermaid
flowchart TD
    HOST["Lenovo ThinkBook 16 Gen 8<br/>Windows 11 Pro Host<br/>192.168.56.1"]

    NET["VirtualBox Host-Only Network<br/>192.168.56.0/24<br/>DHCP Disabled"]

    WAZUH["SOC-WAZUH-01<br/>Amazon Linux 2023<br/>192.168.56.10<br/>Wazuh SIEM"]

    WIN["SOC-WIN11-01<br/>Windows 11 Pro<br/>192.168.56.20<br/>Wazuh Agent and Sysmon"]

    KALI["SOC-KALI-01<br/>Kali Linux<br/>192.168.56.30<br/>Security Testing"]

    HOST --- NET
    NET --- WAZUH
    NET --- WIN
    NET --- KALI

    classDef host fill:#334155,stroke:#64748b,color:#fff
    classDef network fill:#b45309,stroke:#f59e0b,color:#fff
    classDef siem fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef endpoint fill:#0e7490,stroke:#22d3ee,color:#fff
    classDef testing fill:#6b21a8,stroke:#a855f7,color:#fff

    class HOST host
    class NET network
    class WAZUH siem
    class WIN endpoint
    class KALI testing
```

## Network Design Characteristics

- Dedicated host-only virtual network.
- Static IP addressing.
- DHCP disabled.
- No configured default gateway on lab guests.
- No active NAT or bridged network adapters.
- Host-to-guest management connectivity.
- Guest-to-guest communication.

## Architecture Limitations

The current architecture permits communication between
the host workstation and all three virtual machines.

It does not provide complete host isolation or
network segmentation between individual guests.

Live malware execution is prohibited within this
environment.

## Future Enhancements

- Dedicated management network.
- Additional network segmentation.
- Enhanced traffic monitoring.
- More restrictive inter-system communication policies.
