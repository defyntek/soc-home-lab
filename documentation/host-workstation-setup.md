# Host Workstation Setup

## Overview

The DEFYNTEK SOC Home Lab operates on a dedicated
Windows workstation configured for virtualization,
security operations, technical development, and
controlled cybersecurity simulations.

## Hardware Specifications

| Component | Specification |
|---|---|
| Manufacturer | Lenovo |
| Model | ThinkBook 16 Gen 8 |
| Processor | Intel Core Ultra 7 255H |
| Memory | 32768 MB DDR5 |
| Storage | 1 TB NVMe SSD |
| Display | 16-inch, 1920 x 1200 |
| Operating System | Windows 11 Pro |
| Primary Function | Dedicated SOC Lab Workstation |

## Initial System Preparation

The following activities were completed during
initial workstation preparation:

- Physical hardware inspection.
- Hardware specification verification.
- Windows activation verification.
- Windows Update installation.
- Lenovo Vantage system updates.
- Storage and battery health verification.
- Startup application review.
- Windows privacy configuration.

## BIOS and Virtualization Configuration

| Configuration | Status |
|---|---|
| UEFI Boot Mode | Enabled |
| Secure Boot | Enabled |
| Intel VT-x | Enabled |
| Intel VT-d | Enabled |
| TPM 2.0 | Enabled |

Hardware virtualization was verified before
deploying the VirtualBox environment.

## Host Security Hardening

| Security Control | Status |
|---|---|
| Microsoft Defender Antivirus | Enabled |
| Windows Defender Firewall | Enabled |
| BitLocker Drive Encryption | Enabled |
| Secure Boot | Enabled |
| TPM 2.0 | Enabled |
| BitLocker Recovery Key Backup | Completed |

Host security protections were retained throughout
the virtual machine deployment process.

## Development Environment

| Tool | Purpose |
|---|---|
| Visual Studio Code | Technical development and documentation |
| Python 3 | Security scripting and automation |
| Windows PowerShell | System administration and scripting |
| Git | Version control |
| GitHub | Technical portfolio and project management |
| Oracle VirtualBox | Virtual machine management |
| Lenovo Vantage | Hardware and system maintenance |

## Visual Studio Code Extensions

- Python
- Pylance
- PowerShell
- YAML
- XML
- GitHub Pull Requests

## Local Directory Structure

The following directory structure was established
to organize lab resources and technical projects.

```text
C:\SOC-Lab\
├── Virtual-Machines\
├── ISO-Images\
├── Scripts\
├── Logs\
├── Detection-Rules\
├── Investigations\
├── PCAPs\
├── Tools\
├── Documentation\
├── GitHub\
└── Reports\
```

Virtual machine files, installation images,
raw security logs, and sensitive evidence are
maintained separately from published portfolio
documentation.

## Browser Configuration

Microsoft Edge serves as the primary browser.
Mozilla Firefox serves as a secondary browser
and provides access to the Wazuh dashboard.

Firefox security configurations include:

- Strict Enhanced Tracking Protection.
- HTTPS-Only Mode.
- Dangerous website and download protection.
- uBlock Origin.

## Implementation Validation

| Validation Activity | Result |
|---|---|
| Hardware specification verification | Passed |
| Hardware virtualization verification | Passed |
| Windows activation verification | Passed |
| Host security control verification | Passed |
| Development environment installation | Passed |
| GitHub connectivity | Passed |
| Lab directory creation | Passed |

## Implementation Status

Completed.

The host workstation provides the computing,
security, virtualization, and development
foundation required to support the DEFYNTEK
SOC Home Lab.
