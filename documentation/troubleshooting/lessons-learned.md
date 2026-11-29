# SOC Home Lab Lessons Learned

## Overview

The development of the DEFYNTEK SOC Home Lab
provided practical experience in virtualized
infrastructure, network administration,
endpoint security, centralized monitoring,
and technical troubleshooting.

This document summarizes lessons learned
throughout the planning, implementation,
troubleshooting, and validation processes.

## 1. Infrastructure and Virtualization

### Knowledge Developed

- Virtual machine deployment and configuration.
- Virtual CPU and memory resource allocation.
- Virtual disk management.
- UEFI firmware configuration.
- Secure Boot and virtual TPM implementation.
- Virtual network adapter configuration.
- Snapshot-based configuration recovery.

### Key Lessons

Infrastructure planning must account for
available physical resources, operating
system requirements, and workload demands.

Virtualization compatibility issues should
be investigated systematically without
unnecessarily weakening host security controls.

## 2. Network Administration

### Knowledge Developed

- IPv4 addressing and subnet configuration.
- Static IP address assignment.
- Host-only virtual networking.
- Network routing and default gateways.
- TCP and ICMP connectivity testing.
- Linux network interface configuration.
- Windows Firewall rule implementation.

### Key Lessons

Accurate IP addressing and subnet membership
are fundamental to reliable network communication.

A failed ICMP test does not necessarily
indicate that a system or service is unavailable.

Protocol-specific testing provides more
meaningful information when investigating
application connectivity.

Network segmentation requires careful planning,
interface identification, and incremental
validation.

## 3. Security Information and Event Management

### Knowledge Developed

- Wazuh SIEM infrastructure deployment.
- Wazuh Manager and Indexer functionality.
- Filebeat service integration.
- Wazuh Dashboard administration.
- Endpoint agent enrollment.
- Centralized security alert monitoring.
- Security event filtering and querying.

### Key Lessons

SIEM availability depends on multiple
interconnected services.

A functioning dashboard does not independently
confirm that endpoint telemetry is being
collected and processed correctly.

Monitoring validation must include service
availability, agent connectivity, event
collection, and centralized alert visibility.

SIEM service startup failures should be
investigated using service status and timeout
diagnostics before modifying configuration.

Successful service recovery does not necessarily
establish the underlying root cause.


## 4. Endpoint Security and Telemetry

### Knowledge Developed

- Windows endpoint security configuration.
- Microsoft Defender and Firewall management.
- Microsoft Sysmon deployment.
- Windows Event Viewer navigation.
- XML-based event collection configuration.
- Process creation telemetry.
- Wazuh Agent service administration.

### Key Lessons

Endpoint telemetry provides visibility into
system activity but does not independently
prevent malicious behavior.

A running monitoring agent does not guarantee
successful event delivery.

Alert severity must be evaluated alongside
event context, supporting evidence, and
observed system behavior.

Not every security alert represents a
confirmed security incident.

## 5. System Hardening

### Knowledge Developed

- Secure Boot configuration.
- BitLocker drive encryption.
- Password rotation.
- SSH host fingerprint verification.
- HTTPS certificate fingerprint verification.
- Installation media checksum verification.
- Restricted virtual machine integration features.
- Scoped firewall exceptions.

### Key Lessons

Security controls should be preserved
throughout infrastructure troubleshooting.

Installation media integrity verification
reduces the risk of using corrupted or
unexpected installation files.

Manual certificate fingerprint verification
does not replace a properly configured
trusted certificate infrastructure.

Effective security requires multiple
complementary layers of protection.

## 6. Technical Troubleshooting

### Knowledge Developed

- Problem identification.
- Configuration review.
- Potential root cause assessment.
- Corrective action implementation.
- Service diagnostic log review.
- Post-resolution validation.
- Technical uncertainty documentation.

### Troubleshooting Methodology

