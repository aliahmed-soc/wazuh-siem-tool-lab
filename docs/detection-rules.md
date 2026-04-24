# Detection Rules

## Overview

This document summarizes the key alerting logic documented for the HealPath SIEM deployment. The focus is on detections that provide operational value in a production healthcare environment:

- Brute force attempt detection
- Failed login detection on Windows and Linux
- Windows Event ID `4740` account lockout alerting

The exact production rules, suppression logic, and thresholds may differ from the sanitized examples in this repository.

## Detection Objectives

- Identify repeated authentication failures quickly
- Highlight account lockouts that may reflect abuse or user-impacting issues
- Surface cross-platform failed logon patterns
- Support investigation and triage in the Wazuh dashboard

## Brute Force Detection

Brute force detection is designed to identify repeated authentication failures over a limited time window. This can indicate:

- Password guessing
- Password spraying
- Targeted attacks against privileged or exposed accounts
- Persistent login abuse against Windows, Linux, or application services

### Typical Logic

Brute force detections usually rely on:

- Multiple failed login events
- A defined frequency threshold
- A rolling timeframe
- Correlation by source, user, or target system where possible

Sanitized example logic:

- **Threshold:** 5 or more failed attempts
- **Window:** 120 to 300 seconds
- **Priority:** medium to high depending on target and repetition

## Failed Login Detection

Single failed logins are often lower priority, but still important for:

- Visibility into authentication issues
- Early warning before repeated failures escalate
- Triage of user lockout incidents
- Correlation with later brute force detections

### Windows Failed Logins

Windows failed logins may be collected from:

- Endpoint security logs
- Domain controller security logs
- Domain-joined workstation events

### Linux Failed Logins

Linux failed logins commonly originate from:

- SSH authentication failures
- PAM-related log entries
- Syslog or auth log sources

## Event ID 4740 Lockout Alerting

**Windows Event ID `4740`** is a high-value event because it records when a user account is locked out. In this environment, it is especially important because:

- The environment is Active Directory integrated
- Lockouts can indicate credential abuse or repeated failure conditions
- The event is useful for both security and operational investigation

### Monitoring Value

This alert helps answer:

- Which account was locked out
- Which system reported the lockout
- Whether the event was isolated or part of repeated failed login behavior

## Correlation Strategy

Useful investigation paths include correlating:

- Windows failed logins with later lockouts
- Linux failed logins with suspicious user activity
- Nextcloud login failures with endpoint authentication issues
- FIM events occurring near authentication anomalies

## Severity Guidance

Suggested severity treatment:

- **Single failed login:** low to medium
- **Repeated failed logins:** medium
- **Brute force pattern:** medium to high
- **Account lockout Event ID 4740:** medium to high depending on context

## Tuning Notes

To keep alerts actionable, rule tuning should consider:

- Service accounts
- Known misconfigured systems
- Password expiration behavior
- Maintenance windows
- Internal scanning or test systems

This prevents excessive noise while preserving real detection value.

## Public Documentation Notes

This repository includes sanitized example rules in `configs/local_rules.xml` for demonstration. Those examples are intended to show:

- Rule structure
- Correlation concepts
- Detection goals

They should not be treated as a drop-in replacement for a production-tuned ruleset.

> [ALI - ADD THIS: if you have production-safe threshold values or escalation notes you want to publish, add them here.]
