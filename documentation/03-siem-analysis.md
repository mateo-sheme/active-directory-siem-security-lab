# 03 — SIEM Analysis

[Repository home](../README.md) | [Previous: Attack simulation](02-attack-simulation.md) | [Next: Security recommendations](04-security-recommendations.md)

## Overview

I used the Wazuh dashboard to inspect vulnerability inventory and security alerts from VictimPC and WindowsServer. The evidence comes from slides 18–20 of the presentation. Dashboard observations are distinguished from confirmed detections of specific attack actions.

## 1. Endpoint vulnerability inventory

The vulnerability detection inventory lists Windows 11 package findings, including medium- and high-severity vulnerabilities. This demonstrates visibility into endpoint vulnerability exposure and provides a starting point for patch prioritization.

![VictimPC vulnerability inventory](../screenshots/03-siem-monitoring/01-vulnerability-inventory.png)

The original slide describes TCP connection logs, but the displayed interface is the vulnerability inventory. It does not establish detection of a particular TCP session or exploitation of any listed vulnerability.

## 2. Windows endpoint alerts

The threat hunting dashboard for VictimPC (agent 002) shows the following values in the captured view:

| Metric | Observed value |
|---|---:|
| Total | 1,408 |
| Level 12 or above | 1 |
| Authentication failures | 0 |

![VictimPC threat hunting dashboard](../screenshots/03-siem-monitoring/02-victim-pc-alerts.png)

Visible alert groups include Windows security, system, application, policy changes, account changes and authentication-related activity. These categories provide investigation leads, not proof that a particular event was caused by the simulation. The screenshot does not identify the high-severity alert's rule ID or raw event.

## 3. Windows Server authentication monitoring

The WindowsServer (agent 003) threat hunting view uses an authentication-failure filter and a last-24-hours time range.

| Metric | Observed value |
|---|---:|
| Total | 4 |
| Level 12 or above | 0 |
| Authentication failures | 4 |
| Authentication successes | 0 |

![Windows Server authentication failures](../screenshots/03-siem-monitoring/03-windows-server-alerts.png)

This confirms four authentication-failure alerts in the displayed filtered view. The zero success count does not establish that no successful logons occurred on the server outside that filter. Raw event records are required to attribute the failures to the simulated endpoint activity.

## 4. Proposed investigation workflow

The following is a recommended extension, not an investigation already completed in the presentation:

1. Establish a baseline and a precise test time window, normalizing time zones.
2. Filter Wazuh by endpoint, event time and relevant rule groups.
3. Inspect raw Windows event details and source information.
4. Correlate account, process and authentication events with recorded test outcomes.
5. Record rule IDs, severity, event timestamps and supporting evidence.
6. Classify results as detected, not detected, or insufficient evidence.

### Windows event IDs to investigate

| Event ID | Meaning | Investigation relevance |
|---|---|---|
| 4624 | Successful logon | Validate authentication context |
| 4625 | Failed logon | Investigate server authentication failures |
| 4688 | New process created | Investigate suspicious execution if auditing is enabled |
| 4720 | User account created | Investigate unexpected local or domain accounts |
| 4732 | Member added to security-enabled local group | Investigate privilege changes |
| 4672 | Special privileges assigned to new logon | Review privileged logon context |
| 1102 | Audit log cleared | Investigate potential loss of security telemetry |

These are suggested event sources. The presentation does not confirm that all were collected or triggered Wazuh rules.

## Conclusion

The project demonstrates centralized endpoint and server monitoring, vulnerability visibility and authentication-failure observations. It does not establish a complete attack detection timeline, detection coverage percentage, automatic blocking or response time. Those require raw logs and repeatable validation.
