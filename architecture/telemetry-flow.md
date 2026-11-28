# Security Telemetry Flow

## Overview

The DEFYNTEK SOC Home Lab utilizes centralized
security telemetry collection to monitor Windows
endpoint activity through Microsoft Sysmon and
the Wazuh security monitoring platform.

## Telemetry Flow Diagram

```mermaid
flowchart TD
    ACT["Windows Endpoint Activity"]
    SYS["Microsoft Sysmon"]
    LOG["Windows Event Logs"]
    AGENT["Wazuh Agent"]
    MGR["Wazuh Manager"]
    FB["Filebeat"]
    IDX["Wazuh Indexer"]
    DASH["Wazuh Dashboard"]
    SOC["SOC Analyst"]

    ACT --> SYS
    SYS --> LOG
    ACT --> LOG
    LOG --> AGENT
    AGENT -->|TCP 1514| MGR
    MGR -->|Generated Alerts| FB
    FB --> IDX
    IDX --> DASH
    DASH --> SOC

    classDef endpoint fill:#0e7490,stroke:#22d3ee,color:#fff
    classDef siem fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef analyst fill:#b45309,stroke:#f59e0b,color:#fff

    class ACT,SYS,LOG,AGENT endpoint
    class MGR,FB,IDX,DASH siem
    class SOC analyst
```

## Telemetry Processing Stages

| Stage | Component | Function |
|---|---|---|
| 1 | Windows Endpoint | Generates system activity |
| 2 | Microsoft Sysmon | Records detailed system telemetry |
| 3 | Windows Event Logs | Stores recorded events |
| 4 | Wazuh Agent | Collects and forwards configured events |
| 5 | Wazuh Manager | Decodes events and evaluates detection rules |
| 6 | Filebeat | Forwards generated alerts |
| 7 | Wazuh Indexer | Indexes and stores alert data |
| 8 | Wazuh Dashboard | Provides visualization and search capabilities |
| 9 | SOC Analyst | Reviews and investigates security alerts |

## Endpoint Telemetry Configuration

| Parameter | Configuration |
|---|---|
| Monitored Endpoint | SOC-WIN11-01 |
| Agent ID | 001 |
| SIEM Server | 192.168.56.10 |
| Agent Communication | TCP 1514 |
| Agent Enrollment | TCP 1515 |
| Sysmon Configuration | SwiftOnSecurity |
| Sysmon Event Channel | Microsoft-Windows-Sysmon/Operational |

## Validation Activities

The following Windows commands were executed
to generate controlled endpoint activity:

- whoami.exe
- ipconfig.exe /all
- net.exe user

Associated Sysmon telemetry and Wazuh alerts
were successfully observed within the SIEM dashboard.

## Validation Results

| Component | Result |
|---|---|
| Sysmon process monitoring | Passed |
| Windows event generation | Passed |
| Wazuh agent communication | Passed |
| Sysmon event collection | Passed |
| Wazuh alert generation | Passed |
| Dashboard alert visibility | Passed |

## Technical Limitations

Not every collected security event generates an alert.
Alert generation depends on applicable Wazuh decoders,
detection rules, and configured alert thresholds.

The current validation demonstrates successful
telemetry collection and alert visibility, rather
than comprehensive threat detection coverage.
