# DEFYNTEK | SOC Home Lab

**Detect. Defend. Engineer.**

Security Operations | Threat Detection | Incident Response

---

## Project Overview

The DEFYNTEK SOC Home Lab is a virtualized Security
Operations Center environment designed to develop
practical cybersecurity skills through hands-on
security monitoring, threat detection, security
investigations, and incident response simulations.

The environment integrates Wazuh SIEM, Microsoft
Sysmon, Windows 11, and Kali Linux within a controlled
virtual network using Oracle VirtualBox.

This project bridges foundational cybersecurity
knowledge with practical security operations through
technical implementation, security telemetry analysis,
detection engineering, and structured investigations.

## Project Status

| Milestone | Status |
|---|---|
| Host Workstation Preparation | Completed |
| Virtual Infrastructure Deployment | Completed |
| Network Configuration | Completed |
| Wazuh SIEM Deployment | Completed |
| Windows Endpoint Monitoring | Completed |
| Sysmon Telemetry Integration | Completed |
| Infrastructure Validation | Completed |
| Architecture Documentation | Completed |
| Technical Implementation Documentation | Completed |
| Troubleshooting Documentation | Completed |
| Security Investigations | Planned |
| Detection Engineering | Planned |
| Incident Response Simulations | Planned |
| Security Automation | Planned |


---


## Project Objectives

The primary objective of this project is to develop
practical Security Operations Center (SOC) capabilities
through the implementation and operation of a controlled
cybersecurity lab environment.

### Core Objectives

- Build and maintain a virtualized SOC infrastructure.
- Deploy and configure a centralized SIEM platform.
- Collect and analyze endpoint security telemetry.
- Develop security alert triage and investigation skills.
- Identify and analyze suspicious system activity.
- Develop and validate custom detection rules.
- Conduct controlled incident response simulations.
- Apply the MITRE ATT&CK framework to security investigations.
- Develop security automation through scripting.
- Maintain professional technical documentation and reporting.

---


## Lab Environment and Hardware

### Host Workstation

The SOC lab operates on a dedicated Lenovo ThinkBook
workstation configured for virtualization, security
monitoring, and hands-on cybersecurity development.

| Component | Specification |
|---|---|
| Manufacturer | Lenovo |
| Model | ThinkBook 16 Gen 8 |
| Processor | Intel Core Ultra 7 255H |
| Memory | 32 GB DDR5 |
| Storage | 1 TB NVMe SSD |
| Operating System | Windows 11 Pro |
| Hypervisor | Oracle VirtualBox |
| Virtualization | Intel VT-x and VT-d |

### Virtual Machine Configuration

| Virtual Machine | Operating System | vCPU | RAM |
|---|---|---:|---:|
| SOC-WAZUH-01 | Amazon Linux 2023 | 4 | 10240 MB |
| SOC-WIN11-01 | Windows 11 Pro | 4 | 6144 MB |
| SOC-KALI-01 | Kali Linux | 2 | 4096 MB |

### Infrastructure Roles

| Virtual Machine | Primary Function |
|---|---|
| SOC-WAZUH-01 | Centralized SIEM and security monitoring |
| SOC-WIN11-01 | Monitored endpoint and security telemetry generation |
| SOC-KALI-01 | Controlled security testing and attack simulation |

### Resource Allocation

Virtual machine resources are allocated to support
simultaneous security monitoring, endpoint activity,
and controlled security testing while maintaining
sufficient resources for the host operating system.

---


## Technology Stack

The DEFYNTEK SOC Home Lab integrates security monitoring,
endpoint telemetry, network analysis, virtualization,
and development tools to support practical cybersecurity
operations.

### Security Monitoring and Detection

| Technology | Purpose |
|---|---|
| Wazuh SIEM | Centralized security monitoring and alert analysis |
| Wazuh Agent | Endpoint security telemetry collection |
| Microsoft Sysmon | Detailed Windows system activity monitoring |
| Windows Event Viewer | Windows security event analysis |

### Network Analysis and Security Testing

| Technology | Purpose |
|---|---|
| Nmap | Network discovery and service enumeration |
| Wireshark | Network packet capture and analysis |
| tcpdump | Command-line network traffic analysis |
| Metasploit Framework | Controlled security testing |
| Burp Suite | Web application security testing |
| Hydra | Controlled authentication security testing |

### Infrastructure and Operating Systems

| Technology | Purpose |
|---|---|
| Oracle VirtualBox | Virtual machine management |
| Amazon Linux 2023 | Wazuh SIEM server operating system |
| Windows 11 Pro | Monitored endpoint and host workstation |
| Kali Linux | Security testing environment |
| OpenSSH | Secure remote server administration |

### Development and Version Control

