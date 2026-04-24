# Nextcloud Monitoring

## Overview

This document describes how **Nextcloud activity logs** are integrated into the HealPath SIEM deployment. The goal is to provide visibility into user and administrative actions occurring in Nextcloud so that those events can be reviewed alongside endpoint and authentication telemetry in Wazuh.

All paths and examples are sanitized.

## Monitoring Goals

Nextcloud monitoring is used to improve visibility into:

- User access activity
- Login success and failure patterns
- Administrative actions
- File-related activity
- Events that may support incident review or audit workflows

## Log Ingestion Approach

Nextcloud logs are collected from the system hosting the application or from a monitored log path exposed to a Wazuh agent. Once ingested, they can be decoded, indexed, and reviewed in the Wazuh dashboard.

Sanitized example log locations:

- `/var/www/nextcloud/data/nextcloud.log`
- `/var/log/nextcloud/nextcloud.log`

> [ALI - ADD THIS: replace the example log path with your real production-safe path if you want the documentation to match your deployment more closely.]

## What Is Monitored

Depending on the Nextcloud logging configuration, the SIEM may capture:

- Authentication activity
- Failed login attempts
- User actions tied to file access
- Administrative configuration changes
- Events associated with application misuse or suspicious behavior

## Wazuh Integration Model

The integration typically involves:

1. Configuring the Wazuh agent to watch the Nextcloud log file
2. Ensuring the log format is readable and consistent
3. Creating decoders or rules if custom parsing is needed
4. Sending parsed events to the Wazuh manager
5. Reviewing resulting alerts and dashboards

## Detection Use Cases

Useful Nextcloud-related detections can include:

- Repeated failed login attempts to the application
- Suspicious user activity outside expected hours
- High-volume access or repeated access anomalies
- Administrative actions that require review
- Application-layer events correlated with endpoint or authentication alerts

## Correlation Value

Nextcloud telemetry becomes more useful when reviewed together with:

- Endpoint FIM alerts
- Windows account lockout events
- Linux authentication failures
- User activity monitoring across the environment

This allows analysts to see whether application events align with broader suspicious behavior.

## Privacy and Public Documentation Considerations

Because this deployment exists in a healthcare context, public documentation should avoid including:

- Real usernames
- Real file names
- Patient-related metadata
- Real application URLs
- Internal-only operational timestamps or identifiers

## Example Monitoring Flow

1. A user performs activity in Nextcloud.
2. Nextcloud writes an event to its activity log.
3. A Wazuh agent reads the log entry.
4. The manager processes the event and evaluates matching rules.
5. Relevant events become searchable and visible in the dashboard.

> [ALI - ADD THIS: if you created custom decoders or tags for Nextcloud events, add a short sanitized explanation here.]
