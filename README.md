# HealPath SIEM — Wazuh Production Deployment

![Wazuh](https://img.shields.io/badge/Wazuh-4.14.3-005571)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04.4_LTS-E95420?logo=ubuntu&logoColor=white)
![HIPAA](https://img.shields.io/badge/HIPAA-Security_Monitoring-2E8B57)
![Active Directory](https://img.shields.io/badge/Active_Directory-healpath.local-003366?logo=microsoft&logoColor=white)

## Overview

This repository documents a live **production Wazuh SIEM deployment** operated for a healthcare environment, not a sandbox or classroom lab. The stack runs on **Ubuntu 24.04.4 LTS** using **Docker Compose** and supports centralized detection, monitoring, and alerting for **30 connected Wazuh agents** across Windows and Linux systems in an **Active Directory-integrated** environment.

The deployment is designed to provide operational visibility into endpoint activity, authentication abuse, file integrity events, and application log sources such as **Nextcloud**. It also supports healthcare security operations with monitoring use cases aligned to **HIPAA security expectations**, including alerting for brute force attempts, failed logons, and **Windows Event ID 4740 account lockouts**.

All infrastructure details in this public documentation are sanitized. Internal IP addressing, credentials, and sensitive deployment values are intentionally excluded.

## Key Features

- 30-agent production deployment via Docker Compose
- File Integrity Monitoring (FIM)
- Nextcloud activity log ingestion
- User activity and behavior monitoring
- Real-time brute force and failed login alerting
- Windows Event ID 4740 account lockout detection
- HIPAA-compliant security monitoring context
- Active Directory integrated environment

## Architecture

```mermaid
flowchart LR
    subgraph HOST["Docker Compose Host<br/>Ubuntu 24.04.4 LTS<br/>192.168.1.10 (sanitized)"]
        WM["Wazuh Manager<br/>4.14.3"]
        WI["Wazuh Indexer<br/>4.14.3"]
        WD["Wazuh Dashboard<br/>wazuh/wazuh-dashboard:4.14.3"]
    end

    subgraph AD["Active Directory<br/>healpath.local"]
        DC["DC01.healpath.local<br/>Domain Controller"]
    end

    subgraph ENDPOINTS["30 Wazuh Agents"]
        WIN["Windows Endpoints<br/>WS-001, WS-002, ..."]
        LNX["Linux Endpoints"]
    end

    subgraph SOURCES["Monitored Sources"]
        FIM["File Integrity Monitoring"]
        NC["Nextcloud Activity Logs"]
        UAM["User Activity Monitoring"]
    end

    ALERTS["Detection and Alert Pipeline<br/>Brute Force / Failed Login / 4740 Lockout"]

    WIN --> WM
    LNX --> WM
    DC --> WM
    FIM --> WM
    NC --> WM
    UAM --> WM
    WM --> WI
    WI --> WD
    WM --> ALERTS
    ALERTS --> WD
    DC --> WIN
```

## What Is Monitored

- Endpoint file changes through Wazuh **File Integrity Monitoring**
- Windows and Linux authentication failures
- User logon activity and suspicious account behavior
- Domain controller security events from `DC01.healpath.local`
- Account lockout activity using **Windows Event ID `4740`**
- Nextcloud application activity logs
- Security events forwarded from domain-joined client systems and Linux hosts

> [ALI - ADD THIS: replace the sanitized monitored path examples in the detailed docs with your production-safe path list, such as the exact directories watched by FIM and the exact Nextcloud log location.]

## Detection Use Cases

- Repeated failed login attempts that may indicate password spraying or brute force behavior
- Authentication failures across Windows and Linux endpoints
- Account lockout detections tied to **Event ID `4740`**
- Changes to monitored files or directories that should not be modified without approval
- Suspicious user activity patterns visible through endpoint and application logs
- Centralized visibility into Active Directory-connected endpoints and supporting infrastructure

## HIPAA Compliance Context

This deployment supports healthcare security operations by improving centralized logging, alert visibility, and audit readiness for systems that may process or support protected health information. Wazuh helps surface security-relevant events that can contribute to HIPAA-oriented monitoring, incident response, and access oversight workflows.

This documentation does **not** claim that Wazuh alone makes an environment HIPAA compliant. Compliance depends on administrative, technical, and physical safeguards implemented across the full organization.

> [ALI - ADD THIS: if you want, add a short note describing whether this SIEM feeds your incident response process, daily review workflow, or retention policy in production-safe terms.]

## Tech Stack

- **SIEM Platform:** Wazuh `4.14.3`
- **Dashboard Image:** `wazuh/wazuh-dashboard:4.14.3`
- **Deployment Method:** Docker Compose
- **Host OS:** Ubuntu `24.04.4 LTS`
- **Directory Services:** Microsoft Active Directory
- **Domain:** `healpath.local`
- **Primary Domain Controller:** `DC01.healpath.local`
- **Endpoints:** 30 Windows and Linux agents
- **Log Sources:** FIM, Nextcloud activity logs, user activity telemetry

## Skills Demonstrated

- Production SIEM deployment and operations
- Docker Compose-based security stack administration
- Wazuh manager, indexer, and dashboard architecture
- Endpoint monitoring across Windows and Linux
- Active Directory-integrated security monitoring
- File Integrity Monitoring design and tuning
- Authentication abuse detection engineering
- Windows event-based alerting and account lockout monitoring
- Healthcare-focused security documentation
- Documentation sanitization for public portfolio use

## Screenshots

Add sanitized screenshots to the `screenshots/` folder for:

- Wazuh dashboard main view
- Agents list showing 30 connected agents
- FIM alerts panel
- Brute force detection alert
- Failed login alert
- Event ID 4740 lockout alert
- Nextcloud log ingestion view

> [ALI - ADD THIS: redact usernames, internal hostnames, private IPs, ticket IDs, patient data, and any identifiers that could expose real operations.]

## Disclaimer

- All IP addresses, examples, and infrastructure references in this repository are sanitized for safe publication.
- No real credentials, secrets, certificates, tokens, or internal-only values are included.
- This repository is intended for technical documentation and portfolio presentation of a production deployment architecture.
- Sensitive deployment files, real compose values, and protected operational details should remain private.

## Author

**Ali Ahmed**  
SOC Analyst | SIEM Engineering | Defensive Security

> [ALI - ADD THIS: add your GitHub profile, LinkedIn, certifications, or preferred professional contact links.]
