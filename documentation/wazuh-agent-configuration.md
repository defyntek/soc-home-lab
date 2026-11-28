# Wazuh Agent Configuration

## Overview

The Wazuh Agent provides centralized security
monitoring for the Windows endpoint within
the DEFYNTEK SOC Home Lab.

The agent collects configured endpoint events
and forwards security telemetry to the Wazuh
Manager for analysis and alert generation.

## Agent Specifications

| Parameter | Configuration |
|---|---|
| Monitored Endpoint | SOC-WIN11-01 |
| Operating System | Windows 11 Pro |
| Agent Name | SOC-WIN11-01 |
| Agent ID | 001 |
| Agent Group | default |
| Endpoint IP Address | 192.168.56.20 |
| Manager IP Address | 192.168.56.10 |
| Communication Protocol | TCP |
| Communication Port | 1514 |
| Enrollment Port | 1515 |
| Windows Service | WazuhSvc |
| Agent Status at Validation | Active |

## Agent Deployment Procedure

1. Accessed the Wazuh Dashboard.
2. Navigated to the agent deployment interface.
3. Selected the Windows installation package.
4. Specified the Wazuh Manager IP address.
5. Configured the agent name.
6. Assigned the agent to the default group.
7. Installed the Wazuh Agent MSI package.
8. Started the Wazuh Agent service.
9. Verified successful agent enrollment.
10. Confirmed active agent status in the dashboard.

## Communication Architecture

```mermaid
flowchart LR
    WIN["SOC-WIN11-01"]
    AGENT["Wazuh Agent"]
    MGR["Wazuh Manager"]

    WIN --> AGENT
    AGENT -->|TCP 1514 - Event Forwarding| MGR
    AGENT -.->|TCP 1515 - Enrollment| MGR

    classDef endpoint fill:#0e7490,stroke:#22d3ee,color:#fff
    classDef siem fill:#1e40af,stroke:#60a5fa,color:#fff

    class WIN,AGENT endpoint
    class MGR siem
```

TCP port 1515 supports agent enrollment.

TCP port 1514 supports ongoing agent-to-manager
communication and event forwarding.

## Network Connectivity Verification

The following PowerShell commands were used
to validate connectivity to the Wazuh Manager:

```powershell
Test-NetConnection 192.168.56.10 -Port 1514
Test-NetConnection 192.168.56.10 -Port 1515
```

Both TCP connectivity tests were successful.

## Agent Service Management

The Wazuh Agent operates as a Windows service.

Service status verification:

```powershell
Get-Service -Name WazuhSvc
```

Service startup:

```powershell
Start-Service -Name WazuhSvc
```

Service restart:

```powershell
Restart-Service -Name WazuhSvc
```

If the restart operation is unsuccessful,
the service can be stopped and started separately
from an elevated PowerShell session.

```powershell
Stop-Service -Name WazuhSvc
Start-Service -Name WazuhSvc
```

The agent service was confirmed running
during implementation validation.

## Agent Configuration Files

The Wazuh Agent installation directory is:

`C:\Program Files (x86)\ossec-agent\`

| File | Purpose |
|---|---|
| ossec.conf | Agent configuration |
| ossec.log | Agent operational and diagnostic logs |
| client.keys | Agent authentication information |

Agent authentication information must not
be published or included in version control.

## Endpoint Event Collection

The agent was configured to collect events
from the Microsoft Sysmon operational channel.

The configuration was added to the agent's
ossec.conf file.

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Following the configuration change, the agent
service was restarted using separate stop
and start operations.

Agent diagnostic logs confirmed that the
Sysmon event channel was being monitored.

## Dashboard Validation

The Wazuh Dashboard was used to verify
the following agent information:

- Agent name: SOC-WIN11-01
- Agent ID: 001
- Agent IP address: 192.168.56.20
- Agent status: Active
- Security alert visibility

The following query was used within
the Wazuh Threat Hunting interface:

```text
agent.name:"SOC-WIN11-01" AND data.win.system.providerName:"Microsoft-Windows-Sysmon"
```

Sysmon-related alerts were successfully
identified through the dashboard.

## Security Considerations

- Agent communication remains within the lab network.
- Windows Defender Firewall remains enabled.
- Agent authentication information is protected.
- Raw configuration files containing sensitive
  information are excluded from public documentation.
- Persistent external network access is disabled.
- Published evidence must be sanitized.

## Implementation Validation

| Validation Activity | Result |
|---|---|
| Agent package installation | Passed |
| Manager connectivity | Passed |
| Agent enrollment | Passed |
| Agent service availability | Passed |
| Dashboard agent visibility | Passed |
| Agent active status | Verified |
| Sysmon event channel collection | Passed |
| Centralized alert visibility | Passed |

## Known Limitations

The current deployment monitors one Windows
endpoint.

Additional Linux endpoints and centralized
agent configuration policies are planned
for future lab development.

Successful agent enrollment and alert visibility
do not establish comprehensive threat detection
coverage.

## Implementation Status

Operational.

The Wazuh Agent successfully collects configured
endpoint security events and forwards telemetry
to the centralized Wazuh SIEM platform.
