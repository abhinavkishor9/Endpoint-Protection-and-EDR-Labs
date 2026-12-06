# Endpoint Protection and EDR Labs

Hands-on cybersecurity labs focused on Endpoint Protection Platforms (EPP), Endpoint Detection and Response (EDR), endpoint telemetry, threat detection, investigation, containment, and remediation.

## Overview

This repository documents practical endpoint security investigations using Windows 11, PowerShell, Microsoft Defender, Sysmon, McAfee, and Wazuh.

The objective is to understand how endpoint security solutions prevent, detect, investigate, and respond to threats in real-world enterprise environments.

The labs progress from endpoint protection fundamentals to practical EDR investigation workflows, emphasizing evidence collection, event correlation, alert validation, and incident response decisions.

## Learning Objectives

- Understand EPP and EDR architecture and capabilities.
- Differentiate preventive controls from detection and response capabilities.
- Examine Microsoft Defender configuration and operating modes.
- Understand antivirus signatures, heuristic detection, and behavioral monitoring.
- Explore Windows endpoint telemetry using Sysmon and Windows Event Logs.
- Investigate process execution and parent-child relationships.
- Reconstruct endpoint activity through chronological timelines.
- Validate security alerts using supporting evidence.
- Assess endpoint compromise, scope, and potential impact.
- Understand containment, isolation, quarantine, and remediation workflows.

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Windows 11 Pro |
| OS Build | 26200 |
| PowerShell | 7.7.0 |
| Endpoint Protection | Microsoft Defender and McAfee |
| Endpoint Telemetry | Sysmon 15.21 |
| SIEM / Monitoring | Wazuh 4.13.1 |
| Virtualization | VMware |
| Analysis Approach | Evidence-based endpoint investigation |

## Completed Work

### Lab 01 – Endpoint Protection Fundamentals (EPP)

**Objective:** Inspect endpoint protection configuration and understand how antivirus and endpoint protection technologies operate.

Activities performed:

- Verified the PowerShell environment.
- Inspected Microsoft Defender services.
- Examined Defender operating mode and protection settings.
- Identified registered antivirus products.
- Inspected Windows Firewall profiles.
- Reviewed antivirus signature information.
- Queried Defender threat-detection history.
- Collected endpoint protection configuration evidence.

### Key Findings

| Finding | Observation |
|---|---|
| Defender service | Running |
| Defender operating mode | SxS Passive Mode |
| Antivirus enabled | True |
| Real-time protection | False |
| Behavior monitoring | False |
| IOAV protection | False |
| Network Inspection | False |
| Registered antivirus products | Windows Defender and McAfee |
| Signature version | 1.463.618.0 |
| Signature age | 0 days |
| Defender threat records | No records returned |
| Firewall profiles | Domain, Private, Public enabled |

### Important Investigation Observations

1. A running antivirus service does not necessarily mean that the product is actively enforcing real-time protection.
2. Defender was operating in SxS Passive Mode, with the inspected real-time protection and behavioral monitoring settings reporting disabled.
3. McAfee was also registered with Windows Security Center.
4. Antivirus signature currency and active protection status are separate considerations.
5. The absence of Defender threat-detection records does not establish that the endpoint has never experienced suspicious activity.
6. Firewall profile enablement does not independently establish the effective inbound and outbound firewall policy.

## Evidence Collection

Lab 01 evidence is stored under:

```text
C:\EPP-EDR-Labs\Lab01\
```

Collected files:

- `defender-status.txt`
- `registered-antivirus.txt`
- `firewall-status.txt`

The Defender service output was inspected interactively but was not separately exported during this session.

## Investigation Principles

This repository follows an evidence-driven approach:

- Distinguish observed facts from assumptions.
- Verify security product operating modes before claiming protection.
- Do not treat an alert as proof of compromise.
- Correlate multiple telemetry sources before reaching conclusions.
- Record timestamps, process information, file paths, and relevant event identifiers.
- Document investigation limitations and missing telemetry.
- Recommend response actions proportionate to the available evidence.

## Safety and Lab Boundaries

All practical exercises are performed in controlled lab environments.

- Use harmless test files and controlled activity.
- Do not introduce real malware into the host environment.
- Do not disable production security controls for testing.
- Do not claim successful containment or remediation without verification.
- Preserve evidence before performing destructive response actions.

## Learning Outcome

The goal is to develop practical SOC analyst capabilities in endpoint security, including understanding protection mechanisms, interpreting telemetry, validating alerts, assessing endpoint risk, and making evidence-based incident response decisions.

---

**Note:** Lab findings represent observations from the specific test environment and execution date. They should not be generalized to all Microsoft Defender or McAfee deployments.
