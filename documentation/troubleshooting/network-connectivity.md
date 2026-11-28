# Network Connectivity and Firewall Troubleshooting

## Incident Overview

| Parameter | Details |
|---|---|
| Reference ID | TRB-003 |
| Affected Systems | SOC-WIN11-01, SOC-KALI-01, SOC-WAZUH-01 |
| Category | Network Connectivity |
| Network Type | VirtualBox Host-Only |
| Impact | Restricted Internal Communication |
| Resolution Status | Resolved |
| Root Cause Status | Identified |

## Problem Description

During the implementation of the dedicated
SOC lab network, connectivity issues were
encountered between virtual machines.

Two separate configuration issues were
identified:

- Incorrect Windows static IP address assignment.
- Windows Firewall restrictions affecting
  inbound ICMPv4 echo requests.

These issues required correction before
internal network communication could be
fully validated.

## Expected Network Configuration

| System | IP Address |
|---|---|
| Physical Host | 192.168.56.1 |
| SOC-WAZUH-01 | 192.168.56.10 |
| SOC-WIN11-01 | 192.168.56.20 |
| SOC-KALI-01 | 192.168.56.30 |

Network address: 192.168.56.0/24

Subnet mask: 255.255.255.0

## Issue 1 - Incorrect IP Address Assignment

### Observed Condition

The Windows endpoint was initially configured
with an incorrect IP address.

| Parameter | Incorrect Value | Correct Value |
|---|---|---|
| IPv4 Address | 192.165.56.20 | 192.168.56.20 |
| Subnet Mask | 255.255.255.0 | 255.255.255.0 |

The incorrect address placed the Windows
endpoint outside the intended IPv4 subnet.

### Diagnostic Procedure

Windows network configuration was reviewed
using:

```powershell
ipconfig /all
```

The assigned IPv4 address was compared
against the documented network addressing
scheme.

### Corrective Action

Windows Network Connections was accessed
using:

```powershell
ncpa.cpl
```

The IPv4 configuration was corrected to:

- IP Address: 192.168.56.20
- Subnet Mask: 255.255.255.0
- Default Gateway: Not configured
- DNS Server: Not configured

The corrected configuration restored
the intended subnet membership.

## Issue 2 - ICMP Connectivity Failure

### Observed Symptoms

Connectivity testing from Kali Linux to
the Windows endpoint was unsuccessful.

The following command was used for testing:

```bash
ping -c 4 192.168.56.20
```

The Windows endpoint did not respond
to the ICMP echo requests.

### Diagnostic Approach

The following configuration areas were
considered during troubleshooting:

- Virtual network adapter configuration.
- Static IPv4 address assignment.
- Subnet membership.
- Network routing.
- Windows Defender Firewall configuration.
- Inbound ICMPv4 traffic restrictions.

### Identified Cause

Windows Defender Firewall was preventing
the tested inbound ICMPv4 echo requests.

Rather than disabling the firewall, scoped
inbound rules were created to permit
authorized connectivity testing.

## Firewall Rule Implementation

### Rule 1 - Kali Linux Connectivity

| Parameter | Configuration |
|---|---|
| Rule Name | SOC Lab - Allow ICMPv4 from Kali |
| Direction | Inbound |
| Protocol | ICMPv4 |
| ICMP Type | Echo Request |
| Local IP Address | 192.168.56.20 |
| Remote IP Address | 192.168.56.30 |
| Action | Allow |
| Profiles | All |

### Rule 2 - Wazuh Connectivity

| Parameter | Configuration |
|---|---|
| Rule Name | SOC Lab - Allow ICMPv4 from Wazuh |
| Direction | Inbound |
| Protocol | ICMPv4 |
| ICMP Type | Echo Request |
| Local IP Address | 192.168.56.20 |
| Remote IP Address | 192.168.56.10 |
| Action | Allow |
| Profiles | All |

The rules were restricted to the intended
source and destination IP addresses.

Windows Defender Firewall remained enabled.

## Post-Resolution Connectivity Testing

### Kali Linux to Windows

```bash
ping -c 4 192.168.56.20
```

Result: Successful.

### Wazuh to Windows

```bash
ping -c 4 192.168.56.20
```

Result: Successful.

### Windows to Wazuh Agent Communication

```powershell
Test-NetConnection 192.168.56.10 -Port 1514
```

Result: Successful.

### Windows to Wazuh Agent Enrollment

```powershell
Test-NetConnection 192.168.56.10 -Port 1515
```

Result: Successful.

## Troubleshooting Workflow

```mermaid
flowchart TD
    A["Connectivity Failure"]
    B["Review Network Configuration"]
    C{"Correct IP Address?"}
    D["Correct Static IP Assignment"]
    E["Review Subnet and Routing"]
    F["Review Endpoint Firewall"]
    G["Create Scoped ICMPv4 Rules"]
    H["Retest Connectivity"]
    I{"Connectivity Successful?"}
    J["Document Resolution"]
    K["Continue Network Diagnostics"]

    A --> B --> C
    C -->|No| D --> E
    C -->|Yes| E
    E --> F --> G --> H --> I
    I -->|Yes| J
    I -->|No| K --> B

    classDef failure fill:#991b1b,stroke:#f87171,color:#fff
    classDef process fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef decision fill:#b45309,stroke:#f59e0b,color:#fff
    classDef success fill:#166534,stroke:#22c55e,color:#fff

    class A failure
    class B,D,E,F,G,H,K process
    class C,I decision
    class J success
```

## Validation Results

| Validation Activity | Result |
|---|---|
| Windows static IP correction | Passed |
| Intended subnet membership | Verified |
| Kali-to-Windows ICMP connectivity | Passed |
| Wazuh-to-Windows ICMP connectivity | Passed |
| Windows-to-Wazuh TCP 1514 | Passed |
| Windows-to-Wazuh TCP 1515 | Passed |
| Windows Firewall protection | Enabled |
| Wazuh Agent connectivity | Active |

## Security Considerations

Disabling endpoint firewall protection
would unnecessarily increase the attack
surface of the monitored system.

Scoped firewall rules were implemented
to permit the required diagnostic traffic
while maintaining existing endpoint
security protections.

IP-based firewall restrictions do not
independently authenticate the source
system and should be considered one
component of layered security.

## Lessons Learned

- Verify IP addresses against the network design.
- Confirm subnet membership before testing services.
- Distinguish ICMP connectivity from TCP connectivity.
- A failed ping does not necessarily indicate
  that a system is offline.
- Review firewall policies before changing
  network infrastructure.
- Apply narrowly scoped firewall exceptions.
- Validate connectivity after configuration changes.
- Preserve existing security protections.

## Preventive Recommendations

- Maintain a documented IP address inventory.
- Verify network configurations after changes.
- Maintain a firewall rule inventory.
- Perform protocol-specific connectivity testing.
- Periodically review firewall exceptions.
- Develop automated network validation scripts.

## Final Status

Resolved.

Internal network communication was successfully
validated following correction of the Windows
IP address and implementation of scoped
ICMPv4 firewall rules.

Endpoint firewall protection remained enabled
throughout the troubleshooting process.
