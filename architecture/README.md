# Lab Architecture

## Overview

This directory documents the infrastructure, network topology,
and system architecture of the DEFYNTEK SOC Home Lab.

## Infrastructure Components

- Oracle VirtualBox
- Wazuh SIEM
- Windows 11 monitored endpoint
- Kali Linux security testing workstation
- Virtual host-only network

## Documentation Scope

- Network topology diagrams
- Virtual machine specifications
- IP addressing and network configuration
- Security controls
- System communication and telemetry flow
- Infrastructure design decisions

## Objective

Provide a clear technical representation of the lab environment
and demonstrate the infrastructure supporting security monitoring,
threat detection, and controlled incident response simulations.

---


## Architecture Documentation

| Document | Description |
|---|---|
| [Network Topology](./network-topology.md) | Logical network diagram and infrastructure design |
| [Virtual Machine Specifications](./virtual-machines.md) | System specifications, resource allocation, and recovery points |
| [Network Configuration](./network-configuration.md) | IP addressing, communication protocols, and firewall configuration |
| [Security Telemetry Flow](./telemetry-flow.md) | Endpoint event collection and centralized alert processing |
| [Security Boundaries](./security-boundaries.md) | Security controls, trust boundaries, risks, and limitations |

## Architecture Status

The core virtual infrastructure has been deployed
and operational connectivity has been validated.

Future architectural improvements will be documented
as they are implemented and tested.