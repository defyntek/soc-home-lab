# Security Boundaries

## Overview

The DEFYNTEK SOC Home Lab incorporates multiple
security controls designed to reduce unauthorized
access, unintended network exposure, and operational
risks during controlled cybersecurity exercises.

## Trust Boundaries

### Physical Host

The Lenovo ThinkBook workstation serves as the
physical host and administrative platform for
the virtualized lab environment.

### Virtual Network

The dedicated VirtualBox host-only network provides
communication between the host workstation and
the three virtual machines without configured
direct external network access for the guests.

### Virtual Machines

Each virtual machine operates within its own
virtualized operating system environment and
serves a dedicated security operations role.

## Implemented Security Controls

| Control | Implementation |
|---|---|
| Disk Encryption | BitLocker on physical host |
| Boot Security | Secure Boot |
| Hardware Security | TPM 2.0 |
| Endpoint Protection | Microsoft Defender |
| Network Protection | Windows Defender Firewall |
| Network Separation | VirtualBox host-only networking |
| Access Control | Password-based authentication |
| Remote Administration | SSH |
| Dashboard Encryption | HTTPS |
| Credential Security | Default credentials changed |
| Integrity Verification | Installation image checksums |
| Recovery | Virtual machine snapshots |
| Repository Protection | Private repository and Git exclusions |

## Risk Assessment

| Risk | Current Mitigation | Remaining Limitation |
|---|---|---|
| External network exposure | Host-only networking | Host-mediated access remains possible |
| Unauthorized system access | Authentication and firewall controls | Additional access hardening required |
| Credential compromise | Default password replacement | SSH key authentication planned |
| Certificate impersonation | Manual fingerprint verification | Trusted certificate authority not implemented |
| Configuration failure | Virtual machine snapshots | Independent backups not implemented |
| Sensitive data exposure | Git exclusions and manual review | Accidental disclosure remains possible |
| Lateral movement | Guest firewall controls | No dedicated inter-VM segmentation |

## Operational Security Restrictions

- Conduct testing only against authorized lab systems.
- Do not execute live malware.
- Do not target production or external networks.
- Do not disable host security controls for testing.
- Do not publish sensitive configuration information.
- Revalidate network restrictions following changes.
- Maintain recoverable virtual machine configurations.

## Architecture Limitations

The current host-only network is not a fully isolated
security testing environment.

The physical host remains accessible through the
virtual network, and the virtual machines share
a common network segment.

The environment is suitable for controlled security
simulations but is not intended for live malware
analysis or unrestricted exploitation testing.

## Planned Security Enhancements

- Dedicated management network.
- Additional virtual network segmentation.
- SSH key-based authentication.
- Trusted internal certificate management.
- Enhanced least-privilege access controls.
- More restrictive inter-system firewall policies.
- Independent backup and recovery procedures.

## Conclusion

Security controls will be continuously evaluated
and improved as the lab evolves. Architectural
limitations and residual risks will be documented
to maintain transparency and responsible security
operations.