1. Identify the problem.
2. Establish a theory of probable cause.
3. Test the theory to determine the cause.
4. Establish a plan of action and identify
   potential effects.
5. Implement the solution.
6. Verify full system functionality and
   implement preventive measures where applicable.
7. Document findings, actions, and outcomes.

### Key Lessons

Successful corrective action does not
necessarily establish a definitive root cause.

Technical conclusions should be supported
by observable evidence rather than assumptions.

Unconfirmed findings should be clearly
identified within troubleshooting records.

## 7. Change Management and Recovery

### Knowledge Developed

- Configuration baseline establishment.
- Snapshot creation and management.
- Infrastructure change assessment.
- Configuration rollback.
- Post-change operational validation.
- Technical change documentation.

### Key Lessons

Infrastructure changes should be implemented
incrementally with defined validation criteria.

Recovery points should be established before
significant configuration changes.

Returning to a stable configuration may be
the appropriate decision when a proposed
change introduces unacceptable uncertainty.

Virtual machine snapshots are not substitutes
for independent backups.

## 8. Version Control and Documentation

### Knowledge Developed

- Git repository initialization and cloning.
- Local and remote repository management.
- Git staging and commit workflows.
- GitHub repository organization.
- Markdown technical documentation.
- Mermaid architecture diagrams.
- Git exclusion policies.
- Documentation quality assurance.

### Key Lessons

Meaningful commit messages improve
configuration and documentation traceability.

Technical documentation should distinguish
implemented, validated, proposed, and
unconfirmed capabilities.

Sensitive information must be reviewed
before committing or publishing files.

Git exclusion policies reduce accidental
exposure but do not guarantee that sensitive
information cannot enter repository history.

## 9. Professional Security Practices

The following professional practices were
applied throughout the project:

- Evidence-based technical decision-making.
- Structured troubleshooting.
- Security-conscious configuration management.
- Operational risk assessment.
- Least-privilege principles.
- Controlled security testing.
- Technical documentation and reporting.
- Transparent acknowledgment of limitations.
- Continuous learning and improvement.

## 10. Troubleshooting Case Summary

| Reference | Technical Challenge | Outcome |
|---|---|---|
| TRB-001 | Windows VM installation failure | Resolved |
| TRB-002 | Wazuh Agent restart failure | Resolved |
| TRB-003 | Network connectivity and firewall restrictions | Resolved |
| TRB-004 | Network segmentation and management connectivity failure | Rolled Back 
| TRB-005 | Wazuh Manager startup timeout | Resolved ||
| VAL-001 | Infrastructure operational validation | Completed |

## 11. Areas for Continued Development

| Domain | Development Objective |
|---|---|
| Security Operations | Alert triage and investigation |
| Detection Engineering | Custom Wazuh detection rules |
| Incident Response | Investigation and response simulations |
| Threat Hunting | Security event correlation |
| Network Security | Segmentation and traffic analysis |
| Linux Administration | System hardening and monitoring |
| Security Automation | Python and PowerShell scripting |
| Identity Security | SSH key-based authentication |
| Infrastructure Security | Trusted certificate management |
| Disaster Recovery | Independent backups and restoration testing |
| Cloud Security | Future cloud monitoring integration |

## 12. Project Reflection

The SOC home lab implementation established
a practical foundation for developing
security operations competencies.

The project provided opportunities to apply
networking, operating system administration,
virtualization, and cybersecurity concepts
within a functional monitoring environment.

Technical challenges reinforced the importance
of systematic troubleshooting, evidence-based
conclusions, configuration management, and
operational validation.

The next stage of development will focus
on applying this infrastructure to controlled
security investigations, threat detection,
incident response, and security automation.

## Conclusion

The DEFYNTEK SOC Home Lab represents an
ongoing technical development initiative.

Infrastructure deployment and initial
validation have established the foundation
for continued hands-on cybersecurity
development.

Future project milestones will expand
practical security operations capabilities
through documented investigations,
detection engineering, and automation.
