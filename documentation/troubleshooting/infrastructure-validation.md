# SOC Home Lab Infrastructure Validation Report

## Report Overview

| Parameter | Details |
|---|---|
| Reference ID | VAL-001 |
| Project | DEFYNTEK SOC Home Lab |
| Assessment Type | Infrastructure Validation |
| Environment | Virtualized Security Operations Center |
| Validation Scope | Infrastructure, Networking, Security, and Monitoring |
| Overall Status | Operational |
| Assessment Outcome | Ready for Controlled SOC Exercises |

## Executive Summary

The DEFYNTEK SOC Home Lab underwent
infrastructure and operational validation
following the deployment of its core
virtualized security components.

Validation activities focused on system
availability, network communication,
endpoint protection, centralized security
monitoring, telemetry collection, and
configuration recovery readiness.

The environment successfully demonstrated
the core capabilities required to begin
controlled security investigations and
detection engineering exercises.

## Validation Objectives

- Verify physical workstation readiness.
- Validate virtual machine functionality.
- Confirm internal network communication.
- Verify endpoint security controls.
- Confirm centralized SIEM availability.
- Validate endpoint agent communication.
- Verify Sysmon telemetry collection.
- Establish configuration recovery points.
- Identify remaining infrastructure limitations.

## Assessment Scope

| System | Function |
|---|---|
| Lenovo ThinkBook 16 Gen 8 | Physical Host |
| SOC-WAZUH-01 | Centralized SIEM |
| SOC-WIN11-01 | Monitored Windows Endpoint |
| SOC-KALI-01 | Security Testing Platform |

## Physical Workstation Validation

| Validation Activity | Result |
|---|---|
| Hardware resource availability | Passed |
| Windows 11 Pro deployment | Passed |
| Hardware virtualization | Enabled |
| Secure Boot | Enabled |
| TPM 2.0 | Available |
| BitLocker encryption | Enabled |
| Microsoft Defender | Enabled |
| Windows Firewall | Enabled |
| Development environment | Operational |
| VirtualBox installation | Operational |

## Virtual Infrastructure Validation

| Validation Activity | Result |
|---|---|
| Wazuh virtual machine startup | Passed |
| Windows virtual machine startup | Passed |
| Kali virtual machine startup | Passed |
| Virtual CPU allocation | Configured |
| Virtual memory allocation | Configured |
| Virtual disk configuration | Configured |
| Host-only network attachment | Verified |
| Shared clipboard restrictions | Configured |
| Drag-and-drop restrictions | Configured |
| Shared folder restrictions | Configured |

## Wazuh Service Validation

The following core Wazuh services were
verified during infrastructure deployment:

| Service | Observed Status |
|---|---|
| Wazuh Manager | Active |
| Wazuh Indexer | Active |
| Wazuh Dashboard | Active |
| Filebeat | Active |

Service verification commands:

```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
sudo systemctl status filebeat
```

Filebeat output connectivity was validated
using:

```bash
sudo filebeat test output
```

The output connectivity test completed
successfully.

## Network Connectivity Validation

| Source | Destination | Protocol | Result |
|---|---|---|---|
| Physical Host | Wazuh | SSH / TCP 22 | Passed |
| Physical Host | Wazuh | HTTPS / TCP 443 | Passed |
| Windows | Wazuh | TCP 1514 | Passed |
| Windows | Wazuh | TCP 1515 | Passed |
| Kali | Wazuh | ICMPv4 | Passed |
| Kali | Windows | ICMPv4 | Passed |
| Wazuh | Windows | ICMPv4 | Passed |

## External Connectivity Validation

| Validation Activity | Result |
|---|---|
| Windows external IPv4 ping | Unsuccessful as intended |
| Kali external IPv4 ping | Unsuccessful as intended |
| Windows default IPv4 route | Absent |
| Windows default IPv6 route | Absent |
| Kali default IPv4 route | Absent |
| Kali default IPv6 route | Absent |
| Persistent NAT connectivity | Disabled |
| Bridged networking | Not Configured |

These results support the intended
host-only network configuration.

They do not establish complete isolation
from the physical host or between virtual
machines.

## Endpoint Security Validation

| Security Control | Observed Status |
|---|---|
| Windows Defender | Enabled |
| Windows Defender Firewall | Enabled |
| Scoped ICMPv4 firewall rules | Configured |
| Windows Secure Boot | Enabled |
| Virtual TPM 2.0 | Configured |
| Wazuh Agent | Active |
| Microsoft Sysmon | Running |

## Wazuh Agent Validation

