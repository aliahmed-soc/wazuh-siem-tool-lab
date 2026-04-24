# Agent Deployment

## Overview

This document describes how **30 Wazuh agents** were deployed and connected to the production SIEM environment. The monitored fleet includes both **Windows** and **Linux** systems, including the Active Directory domain controller and client endpoints in the `healpath.local` environment.

All examples are sanitized and intended for documentation only.

## Agent Scope

The deployment includes:

- Windows workstations named with patterns such as `WS-001`, `WS-002`, and similar
- The domain controller `DC01.healpath.local`
- Linux systems that contribute authentication, system, and operational telemetry

## Agent Registration Model

Agents were configured to communicate with the Wazuh manager running on the Docker host. A sanitized manager address example is:

- **Wazuh manager:** `192.168.1.10`

Each agent was enrolled to:

- Authenticate to the manager
- Forward operating system logs
- Submit File Integrity Monitoring events
- Report system and user activity telemetry

## Windows Agent Deployment

### Typical Windows Targets

- Domain controller
- Domain-joined workstations
- Administrative systems
- Security-relevant shared infrastructure endpoints

### Windows Installation Workflow

The Windows agent rollout typically included:

1. Downloading the correct Wazuh Windows agent package for the deployment version
2. Installing the agent with the manager address configured
3. Assigning the endpoint a recognizable name in Wazuh
4. Confirming agent registration
5. Applying local monitoring configuration for:
   - Windows event collection
   - FIM
   - Security log monitoring
   - Optional application log collection

### Windows Data Sources

Windows agents were used to collect and forward:

- Security event logs
- Logon failure events
- Account lockout events
- Endpoint FIM events
- Additional operational logs where needed

### Domain Controller Monitoring

The Wazuh agent on `DC01.healpath.local` is especially important because it provides visibility into:

- Authentication failures
- Account lockouts
- Privileged account activity
- Windows Security log events associated with domain operations

## Linux Agent Deployment

### Typical Linux Targets

- Application servers
- Supporting infrastructure hosts
- Systems generating authentication logs
- Systems providing Nextcloud or related application telemetry

### Linux Installation Workflow

The Linux agent rollout typically included:

1. Installing the Wazuh agent package
2. Pointing the agent at the Wazuh manager
3. Enabling monitored log sources
4. Enabling FIM for selected directories
5. Validating the agent in the dashboard

### Linux Data Sources

Linux agents can provide:

- Authentication logs
- SSH failure events
- System logs
- Application logs
- FIM alerts for sensitive files and directories

## Agent Grouping and Naming

To keep the environment manageable, agents should be documented with:

- Hostname
- Operating system
- Role or department
- Monitoring scope
- Whether the system is domain-joined

Sanitized naming examples:

- `DC01.healpath.local`
- `WS-001`
- `WS-002`
- `LINUX-APP-01`

> [ALI - ADD THIS: add your production-safe statement of whether you use Wazuh agent groups by operating system, department, server role, or monitoring use case.]

## Connectivity Verification

After enrollment, agent validation should include:

- Agent appears in the dashboard
- Agent status is active
- Latest keepalive is recent
- Logs are arriving from the system
- FIM events appear when expected
- Authentication alerts are generated correctly

## Operational Notes

- Keep agent naming consistent so investigation is easier in the dashboard
- Use separate monitoring profiles where Windows and Linux requirements differ
- Review disconnected or stale agents regularly
- Confirm the domain controller agent remains healthy because it is a high-value telemetry source

## Public Documentation Notes

This repository does not include:

- Real agent keys
- Enrollment passwords
- Internal enrollment procedures
- Real endpoint inventory
- Any production host list beyond sanitized examples

> [ALI - ADD THIS: if you want, add a short production-safe note stating whether the 30-agent fleet is mostly Windows, mixed, or segmented across workstations and servers.]
