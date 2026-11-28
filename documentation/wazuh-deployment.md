# Wazuh SIEM Deployment

## Overview

Wazuh serves as the centralized security monitoring
and alert analysis platform within the DEFYNTEK
SOC Home Lab.

The deployment utilizes an all-in-one virtual
appliance containing the Wazuh Manager, Wazuh
Indexer, Wazuh Dashboard, and Filebeat.

## Virtual Machine Specifications

| Parameter | Configuration |
|---|---|
| Virtual Machine | SOC-WAZUH-01 |
| Hostname | wazuh-server |
| Operating System | Amazon Linux 2023 |
| Deployment Method | Official Wazuh OVA |
| Wazuh Version | 4.14.11 |
| Processor Allocation | 4 vCPU |
| Memory Allocation | 10240 MB |
| Virtual Disk | 50 GB |
| Disk Format | Dynamically Allocated VDI |
| Network Mode | Host-Only |
| IP Address | 192.168.56.10 |

## Installation Procedure

1. Downloaded the official Wazuh virtual appliance.
2. Verified appliance integrity using SHA-512.
3. Imported the appliance into Oracle VirtualBox.
4. Configured processor and memory allocations.
5. Configured virtual storage and networking.
6. Started the virtual appliance.
7. Changed default administrative credentials.
8. Verified core Wazuh service availability.

## Static Network Configuration

The network interface was configured using
systemd-networkd.

Configuration file:

`/etc/systemd/network/20-eth0.network`

```ini
[Match]
Type=ether
Name=eth0

[Network]
DHCP=no
Address=192.168.56.10/24
```

No default gateway or external DNS server was
configured for the final lab environment.

## Remote Administration

SSH connectivity was established from the
physical Windows workstation.

```powershell
ssh wazuh-user@192.168.56.10
```

SSH host key fingerprints were manually verified
before establishing trusted remote connectivity.

## Wazuh Core Components

| Component | Function |
|---|---|
| Wazuh Manager | Event analysis and alert generation |
| Wazuh Indexer | Alert indexing and storage |
| Wazuh Dashboard | Security visualization and investigation |
| Filebeat | Alert forwarding to the indexer |

## Service Validation

The following commands were used to verify
the operational status of the core services.

```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
sudo systemctl status filebeat
```

Filebeat connectivity was validated using:

```bash
sudo filebeat test output
```

All four core services were confirmed operational.

## Dashboard Configuration

The Wazuh Dashboard is accessible from the
physical host through HTTPS.

Dashboard address:

`https://192.168.56.10`

The dashboard certificate fingerprint was
manually verified against the certificate
stored on the Wazuh server.

```bash
sudo openssl x509 \
-in /etc/wazuh-dashboard/certs/wazuh-dashboard.pem \
-noout -fingerprint -sha256
```

Manual fingerprint verification was performed
because the dashboard certificate was not
trusted by the browser's certificate authority
trust store.

## Security Hardening

The following security measures were implemented:

- Verified installation appliance integrity.
- Changed default operating system credentials.
- Rotated the Wazuh Dashboard administrator password.
- Verified SSH host key fingerprints.
- Verified the dashboard certificate fingerprint.
- Configured static private IP addressing.
- Restricted persistent external network connectivity.
- Established virtual machine recovery snapshots.

## Communication Ports

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | SSH administration |
| 443 | TCP | HTTPS dashboard access |
| 1514 | TCP | Wazuh agent communication |
| 1515 | TCP | Wazuh agent enrollment |

This table identifies the primary communication
ports used by the lab and is not an exhaustive
firewall policy.

## Implementation Validation

| Validation Activity | Result |
|---|---|
| Appliance checksum verification | Passed |
| Virtual appliance deployment | Passed |
| Static IP configuration | Passed |
| SSH connectivity | Passed |
| SSH fingerprint verification | Passed |
| Dashboard certificate verification | Passed |
| Wazuh Manager availability | Passed |
| Wazuh Indexer availability | Passed |
| Wazuh Dashboard availability | Passed |
| Filebeat service availability | Passed |
| Filebeat output connectivity | Passed |
| Endpoint alert visibility | Passed |

## Recovery Snapshots

The following recovery points were established:

- SOC-WAZUH-01-Baseline-v1
- SOC-WAZUH-01-LabReady-v1

Snapshots provide configuration recovery points
but do not replace independent backups.

## Planned Security Enhancements

- SSH key-based authentication.
- Trusted internal certificate authority.
- Certificate hostname validation.
- Additional firewall restrictions.
- Least-privilege administrative access.
- Internal service credential hardening.
- Independent backup procedures.
- Controlled patch management.

## Implementation Status

Completed.

The Wazuh SIEM platform is operational and
successfully receives and processes security
telemetry from the monitored Windows endpoint.