| Parameter | Observed Value |
|---|---|
| Agent Name | SOC-WIN11-01 |
| Agent ID | 001 |
| Agent IP Address | 192.168.56.20 |
| Manager IP Address | 192.168.56.10 |
| Agent Service | WazuhSvc |
| Agent Service Status | Running |
| Dashboard Agent Status | Active |

Agent service availability can be verified
using:

```powershell
Get-Service -Name WazuhSvc
```

## Security Telemetry Validation

Controlled Windows process activity was
generated to validate the endpoint
monitoring pipeline.

The following commands were executed:

```powershell
whoami.exe
ipconfig.exe /all
net.exe user
```

These commands provided benign process
execution activity for telemetry testing.

The following Wazuh Threat Hunting query
was used:

```text
agent.name:"SOC-WIN11-01" AND data.win.system.providerName:"Microsoft-Windows-Sysmon"
```

Sysmon-related alerts were successfully
observed within the Wazuh Dashboard.

## Telemetry Validation Results

| Validation Activity | Result |
|---|---|
| Sysmon service availability | Passed |
| Windows process activity generation | Passed |
| Sysmon Event ID 1 visibility | Verified |
| Wazuh event channel monitoring | Verified |
| Endpoint agent connectivity | Passed |
| Centralized alert visibility | Passed |
| Fresh alert generation | Verified |

## Validated Security Monitoring Pipeline

```mermaid
flowchart TD
    A["Controlled Windows Activity"]
    B["Microsoft Sysmon"]
    C["Windows Event Logs"]
    D["Wazuh Agent"]
    E["Wazuh Manager"]
    F["Filebeat"]
    G["Wazuh Indexer"]
    H["Wazuh Dashboard"]
    I["SOC Analyst Review"]

    A --> B --> C --> D
    D -->|TCP 1514| E
    E -->|Generated Alerts| F --> G
    H -->|Queries| G
    G -.->|Query Results| H
    H --> I

    classDef endpoint fill:#0e7490,stroke:#22d3ee,color:#fff
    classDef siem fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef analyst fill:#334155,stroke:#64748b,color:#fff

    class A,B,C,D endpoint
    class E,F,G,H siem
    class I analyst
```

## Security Testing Platform Validation

The following tools were verified as
available within the Kali Linux environment:

| Tool | Validation Status |
|---|---|
| Nmap | Available |
| Wireshark | Available |
| Metasploit Framework | Available |
| Burp Suite | Available |
| Hydra | Available |
| tcpdump | Available |

Tool availability and version verification
were completed.

Comprehensive operational testing of these
tools remains part of future controlled
security exercises.

## Recovery Readiness

| Virtual Machine | Recovery Snapshot | Status |
|---|---|---|
| Wazuh | SOC-WAZUH-01-LabReady-v1 | Created |
| Windows | SOC-WIN11-01-LabReady-v1 | Created |
| Kali | SOC-KALI-01-LabReady-v1 | Created |

All three final lab-ready recovery
snapshots were established.

Formal restoration testing and independent
backup implementation remain outstanding.

## Outstanding Findings

| Finding | Status |
|---|---|
| Windows endpoint activation | Pending |
| Dedicated network segmentation | Deferred |
| SSH key-based authentication | Planned |
| Trusted certificate infrastructure | Planned |
| Independent virtual machine backups | Planned |
| Formal snapshot restoration testing | Planned |
| Comprehensive detection coverage testing | Planned |
| Custom detection rule development | Planned |
| Post-update Windows monitoring revalidation | Not Recorded |

## Operational Readiness Assessment

| Capability | Assessment |
|---|---|
| Infrastructure Availability | Ready |
| Internal Network Communication | Ready |
| Centralized Security Monitoring | Ready |
| Windows Endpoint Telemetry | Ready |
| Controlled Security Testing | Ready with Limitations |
| Security Investigation Exercises | Ready |
| Detection Engineering Exercises | Ready |
| Independent Disaster Recovery | Not Implemented |
| Live Malware Analysis | Out of Scope |

## Assessment Limitations

This report consolidates previously
observed implementation and validation
results rather than a continuous
infrastructure health assessment.

Successful infrastructure validation
does not establish comprehensive
threat detection effectiveness.

The environment is not intended for
production workloads or live malware
execution.

Formal penetration testing, comprehensive
security control assessments, and
disaster recovery exercises have not
been completed.

## Final Assessment

The DEFYNTEK SOC Home Lab successfully
demonstrated operational infrastructure,
internal network communication, centralized
security monitoring, and Windows endpoint
telemetry collection.

The environment is suitable for beginning
controlled SOC analyst investigations,
security event analysis, detection
engineering, and incident response
simulations within its documented
security boundaries.
