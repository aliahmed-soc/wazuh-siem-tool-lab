# File Integrity Monitoring

## Overview

This document explains how **File Integrity Monitoring (FIM)** is used in the HealPath SIEM deployment to detect unauthorized or unexpected file changes. Wazuh FIM provides visibility into file creation, modification, deletion, ownership changes, and permission changes across monitored systems.

The specific production paths in this public documentation are intentionally sanitized.

## Objectives

FIM is configured to support:

- Detection of unauthorized changes to important system files
- Monitoring of security-sensitive directories
- Alerting on unexpected modifications in monitored application paths
- Visibility into changes that may impact operations, security, or audit readiness

## FIM in This Environment

Wazuh FIM is used across selected Windows and Linux systems, including:

- Critical Windows endpoints
- The domain controller
- Linux systems with sensitive configuration or application files
- Systems that support healthcare operations and require stronger visibility

## Example Monitored Paths

The following are **sanitized example paths** that represent the types of locations monitored:

### Windows Examples

- `C:\Windows\System32`
- `C:\Program Files\Nextcloud`
- `C:\Users\Public\Documents`
- `C:\SensitiveData`

### Linux Examples

- `/etc`
- `/var/www/nextcloud/config`
- `/var/log`
- `/opt/app/config`

> [ALI - ADD THIS: replace these with your production-safe monitored path list if you want the documentation to better reflect the real FIM scope.]

## Event Types of Interest

FIM alerts are useful when they indicate:

- A critical file was modified unexpectedly
- A protected file was deleted
- A new file appeared in a restricted location
- File permissions changed in a way that could weaken security
- Configuration files changed outside of approved maintenance windows

## Alerting Behavior

Wazuh can generate alerts when monitored files or directories experience:

- Modification
- Deletion
- Creation
- Ownership changes
- Permission changes

Alert severity and response priority should depend on:

- The affected path
- The type of change
- Whether the change was authorized
- The system role
- The time and frequency of the event

## Tuning Considerations

FIM should be tuned carefully to reduce noise while preserving meaningful visibility.

Areas commonly tuned include:

- Excluding temporary paths
- Avoiding overly noisy application cache locations
- Limiting recursive monitoring where not useful
- Focusing on security-relevant directories
- Aligning alerts with approved change windows

## Example Response Workflow

When a FIM alert is triggered:

1. Validate which file changed
2. Identify the affected endpoint
3. Review the timestamp and associated user or process context
4. Determine whether the change was authorized
5. Escalate or contain if the change is suspicious

## Healthcare Security Value

For a healthcare environment, FIM improves visibility into changes affecting:

- System integrity
- Security tooling
- Application configurations
- Logs and operational files
- Systems involved in handling or protecting sensitive data

## Public Documentation Boundary

This document is designed to explain the monitoring model without publishing:

- The complete production path inventory
- Internal change-management mappings
- Real exception lists
- Sensitive server directory structures

> [ALI - ADD THIS: if you want to strengthen this section, add one sentence describing how FIM alerts are reviewed or triaged in your workflow.]
