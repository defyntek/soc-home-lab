# Network Segmentation Troubleshooting

## Incident Overview

| Parameter | Details |
|---|---|
| Reference ID | TRB-004 |
| Affected System | SOC-WAZUH-01 |
| Category | Network Architecture Change |
| Impact | Loss of SSH Management Connectivity |
| Resolution Status | Operational Configuration Restored |
| Segmentation Status | Deferred |
| Root Cause Status | Not Definitively Confirmed |

## Change Objective

An enhanced network architecture was
proposed to separate management traffic
from internal security monitoring and
testing activities.

The objective was to improve network
segmentation and establish more defined
security boundaries within the SOC lab.

## Original Network Architecture

The operational environment utilized a
shared VirtualBox host-only network.

| System | IP Address |
|---|---|
| Physical Host | 192.168.56.1 |
| SOC-WAZUH-01 | 192.168.56.10 |
| SOC-WIN11-01 | 192.168.56.20 |
| SOC-KALI-01 | 192.168.56.30 |

Network: 192.168.56.0/24

## Proposed Network Architecture

The proposed architecture introduced
a second virtual network interface on
the Wazuh server.

| Network | Address | Intended Purpose |
|---|---|---|
| Host-Only | 192.168.56.0/24 | Management Access |
| SOC-INTERNAL | 192.168.57.0/24 | Internal Lab Communication |

The Wazuh server was intended to operate
as a dual-homed system with connectivity
to both network segments.

The Windows and Kali virtual machines
were not migrated to the proposed
internal network.

## Proposed Architecture Diagram

```mermaid
flowchart TD
    HOST["Physical Host"]
    MGMT["Management Network<br/>192.168.56.0/24"]
    WAZUH["Dual-Homed Wazuh Server"]
    INT["SOC-INTERNAL<br/>192.168.57.0/24"]
    WIN["Windows Endpoint"]
    KALI["Kali Linux"]

    HOST --> MGMT --> WAZUH
    WAZUH --- INT
    INT -.-> WIN
    INT -.-> KALI

    classDef host fill:#334155,stroke:#64748b,color:#fff
    classDef network fill:#b45309,stroke:#f59e0b,color:#fff
    classDef siem fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef endpoint fill:#0e7490,stroke:#22d3ee,color:#fff
    classDef testing fill:#6b21a8,stroke:#a855f7,color:#fff

    class HOST host
    class MGMT,INT network
    class WAZUH siem
    class WIN endpoint
    class KALI testing
```

This diagram represents the proposed
architecture, not the final deployed
configuration.

Dashed connections represent planned
endpoint migrations that were not completed.

## Observed Symptoms

Following the introduction of the second
virtual network adapter, SSH connectivity
from the physical host to the Wazuh
server became unavailable.

The expected management connection was:

```bash
ssh wazuh-user@192.168.56.10
```

The loss of management connectivity
prevented successful validation of the
proposed architecture.

## Diagnostic Approach

Troubleshooting focused on the relationship
between VirtualBox network adapters and
Linux network interface assignments.

The following configuration areas
were investigated:

- VirtualBox adapter assignments.
- Linux interface identification.
- Network interface MAC address mapping.
- Static IP address configuration.
- Host-only network attachment.
- Internal network attachment.
- SSH management connectivity.

## Diagnostic Commands

The following commands are applicable
to network interface troubleshooting:

```bash
ip addr show
ip link show
ip route
networkctl status
```

SSH service availability can also be
reviewed using:

```bash
sudo systemctl status sshd
```

These commands support investigation of
interface assignments, network addressing,
routing, and management service availability.

## Potential Root Cause

A possible mismatch between VirtualBox
adapter assignments and Linux network
interface identification was investigated.

Changes to adapter attachments were
attempted, but successful management
connectivity was not restored within
the proposed architecture.

The definitive root cause was not
established.

## Risk Assessment

| Risk | Potential Impact |
|---|---|
| Loss of management connectivity | Reduced administrative access |
| Incorrect interface assignments | Unavailable network services |
| Configuration complexity | Increased troubleshooting effort |
| Monitoring interruption | Reduced security visibility |
| Unvalidated architecture | Operational instability |

Continuing the migration without resolving
the management connectivity issue could
have introduced additional infrastructure
and monitoring failures.

## Rollback Decision

The proposed network segmentation change
was deferred.

The Wazuh server was returned to its
previous operational host-only network
configuration.

This decision prioritized infrastructure
stability, management accessibility, and
centralized monitoring availability.

## Restored Network Configuration

| Parameter | Configuration |
|---|---|
| Network Type | Host-Only |
| Network Address | 192.168.56.0/24 |
| Wazuh IP Address | 192.168.56.10 |
| Windows IP Address | 192.168.56.20 |
| Kali IP Address | 192.168.56.30 |
| DHCP | Disabled |
| Inter-VM Segmentation | Not Implemented |

## Change Management Workflow

```mermaid
flowchart TD
    A["Propose Network Segmentation"]
    B["Introduce Additional Adapter"]
    C["Management Connectivity Failure"]
    D["Investigate Interface Assignments"]
    E["Attempt Configuration Corrections"]
    F{"Connectivity Restored?"}
    G["Continue Architecture Validation"]
    H["Defer Segmentation"]
    I["Restore Previous Configuration"]
    J["Validate Operational Environment"]
    K["Establish Recovery Points"]

    A --> B --> C --> D --> E --> F
    F -->|Yes| G
    F -->|No - Actual Outcome| H --> I --> J --> K

    classDef process fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef failure fill:#991b1b,stroke:#f87171,color:#fff
    classDef decision fill:#b45309,stroke:#f59e0b,color:#fff
    classDef success fill:#166534,stroke:#22c55e,color:#fff

    class A,B,D,E,G process
    class C failure
    class F,H decision
    class I,J,K success
```

## Post-Rollback Validation

| Validation Activity | Result |
|---|---|
| Host-to-Wazuh SSH connectivity | Passed |
| Wazuh HTTPS dashboard access | Passed |
| Windows Wazuh Agent connectivity | Active |
| Sysmon-related alert visibility | Verified |
| Kali-to-Wazuh connectivity | Passed |
| Kali-to-Windows connectivity | Passed |
| Lab-ready snapshots | Created |

## Lessons Learned

- Validate management connectivity before
  migrating dependent systems.
- Document network interface assignments
  before introducing additional adapters.
- Implement infrastructure changes incrementally.
- Establish recovery points before major changes.
- Avoid unnecessary architectural complexity.
- Define rollback criteria before implementation.
- Revalidate monitoring after infrastructure changes.
- Distinguish proposed architecture from
  successfully implemented architecture.

## Future Recommendations

- Establish explicit interface-to-MAC mappings.
- Document management and monitoring traffic flows.
- Develop a staged network migration plan.
- Maintain console access during network changes.
- Define firewall policies for each network segment.
- Verify management access before endpoint migration.
- Perform controlled segmentation validation.
- Document successful implementation before
  adopting the enhanced architecture.

## Final Status

Operational configuration restored.

The original host-only network architecture
was successfully restored and validated.

Network segmentation remains a planned
security enhancement rather than an
implemented security capability.

The definitive cause of the management
connectivity failure remains unconfirmed.
