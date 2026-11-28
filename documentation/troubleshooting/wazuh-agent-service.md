# Wazuh Agent Service Troubleshooting

## Incident Overview

| Parameter | Details |
|---|---|
| Reference ID | TRB-002 |
| Affected System | SOC-WIN11-01 |
| Affected Service | WazuhSvc |
| Category | Endpoint Monitoring |
| Impact | Potential Interruption of Security Telemetry |
| Resolution Status | Resolved |
| Root Cause Status | Not Definitively Confirmed |

## Problem Description

Following the configuration of Sysmon event
collection within the Wazuh Agent, an attempt
to restart the agent service using PowerShell
was unsuccessful.

Successful service reinitialization was required
to apply the updated configuration and validate
centralized endpoint telemetry collection.

## Observed Symptoms

- Wazuh Agent restart command failed.
- Updated event collection required validation.
- Continued endpoint monitoring needed confirmation.

## Configuration Context

The Wazuh Agent configuration file was located at:

`C:\Program Files (x86)\ossec-agent\ossec.conf`

The following configuration was added to enable
Sysmon event channel collection:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

## Initial Restart Attempt

The following PowerShell command was executed:

```powershell
Restart-Service -Name WazuhSvc
```

The restart operation was unsuccessful.

The exact cause of the restart failure
was not definitively established.

## Potential Causes

The following conditions represent possible
causes of service restart failures:

- Service transition or timing issues.
- Service control operation failure.
- Configuration-related errors.
- Insufficient administrative permissions.

These conditions represent potential causes
rather than confirmed findings.

## Corrective Actions

An alternative service management procedure
was performed using separate stop and start
operations.

### Stop the Wazuh Agent

```powershell
Stop-Service -Name WazuhSvc
```

### Start the Wazuh Agent

```powershell
Start-Service -Name WazuhSvc
```

### Verify Service Status

```powershell
Get-Service -Name WazuhSvc
```

The separate stop and start operations
successfully restored the agent to a
running state.

## Agent Diagnostic Logs

The Wazuh Agent diagnostic log is located at:

`C:\Program Files (x86)\ossec-agent\ossec.log`

The following PowerShell command can be used
to inspect recent diagnostic log entries:

```powershell
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 50
```

Diagnostic logs confirmed that the agent
was monitoring the Microsoft Sysmon
operational event channel.

## Centralized Monitoring Validation

The Wazuh Dashboard was used to verify
endpoint connectivity and Sysmon-related
security alert visibility.

| Parameter | Value |
|---|---|
| Agent Name | SOC-WIN11-01 |
| Agent ID | 001 |
| Agent IP Address | 192.168.56.20 |
| Manager IP Address | 192.168.56.10 |
| Communication Port | TCP 1514 |
| Agent Status | Active |

The following Threat Hunting query was used:

```text
agent.name:"SOC-WIN11-01" AND data.win.system.providerName:"Microsoft-Windows-Sysmon"
```

Sysmon-related alerts were successfully
observed within the centralized monitoring
environment.

## Troubleshooting Workflow

```mermaid
flowchart TD
    A["Agent Restart Failure"]
    B["Review Service Status"]
    C["Stop Wazuh Agent"]
    D["Start Wazuh Agent"]
    E{"Service Running?"}
    F["Review Agent Diagnostic Logs"]
    G["Validate Sysmon Event Collection"]
    H["Verify Wazuh Dashboard Alerts"]
    I["Document Resolution"]
    J["Continue Service Diagnostics"]

    A --> B --> C --> D --> E
    E -->|Yes| F --> G --> H --> I
    E -->|No| J --> B

    classDef failure fill:#991b1b,stroke:#f87171,color:#fff
    classDef process fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef decision fill:#b45309,stroke:#f59e0b,color:#fff
    classDef success fill:#166534,stroke:#22c55e,color:#fff

    class A failure
    class B,C,D,F,G,J process
    class E decision
    class H,I success
```

## Post-Resolution Validation

| Validation Activity | Result |
|---|---|
| Agent stop operation | Passed |
| Agent start operation | Passed |
| Agent service status | Running |
| Manager connectivity | Verified |
| Dashboard agent status | Active |
| Sysmon event channel monitoring | Verified |
| Centralized alert visibility | Passed |

## Recovery Point

Following successful endpoint monitoring
validation, the following snapshot was created:

`SOC-WIN11-01-Monitored-v1`

This snapshot preserves the operational
Wazuh Agent and Sysmon integration baseline.

## Lessons Learned

- Verify service status after configuration changes.
- Consider alternative service management procedures.
- Review diagnostic logs before assuming a root cause.
- Validate both local and centralized monitoring.
- Distinguish service availability from telemetry delivery.
- Establish recovery points after successful validation.

## Preventive Recommendations

- Preserve configuration backups before modifications.
- Validate XML configuration changes.
- Record service errors and timestamps.
- Monitor agent connectivity and service health.
- Document configuration changes and recovery procedures.
- Develop automated agent health checks.

## Final Status

Resolved.

The Wazuh Agent successfully resumed operation,
monitored the Sysmon event channel, and delivered
telemetry that resulted in observable security
alerts within the Wazuh Dashboard.

The original service restart failure root cause
remains unconfirmed.
