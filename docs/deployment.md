# Deployment Guide

## Overview

This document explains how the **HealPath SIEM** deployment was implemented using **Wazuh 4.14.3** on **Ubuntu 24.04.4 LTS** with **Docker Compose**. It is written as a sanitized deployment narrative for documentation purposes and does not expose the real Compose file, credentials, certificates, or internal-only values.

## Deployment Goals

- Deploy the Wazuh manager, indexer, and dashboard as containerized services
- Centralize monitoring for Windows and Linux systems
- Support Active Directory-aware monitoring in the `healpath.local` environment
- Collect FIM, Nextcloud, and user activity telemetry
- Enable alerting for brute force attempts, failed logons, and account lockouts

## Platform Details

- **Wazuh version:** `4.14.3`
- **Dashboard image:** `wazuh/wazuh-dashboard:4.14.3`
- **Host OS:** Ubuntu `24.04.4 LTS`
- **Deployment method:** Docker Compose
- **Sanitized SIEM host address:** `192.168.1.10`

## Deployment Sequence

### 1. Prepare the Ubuntu Host

The host was prepared as a dedicated Docker Compose system for Wazuh services.

Typical preparation steps included:

- Updating the Ubuntu host
- Installing Docker Engine
- Installing Docker Compose support
- Creating a controlled directory structure for Wazuh stack files
- Preparing persistent storage locations for container data
- Restricting administrative access to the host

> [ALI - ADD THIS: document whether you used Docker Compose plugin syntax or the standalone compose binary in your production deployment.]

### 2. Stage the Wazuh Stack

The deployment directory was structured to support:

- Service definition files
- Certificate and TLS materials
- Persistent storage mounts
- Configuration overrides
- Operational scripts and maintenance actions

This public documentation intentionally avoids copying the live Compose file. Instead, see `configs/docker-compose-overview.md` for the architectural explanation.

### 3. Configure Core Services

The Compose stack was prepared to run:

- `wazuh-manager`
- `wazuh-indexer`
- `wazuh-dashboard`

Key implementation areas included:

- Container networking
- Persistent volume mapping
- TLS and certificate handling
- Service-to-service communication
- Dashboard-to-indexer connectivity
- Manager-to-agent communication

### 4. Start the Stack

Once configuration and storage were prepared, the Wazuh services were started with Docker Compose on the Ubuntu host. Startup validation included:

- Verifying that all containers were running
- Confirming dashboard availability
- Confirming indexer health
- Confirming manager readiness to receive agent data

### 5. Validate Ingestion

After the stack was up, validation focused on:

- Agent registration and connectivity
- Security event flow from Windows and Linux endpoints
- FIM event collection
- Nextcloud log ingestion
- Custom detection rule behavior
- Dashboard visibility of alerts and agent health

## Operational Considerations

### Persistence

Because this is a production deployment, the environment should persist:

- Index data
- Manager state
- Agent keys and enrollment records
- Local rule files
- Wazuh configuration changes

### Certificates and Secrets

The public repository should never contain:

- `.env` files with passwords
- TLS private keys
- Certificate bundles
- Enrollment credentials
- Any internal-only authentication material

### Updates

Version-controlled documentation should be updated whenever:

- Container versions change
- New log sources are added
- New rules or decoders are introduced
- Agent population changes materially
- Retention or dashboard workflows change

## Deployment Validation Checklist

- Wazuh manager container running
- Wazuh indexer container running
- Wazuh dashboard container running
- Dashboard reachable from authorized admin systems
- 30 agents visible and healthy
- Domain controller telemetry visible
- Linux authentication events visible
- FIM alerts generating as expected
- Nextcloud logs appearing in the dashboard
- Custom brute force and Event ID `4740` alerts firing properly

## Documentation Boundaries

This file is intentionally descriptive rather than procedural in order to protect live production details. It is suitable for:

- Portfolio presentation
- Architecture review
- Interview walkthroughs
- Internal documentation summaries

It is not intended to be a one-command public redeployment guide for the live environment.

> [ALI - ADD THIS: if you want, add a brief production-safe paragraph describing how you verified container health after deployment, such as dashboard access, agent status, or log ingestion checks.]
