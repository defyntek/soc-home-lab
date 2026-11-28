# Microsoft Sysmon Configuration

## Overview

Microsoft System Monitor (Sysmon) provides
detailed Windows system activity telemetry
within the DEFYNTEK SOC Home Lab.

Sysmon enhances endpoint visibility and
supports threat detection, security event
analysis, and incident response investigations.

## Deployment Specifications

| Parameter | Configuration |
|---|---|
| Monitored Endpoint | SOC-WIN11-01 |
| Operating System | Windows 11 Pro |
| Software | Microsoft Sysmon |
| Publisher | Microsoft Sysinternals |
| Architecture | 64-bit |
| Configuration Source | SwiftOnSecurity |
| Installation Directory | C:\Tools\Sysmon |
| SIEM Integration | Wazuh Agent |
| Event Channel | Microsoft-Windows-Sysmon/Operational |

## Installation Resources

- [Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [SwiftOnSecurity Sysmon Configuration](https://github.com/SwiftOnSecurity/sysmon-config)

## Installation Procedure

1. Downloaded Sysmon from Microsoft Sysinternals.
2. Extracted the installation files.
3. Established the Sysmon tools directory.
4. Downloaded the SwiftOnSecurity configuration.
5. Opened an elevated PowerShell session.
6. Installed Sysmon using the configuration file.
7. Verified Sysmon service availability.
8. Verified local Windows event generation.
9. Configured Wazuh event channel collection.
10. Validated centralized security alert visibility.

## Installation Commands

The following directory was used for installation:

```powershell
Set-Location C:\Tools\Sysmon
```

Sysmon was installed using:

```powershell
.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

The configuration establishes event collection
and filtering policies for endpoint monitoring.

## Service Verification

The Sysmon service can be verified using:

```powershell
Get-Service -Name Sysmon64
```

The service was confirmed running during
implementation validation.

## Windows Event Viewer

Sysmon events are accessible through the
following Event Viewer navigation path:

Applications and Services Logs
> Microsoft
> Windows
> Sysmon
> Operational

The operational event channel was verified
to contain process creation events.

## Relevant Sysmon Event IDs

| Event ID | Event Type | Security Application |
|---:|---|---|
| 1 | Process Creation | Suspicious process and command execution |
| 3 | Network Connection | Unexpected network communication |
| 5 | Process Termination | Process lifecycle analysis |
| 7 | Image Loaded | DLL and module analysis |
| 10 | Process Access | Suspicious process interaction |
| 11 | File Create | Unexpected file creation |
| 12 | Registry Object Create/Delete | Registry modification analysis |
| 13 | Registry Value Set | Persistence investigation |
| 22 | DNS Query | Domain and network activity analysis |
| 23 | File Delete | File deletion investigation |

Event availability depends on the active
Sysmon configuration and filtering policies.

Event ID 1 was specifically verified during
initial implementation. Other event IDs
represent potential future investigation
and detection use cases.

## Wazuh Integration

The Wazuh Agent configuration file is located at:

`C:\Program Files (x86)\ossec-agent\ossec.conf`

The following event collection configuration
was added:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

The Wazuh Agent service was restarted using:

```powershell
Stop-Service -Name WazuhSvc
Start-Service -Name WazuhSvc
```

Agent diagnostic logs confirmed that the
Sysmon operational event channel was
being monitored.

## Security Telemetry Flow

```mermaid
flowchart TD
    ACT["Windows Process Activity"]
    SYS["Microsoft Sysmon"]
    LOG["Sysmon Operational Event Log"]
    AGENT["Wazuh Agent"]
    MGR["Wazuh Manager"]
    FB["Filebeat"]
    IDX["Wazuh Indexer"]
    DASH["Wazuh Dashboard"]

    ACT --> SYS
    SYS --> LOG
    LOG --> AGENT
    AGENT -->|TCP 1514| MGR
    MGR -->|Generated Alerts| FB
    FB --> IDX
    DASH -->|Queries| IDX

    classDef endpoint fill:#0e7490,stroke:#22d3ee,color:#fff
    classDef siem fill:#1e40af,stroke:#60a5fa,color:#fff

    class ACT,SYS,LOG,AGENT endpoint
    class MGR,FB,IDX,DASH siem
```

## Controlled Telemetry Validation

The following commands were executed on
the monitored Windows endpoint:

```powershell
whoami.exe
ipconfig.exe /all
net.exe user
```

These commands generated controlled process
activity for endpoint telemetry validation.

The following query was used within the
Wazuh Threat Hunting interface:

```text
agent.name:"SOC-WIN11-01" AND data.win.system.providerName:"Microsoft-Windows-Sysmon"
```

Sysmon-related alerts were successfully
observed within the Wazuh Dashboard.

## Implementation Validation

| Validation Activity | Result |
|---|---|
| Sysmon installation | Passed |
| Configuration deployment | Passed |
| Sysmon service availability | Passed |
| Operational event channel visibility | Passed |
| Event ID 1 process creation | Verified |
| Wazuh event channel integration | Passed |
| Centralized alert visibility | Passed |

## Security Considerations

- Sysmon provides telemetry rather than prevention.
- Detection effectiveness depends on configuration.
- Event filtering may affect investigation visibility.
- Security logs may contain sensitive information.
- Published evidence must be sanitized.
- Alert severity does not independently establish
  malicious activity or system compromise.

## Known Limitations

Comprehensive validation of all Sysmon event
types has not yet been performed.

Not every collected Sysmon event generates
a Wazuh alert.

Custom detection rules, configuration tuning,
and false-positive analysis will be addressed
during future SOC investigations.

## Implementation Status

Operational.

Microsoft Sysmon successfully generates
endpoint telemetry that is collected and
processed through the Wazuh monitoring
infrastructure.