| Technology | Purpose |
|---|---|
| Visual Studio Code | Code development and technical documentation |
| Git | Version control |
| GitHub | Project documentation and portfolio management |
| Markdown | Technical documentation formatting |
| Python 3 | Security automation and log analysis |
| PowerShell | Windows administration and automation |
| Bash | Linux administration and automation |

### Security Controls

| Technology | Purpose |
|---|---|
| Microsoft Defender | Endpoint protection |
| Windows Defender Firewall | Host and endpoint network protection |
| BitLocker | Host workstation disk encryption |
| Secure Boot | Boot integrity protection |
| TPM 2.0 | Hardware-backed security |

### Implementation Note

Core infrastructure and security monitoring technologies
have been deployed and validated. Security testing tools
are available within the lab, with practical exercises
and automation development planned for subsequent phases.

---


## Network Architecture

### Network Design

The DEFYNTEK SOC Home Lab utilizes a dedicated
VirtualBox host-only network to support communication
between virtual machines and the host workstation
without direct external network connectivity.

### Network Configuration

| Parameter | Configuration |
|---|---|
| Network Type | Host-Only |
| Network Address | 192.168.56.0/24 |
| Subnet Mask | 255.255.255.0 |
| DHCP | Disabled |
| IP Assignment | Static |
| Default Gateway | None |
| External Connectivity | Disabled |

### IP Address Allocation

| System | IP Address | Role |
|---|---|---|
| Host Virtual Adapter | 192.168.56.1 | Lab management |
| SOC-WAZUH-01 | 192.168.56.10 | SIEM server |
| SOC-WIN11-01 | 192.168.56.20 | Monitored endpoint |
| SOC-KALI-01 | 192.168.56.30 | Security testing |

### System Communication

| Source | Destination | Protocol / Port | Purpose |
|---|---|---|---|
| Host | Wazuh | HTTPS / 443 | Dashboard access |
| Host | Wazuh | SSH / 22 | Remote administration |
| Windows 11 | Wazuh | TCP / 1514 | Agent communication |
| Windows 11 | Wazuh | TCP / 1515 | Agent enrollment |
| Kali Linux | Windows 11 | ICMP | Connectivity testing |
| Kali Linux | Wazuh | ICMP | Connectivity testing |
| Wazuh | Windows 11 | ICMP | Connectivity testing |

### Network Security Controls

- Dedicated host-only virtual network.
- Static IP addressing.
- Disabled DHCP services.
- No configured default gateway on lab guests.
- No active NAT or bridged adapters.
- Windows Defender Firewall enabled.
- Scoped inbound ICMP firewall rules.
- External connectivity restrictions validated.

### Security Boundary

The host-only network permits communication between
the host workstation and lab virtual machines.
It does not provide complete isolation from the host
or segmentation between virtual machines.

The environment is intended for controlled security
exercises and does not support live malware execution.

---


## Implemented Security Capabilities

### Centralized Security Monitoring

- Deployed and configured the Wazuh SIEM platform.
- Established centralized endpoint security monitoring.
- Verified Wazuh manager, indexer, dashboard, and
  Filebeat service functionality.
- Configured HTTPS dashboard access with manual certificate fingerprint verification.
  administration through SSH.

### Endpoint Security Monitoring

- Deployed the Wazuh agent on the Windows 11 endpoint.
- Verified successful agent enrollment and communication.
- Installed and configured Microsoft Sysmon.
- Integrated Sysmon event collection with Wazuh.
- Validated Windows process execution telemetry.
- Confirmed security alert generation within Wazuh.

### Network Security

- Configured a dedicated host-only virtual network.
- Implemented static IP addressing.
- Removed direct external network connectivity.
- Maintained host and endpoint firewall protection.
- Configured scoped ICMP firewall rules.
- Validated communication between lab systems.

### System Security Hardening

- Enabled Secure Boot on the host workstation.
- Enabled BitLocker drive encryption.
- Verified Microsoft Defender protection.
- Changed default administrative credentials.
- Verified downloaded installation image checksums.
- Verified SSH host key fingerprints.
- Verified the Wazuh dashboard certificate fingerprint.
- Disabled unnecessary virtual machine sharing features.

### Recovery and Configuration Management

- Created baseline virtual machine snapshots.
- Established validated lab-ready recovery points.
- Implemented Git-based documentation version control.
- Configured repository exclusions for sensitive files.

### Security Validation

| Validation Activity | Result |
|---|---|
| Wazuh dashboard accessibility | Passed |
| SSH remote administration | Passed |
| Wazuh service functionality | Passed |
| Endpoint agent communication | Passed |
| Sysmon event collection | Passed |
| SIEM alert generation | Passed |
| Internal network connectivity | Passed |
| Guest external connectivity restrictions | Passed |
| Lab-ready snapshot creation | Completed |

