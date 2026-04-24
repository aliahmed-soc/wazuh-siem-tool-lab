# System Architecture

## Purpose

This document describes the architecture of the **HealPath SIEM** production deployment built on **Wazuh 4.14.3**. The environment is designed to provide centralized security monitoring for a healthcare organization with **30 connected agents**, an **Active Directory-integrated** network, and multiple log sources that support operational visibility and HIPAA-oriented security monitoring.

All addressing and infrastructure references in this document are sanitized for public documentation.

## High-Level Design

The SIEM stack runs on a dedicated **Ubuntu 24.04.4 LTS** host using **Docker Compose**. The deployment includes three core Wazuh components:

- **Wazuh Manager** for agent communication, log analysis, decoding, rule evaluation, and alert generation
- **Wazuh Indexer** for storing and indexing alert and event data
- **Wazuh Dashboard** for analyst visibility, investigation, and alert review

The environment is integrated with **Active Directory** under the `healpath.local` domain. The domain controller `DC01.healpath.local` and domain-joined endpoints forward relevant telemetry to Wazuh through installed agents and log collection configuration.

## Core Components

### Docker Compose Host

- **Operating system:** Ubuntu `24.04.4 LTS`
- **Deployment method:** Docker Compose
- **Sanitized example address:** `192.168.1.10`
- **Role:** Hosts the Wazuh manager, indexer, and dashboard containers

### Wazuh Manager

- Receives events from Windows and Linux agents
- Runs decoders and rules against incoming telemetry
- Evaluates custom detection logic for failed login attempts, brute force patterns, and account lockouts
- Processes File Integrity Monitoring events
- Handles forwarding of alert data to the indexer

### Wazuh Indexer

- Stores normalized alerts and event data
- Enables search, filtering, and historical investigation
- Supports dashboard queries and analyst workflows

### Wazuh Dashboard

- Provides the analyst interface for alert triage and monitoring
- Displays agent status, rule hits, FIM alerts, and log-driven detections
- Serves as the main visualization layer for security operations

### Endpoint Agents

The deployment monitors **30 endpoints** across the organization, including:

- Windows domain-joined workstations using naming such as `WS-001`, `WS-002`, and similar
- Windows infrastructure systems including the domain controller
- Linux systems that contribute authentication and system log telemetry

### Active Directory

- **Domain:** `healpath.local`
- **Domain Controller:** `DC01.healpath.local`
- **Role in monitoring:** authentication event source, account lockout visibility, privileged activity monitoring, and centralized identity context

## Monitored Data Sources

### File Integrity Monitoring

Wazuh FIM is used to watch critical files and directories for:

- Unauthorized modification
- Unexpected deletion
- New file creation in sensitive paths
- Permission or attribute changes

### Nextcloud Activity Logs

Nextcloud application activity logs are ingested to support visibility into:

- User access activity
- Administrative actions
- File operations
- Login success and failure patterns

### User Activity Monitoring

User-related telemetry is collected from Windows, Linux, and application sources to detect:

- Failed authentication attempts
- Lockout events
- Suspicious account behavior
- Repeated access attempts across monitored systems

> [ALI - ADD THIS: add your production-safe statement of whether user activity monitoring includes only security logs, or also selected application logs and administrative events.]

## Network Layout

The documented layout below uses sanitized addresses only.

- **Wazuh Docker host:** `192.168.1.10`
- **Domain controller:** `192.168.1.20`
- **Windows clients:** `192.168.1.100-192.168.1.149`
- **Linux systems:** `192.168.1.150-192.168.1.179`
- **Management network:** `192.168.1.0/24`

The exact VLANs, firewall rules, and segmentation details are intentionally omitted from the public repository.

## Architecture Diagram

```mermaid
flowchart TB
    subgraph NET["healpath.local - Sanitized 192.168.1.0/24"]
        subgraph HOST["Ubuntu 24.04.4 LTS Docker Host"]
            MGR["Wazuh Manager"]
            IDX["Wazuh Indexer"]
            DSH["Wazuh Dashboard"]
        end

        subgraph AD["Active Directory"]
            DC["DC01.healpath.local"]
        end

        subgraph EP["Endpoint Fleet"]
            WIN["Windows Agents"]
            LNX["Linux Agents"]
        end

        subgraph SRC["Telemetry Sources"]
            FIM["FIM Events"]
            NCL["Nextcloud Logs"]
            UACT["User Activity"]
        end
    end

    WIN --> MGR
    LNX --> MGR
    DC --> MGR
    FIM --> MGR
    NCL --> MGR
    UACT --> MGR
    MGR --> IDX
    IDX --> DSH
```

## Data Flow

1. Endpoint and application telemetry is generated on monitored systems.
2. Wazuh agents and configured log inputs forward that telemetry to the Wazuh manager.
3. The Wazuh manager applies decoders, correlation logic, and detection rules.
4. Matching events generate alerts and are forwarded to the indexer.
5. The dashboard presents indexed events for investigation, reporting, and triage.

## Active Directory Integration

Active Directory integration provides detection value in several areas:

- Context around domain-based user identities
- Windows Security event collection from the domain controller
- Visibility into account lockouts via **Event ID `4740`**
- Correlation of endpoint authentication failures with centrally managed identities
- Monitoring of domain-joined systems from a single SIEM interface

## Resilience and Security Notes

- The public documentation does not expose real certificates, credentials, or internal addresses.
- Production hardening items such as certificate handling, secrets management, backup strategy, and access restrictions should remain private.
- The Compose deployment architecture should be treated as operational infrastructure and not fully reproduced in a public repository.

> [ALI - ADD THIS: if you want a stronger portfolio version, add a short production-safe note about alert review ownership, retention period, or daily operational checks.]
