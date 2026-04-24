# User Activity Monitoring

## Overview

This document explains how the HealPath SIEM deployment monitors user activity across Windows, Linux, and application log sources. The purpose is to improve detection of suspicious behavior, repeated failed access attempts, and account events that matter in an Active Directory-connected healthcare environment.

## Monitoring Goals

User activity monitoring is designed to support:

- Visibility into failed logins
- Tracking of account lockouts
- Review of authentication behavior across platforms
- Detection of suspicious patterns that may indicate credential abuse
- Investigation support for administrative and user-driven events

## Data Sources

### Windows

Windows telemetry contributes:

- Security logon failures
- Account lockout events
- Activity from the domain controller
- Endpoint-specific security events

### Linux

Linux telemetry contributes:

- SSH authentication failures
- Local authentication events
- System log entries tied to access attempts

### Application Sources

Application telemetry contributes:

- Nextcloud login activity
- Administrative actions
- User-driven application events relevant to investigations

## Active Directory Context

Because the environment is integrated with `healpath.local`, user monitoring benefits from:

- Central identity context
- Domain controller visibility
- Correlation of workstation activity with AD events
- Account lockout tracking from `DC01.healpath.local`

## Alerting Focus Areas

User activity monitoring is especially useful for:

- Repeated failed login attempts on Windows endpoints
- Repeated failed login attempts on Linux systems
- Password spraying or brute force indicators
- Domain account lockouts
- Administrative actions requiring review

## Example Event Types

The deployment prioritizes visibility into:

- Failed Windows authentication events
- Linux authentication failures
- Windows Event ID `4740`
- Nextcloud user activity
- Selected security-relevant system activity

> [ALI - ADD THIS: if your production deployment monitors specific Windows Event IDs beyond 4740, add them here in sanitized form.]

## Analyst Workflow

When suspicious user activity is detected:

1. Review the source system and user account
2. Check whether the activity is isolated or repeated
3. Correlate with lockouts, FIM alerts, or application logs
4. Determine whether the behavior aligns with expected business activity
5. Escalate or respond according to internal procedures

## Healthcare Security Value

In a healthcare organization, user activity monitoring helps support:

- Access oversight
- Incident investigation
- Detection of suspicious account use
- Review of authentication issues affecting sensitive systems
- Audit-oriented visibility into access-related events

## Public Documentation Boundary

This document intentionally avoids publishing:

- Real user identifiers
- Real workstation inventory
- Real production log retention values
- Internal escalation contacts
- Any protected health information or related metadata

> [ALI - ADD THIS: if you want, add a short note about who reviews alerts in production-safe terms, such as SOC analyst, IT admin, or security team.]
