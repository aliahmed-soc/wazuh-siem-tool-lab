# Docker Compose Overview

## Purpose

This file explains the structure of the Docker Compose deployment used for the HealPath SIEM stack without copying the live production Compose file. It is intended to describe architecture and service relationships only.

## Compose Stack Components

The deployment includes three main Wazuh services:

- **Wazuh Manager**
- **Wazuh Indexer**
- **Wazuh Dashboard**

These containers run together on an **Ubuntu 24.04.4 LTS** host and are orchestrated with Docker Compose.

## Service Roles

### Wazuh Manager

- Receives data from Wazuh agents
- Processes logs, decoders, and rules
- Generates alerts
- Forwards indexed data downstream

### Wazuh Indexer

- Stores alerts and event data
- Supports search and historical analysis
- Backs dashboard queries

### Wazuh Dashboard

- Provides a web interface for analysts
- Displays alerts, agent status, and investigation views

## Typical Compose Design Areas

Although the real file is not published, a Compose deployment like this usually defines:

- Service images and versions
- Container names
- Mounted persistent volumes
- Port mappings
- Networks
- Environment variables
- Startup order or service dependencies
- Restart behavior

## Persistent Storage Considerations

A production Compose deployment should persist:

- Indexer data
- Wazuh manager state
- Configuration overrides
- Certificates and TLS materials

These artifacts should remain outside the public repository if they contain sensitive values.

## Networking

The stack typically uses an internal Docker network so the services can communicate securely. External access should be limited to only the components that need to be reachable by:

- Wazuh agents
- Authorized administrators
- Approved monitoring workflows

Sanitized example:

- **Docker host:** `192.168.1.10`
- **Dashboard access:** restricted to approved admin systems
- **Agent communication:** allowed from monitored endpoints

## Security Notes

The public documentation should never expose:

- Real port exposure strategy beyond high-level summaries
- Real certificate paths
- Real environment variable values
- Enrollment secrets
- Passwords or keys

## Operational Flow

1. Docker Compose starts the Wazuh stack services.
2. The manager receives events from enrolled agents.
3. The manager evaluates rules and generates alerts.
4. Alerts are stored in the indexer.
5. The dashboard presents the indexed results to analysts.

## Why This File Exists

This document is useful because it:

- Explains the deployment without leaking sensitive implementation details
- Lets reviewers understand the stack design at a glance
- Keeps the real Compose file private

> [ALI - ADD THIS: if you want, add a one-line note stating whether your production deployment uses bind mounts, named volumes, or a mixed approach.]