These capabilities establish the operational foundation
for subsequent threat detection, security investigations,
detection engineering, and incident response exercises.

---


## Repository Navigation

The repository is organized into dedicated directories
to maintain clear separation between infrastructure
documentation, security investigations, detection
engineering, automation, and technical reporting.

| Directory | Description |
|---|---|
| [Architecture](./architecture/) | Network topology, infrastructure design, and virtual machine specifications |
| [Documentation](./documentation/) | Deployment procedures, configuration guides, and troubleshooting |
| [Detection Rules](./detection-rules/) | Custom detection rules, testing, and validation |
| [Investigations](./investigations/) | Security alert triage, threat analysis, and investigation case studies |
| [Scripts](./scripts/) | Security automation and administrative scripts |
| [Evidence](./evidence/) | Sanitized screenshots, security telemetry, and supporting evidence |
| [Reports](./reports/) | Security findings, incident reports, and recommendations |

Each directory contains a dedicated README describing
its purpose, scope, and development objectives.

---


## Planned Security Investigations

The following projects are designed to develop practical
SOC analyst capabilities through controlled security
simulations, telemetry analysis, detection engineering,
and incident response.

| Project | Investigation | Status |
|---|---|---|
| SOC-001 | Windows Security Event Analysis | Planned |
| SOC-002 | Failed Authentication Investigation | Planned |
| SOC-003 | Network Reconnaissance Detection | Planned |
| SOC-004 | Suspicious PowerShell Activity Analysis | Planned |
| SOC-005 | Custom Wazuh Detection Rule Development | Planned |
| SOC-006 | Simulated Security Incident Response | Planned |
| SOC-007 | Python Security Log Analysis and Automation | Planned |

### Investigation Deliverables

Each project will include applicable deliverables:

- Investigation objectives and scope
- Controlled simulation methodology
- Security telemetry collection
- Alert analysis and event correlation
- MITRE ATT&CK technique mapping
- Sanitized supporting evidence
- Technical findings and recommendations
- Lessons learned

### Expected Outcomes

These projects are intended to demonstrate practical
capabilities in security monitoring, threat detection,
alert triage, incident investigation, technical
reporting, and security automation.

---


## Future Development

The DEFYNTEK SOC Home Lab will continue to evolve
through incremental infrastructure improvements,
security capability expansion, and practical
cybersecurity projects.

### Infrastructure Enhancements

- Implement additional network segmentation.
- Expand Linux endpoint monitoring.
- Implement SSH key-based authentication.
- Improve internal certificate management.
- Establish independent backup and recovery procedures.
- Develop centralized system health monitoring.

### Security Operations Enhancements

- Develop and validate custom Wazuh detection rules.
- Expand security telemetry collection.
- Implement threat intelligence integration.
- Develop incident response playbooks.
- Conduct structured threat hunting exercises.
- Improve alert correlation and false positive analysis.

### Security Automation

- Develop Python-based security automation scripts.
- Automate repetitive security analysis tasks.
- Implement PowerShell-based administrative automation.
- Develop automated log analysis and reporting workflows.

### Cloud Security Expansion

- Explore Microsoft Azure security services.
- Develop cloud security monitoring capabilities.
- Explore Microsoft Sentinel and cloud-based SIEM.
- Investigate hybrid security monitoring architectures.

### Continuous Improvement

Future enhancements will be implemented incrementally,
validated through controlled testing, and documented
through version-controlled technical documentation.

---


## Security and Ethical Considerations

The DEFYNTEK SOC Home Lab is intended exclusively
for educational purposes, professional development,
and authorized cybersecurity testing.

### Responsible Security Testing

- Conduct security testing only against authorized
  systems within the controlled lab environment.
- Perform simulations for defensive security research
  and detection validation.
- Do not target external systems or production networks.
- Do not execute live malware within the current
  lab architecture.

### Data Protection and Privacy

- Never publish passwords, credentials, tokens,
  or private cryptographic keys.
- Sanitize screenshots, logs, and supporting evidence
  before publication.
- Exclude personal, confidential, and proprietary data.
- Maintain original security evidence securely
  outside the public repository.

### Professional Integrity

- Accurately distinguish implemented capabilities
  from planned development.
- Document actual findings and validation results.
- Acknowledge technical limitations and unresolved issues.
- Follow responsible disclosure and ethical
  cybersecurity practices.

### Disclaimer

All activities documented in this repository are
conducted within a personally owned, controlled
lab environment for educational and defensive
cybersecurity purposes.

---

**DEFYNTEK | Detect. Defend. Engineer.**

Building practical cybersecurity capabilities through
continuous learning, technical implementation,
and hands-on security operations.