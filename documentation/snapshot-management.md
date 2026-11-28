# Virtual Machine Snapshot Management

## Overview

VirtualBox snapshots provide configuration
recovery points within the DEFYNTEK SOC Home Lab.

Snapshots were established at significant
implementation milestones to support recovery,
configuration management, troubleshooting,
and repeatable security testing.

## Snapshot Management Objectives

- Preserve validated system configurations.
- Reduce recovery time following configuration failures.
- Establish consistent security testing baselines.
- Support controlled infrastructure changes.
- Enable repeatable security investigation exercises.
- Reduce unnecessary virtual machine rebuilding.

## Snapshot Naming Convention

The following naming convention was established:

`SOC-[SYSTEM]-[MILESTONE]-v[VERSION]`

| Component | Description |
|---|---|
| SOC | Security Operations Center environment |
| SYSTEM | Virtual machine identifier |
| MILESTONE | Configuration or implementation stage |
| VERSION | Recovery point version number |

## Snapshot Inventory

### Wazuh SIEM Server

| Snapshot | Purpose |
|---|---|
| SOC-WAZUH-01-Baseline-v1 | Initial operational SIEM configuration |
| SOC-WAZUH-01-LabReady-v1 | Validated lab-ready configuration |

### Windows Endpoint

| Snapshot | Purpose |
|---|---|
| SOC-WIN11-01-Baseline-v1 | Initial Windows configuration |
| SOC-WIN11-01-Network-v1 | Validated network configuration |
| SOC-WIN11-01-Monitored-v1 | Wazuh and Sysmon integration |
| SOC-WIN11-01-PreSegmentation-v1 | Recovery point before network changes |
| SOC-WIN11-01-LabReady-v1 | Validated lab-ready configuration |

### Kali Linux

| Snapshot | Purpose |
|---|---|
| SOC-KALI-01-Baseline-v1 | Initial security testing configuration |
| SOC-KALI-01-LabReady-v1 | Validated lab-ready configuration |

## Snapshot Creation Procedure

The following procedure establishes a consistent
approach to creating recovery points:

1. Complete the intended configuration milestone.
2. Verify operating system functionality.
3. Validate relevant security controls.
4. Verify required network connectivity.
5. Gracefully shut down the virtual machine.
6. Open VirtualBox Snapshot Manager.
7. Create a named snapshot.
8. Document the snapshot purpose.
9. Confirm successful snapshot creation.

## Configuration Recovery Procedure

The following recovery workflow is established
for future configuration failures:

1. Identify the affected virtual machine.
2. Document the failure and relevant symptoms.
3. Preserve necessary investigation evidence.
4. Identify an appropriate recovery snapshot.
5. Shut down the affected virtual machine.
6. Restore the selected recovery point.
7. Start the virtual machine.
8. Revalidate operating system functionality.
9. Revalidate network and security configurations.
10. Document recovery results.

Snapshot restoration may discard configuration
changes and data created after the selected
recovery point.

## Change Management Workflow

```mermaid
flowchart TD
    A["Identify Configuration Change"]
    B["Assess Risk and Impact"]
    C["Create Recovery Snapshot"]
    D["Implement Change"]
    E["Validate Configuration"]
    F{"Validation Successful?"}
    G["Document Successful Change"]
    H["Preserve Evidence and Restore"]
    I["Revalidate System"]
    J["Establish New Recovery Point"]

    A --> B --> C --> D --> E --> F
    F -->|Yes| G --> J
    F -->|No| H --> I

    classDef process fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef decision fill:#b45309,stroke:#f59e0b,color:#fff
    classDef success fill:#166534,stroke:#22c55e,color:#fff
    classDef recovery fill:#991b1b,stroke:#f87171,color:#fff

    class A,B,C,D,E process
    class F decision
    class G,J success
    class H,I recovery
```

## Final Lab-Ready Recovery Points

| Virtual Machine | Snapshot | Status |
|---|---|---|
| SOC-WAZUH-01 | SOC-WAZUH-01-LabReady-v1 | Created |
| SOC-WIN11-01 | SOC-WIN11-01-LabReady-v1 | Created |
| SOC-KALI-01 | SOC-KALI-01-LabReady-v1 | Created |

These recovery points were established following
the final infrastructure validation process.

## Security Considerations

- Snapshots may contain sensitive system information.
- Snapshots may preserve credentials and security logs.
- Snapshot files must remain outside public repositories.
- Recovery operations may affect investigation evidence.
- Restored systems may require security updates.
- Restored agent configurations may require revalidation.
- Recovery points must be managed to control disk usage.

## Snapshot Limitations

Virtual machine snapshots are not independent
backups.

Snapshots depend on the underlying virtual
machine storage and may be affected by host
storage failure, corruption, or accidental deletion.

Successful snapshot creation does not independently
verify successful restoration.

## Planned Recovery Enhancements

- Independent virtual machine backups.
- Scheduled recovery validation exercises.
- Backup integrity verification.
- Documented recovery time objectives.
- Documented recovery point objectives.
- Snapshot retention and storage management policies.

## Implementation Status

Snapshot creation completed.

Recovery points have been established across
all three virtual machines.

Independent backup implementation and formal
snapshot restoration testing remain future
development objectives.
