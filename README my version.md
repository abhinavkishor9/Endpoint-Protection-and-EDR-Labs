# Endpoint-Protection-and-EDR-Labs
## Overview
### 1. Introduction

Endpoint Protection Platform (EPP) is a security solution designed to prevent malicious activity from compromising endpoint devices such as desktops, laptops, workstations, and servers.

Endpoints are common targets for cyberattacks because they interact with users, applications, files, external devices, and networks.

EPP provides preventive security controls that help identify and block threats before they cause significant damage.

Examples of endpoint protection products include:

- Microsoft Defender Antivirus
- McAfee Endpoint Security
- CrowdStrike Falcon
- Sophos Endpoint Protection
- Trend Micro Apex One

### 2. How EPP Works

EPP operates by examining files, applications, and endpoint activities using different detection and prevention techniques.

A simplified workflow:

1. A user downloads or accesses a file.
2. The endpoint protection solution examines the file.
3. The detection engine evaluates its characteristics.
4. The security product identifies whether the file appears malicious.
5. If a threat is detected, the product may block execution or quarantine the file.
6. Detection information may be recorded for further investigation.

The exact workflow depends on the security product and its configuration.

### 3. Core EPP Capabilities

#### 3.1 Antivirus Protection

Antivirus protection identifies and blocks malicious software.

Examples include:

- Viruses
- Trojans
- Worms
- Ransomware
- Spyware
- Malicious executables

#### 3.2 Signature-Based Detection

Signature-based detection compares files against known malware patterns or signatures.

For example, an antivirus product may identify a known malicious file using its stored detection definitions.

**Advantages:**

- Effective against known threats.
- Fast detection for recognized malware.
- Relatively straightforward detection logic.

**Limitations:**

- May not recognize previously unseen malware.
- Detection effectiveness depends on available definitions and detection logic.

#### 3.3 Heuristic Detection

Heuristic detection examines suspicious characteristics of files or programs.

It can identify potentially malicious files even when an exact known signature is unavailable.

Examples of suspicious characteristics include unusual executable structures or combinations of indicators commonly associated with malware.

#### 3.4 Behavioral Detection

Behavioral detection examines what an application or process does rather than relying only on its file identity.

Examples:

- Unexpected changes to protected files.
- Suspicious process execution.
- Unusual application behavior.
- Potentially malicious system modifications.

Behavioral detection can help identify threats that are not recognized through traditional signatures.

#### 3.5 Real-Time Protection

Real-time protection continuously examines relevant endpoint activity.

It can inspect files during access, downloads, and execution and may block threats as they are encountered.

The actual capabilities depend on the product's operating mode and configuration.

#### 3.6 Firewall and Network Protection

Firewall controls help regulate network communications.

They can restrict unauthorized inbound and outbound connections based on configured rules and policies.

Network protection capabilities vary between endpoint security products.

#### 3.7 Ransomware Protection

Ransomware protection provides additional safeguards against malicious attempts to modify or encrypt important files.

Depending on the product, protection may include:

- Controlled access to protected folders.
- Suspicious behavior detection.
- File activity monitoring.
- Threat blocking and remediation.

### 4. Prevention, Detection, and Response

These are related but distinct security functions.

| Function | Purpose | Example |
|---|---|---|
| Prevention | Stop malicious activity | Block a known malicious executable |
| Detection | Identify suspicious activity | Detect unusual process behavior |
| Response | Take action against a threat | Quarantine a file or isolate an endpoint |

Traditional EPP solutions emphasize prevention, while modern endpoint security platforms may incorporate broader detection and response capabilities.

### 5. What Is Quarantine?

Quarantine is a security mechanism that isolates suspicious or malicious files to prevent normal access or execution.

For example:

1. A downloaded executable is identified as malicious.
2. The antivirus product blocks the file.
3. The file is moved into a protected quarantine location or otherwise isolated.
4. The security product records the detection.
5. An administrator can review the detection and determine the appropriate action.

Quarantine helps prevent further execution while preserving the ability to review the detection.

### 6. What Is Remediation?

Remediation refers to actions taken to remove a threat and address its effects.

Depending on the incident, remediation may include:

- Removing malicious files.
- Reversing unauthorized system changes.
- Cleaning persistence mechanisms.
- Restoring affected files.
- Resetting compromised credentials.
- Applying security updates.

Simply deleting a suspicious file does not necessarily mean the endpoint is fully remediated.

### 7. EPP Limitations

EPP is an important endpoint security layer, but it cannot guarantee complete protection.

Potential limitations include:

- Previously unseen malware.
- Fileless attacks.
- Living-off-the-land techniques.
- Credential theft.
- Abuse of legitimate administrative tools.
- Misconfigured security controls.
- Evasion of traditional detection mechanisms.

These limitations are among the reasons organizations deploy EDR capabilities alongside preventive endpoint controls.

### 8. EPP vs EDR

| Capability | EPP | EDR |
|---|---|---|
| Primary focus | Prevention | Detection and response |
| Antivirus scanning | Common | May integrate or consume results |
| Malware blocking | Yes | May support response-based blocking |
| Process monitoring | Product-dependent | Core capability |
| Endpoint telemetry | Product-dependent | Extensive collection and analysis |
| Investigation | Limited to product capabilities | Detailed endpoint investigation |
| Process tree analysis | Not always available | Common capability |
| Endpoint isolation | Product-dependent | Common response capability |
| Incident investigation | Limited | Core capability |

Modern endpoint security platforms increasingly combine EPP and EDR functionality.

### 9. Practical SOC Analyst Perspective

When investigating endpoint protection, a SOC analyst should not rely only on whether an antivirus product is installed.

The analyst should establish:

1. Which endpoint security products are registered?
2. Which product is the active antivirus provider?
3. What operating mode is each product using?
4. Is real-time protection enabled?
5. Are antivirus definitions current?
6. Are behavioral protection features enabled?
7. Are there available threat-detection records?
8. What evidence supports the endpoint's protection status?

These questions help establish the endpoint's security posture before investigating individual alerts.

### 10. Key Takeaways

- EPP primarily focuses on preventing endpoint threats.
- Antivirus is one component of endpoint protection.
- Signature-based detection identifies known malicious patterns.
- Heuristic detection examines suspicious characteristics.
- Behavioral detection examines application activity.
- Quarantine isolates suspicious files.
- Remediation addresses the threat and its effects.
- Product installation does not guarantee active protection.
- Operating mode and enforcement status must be verified.
- EDR extends endpoint security through deeper telemetry, investigation, and response capabilities.

**Core principle:** Never assume an endpoint is protected simply because an antivirus product is installed or its service is running. Verify its operating mode, configuration, and actual enforcement capabilities.


This repository documents practical endpoint security investigations using Windows 11, PowerShell, Microsoft Defender, Sysmon, McAfee, and Wazuh.

The objective is to understand how endpoint security solutions prevent, detect, investigate, and respond to threats in real-world enterprise environments.

The labs progress from endpoint protection fundamentals to practical EDR investigation workflows, emphasizing evidence collection, event correlation, alert validation, and incident response decisions.

## Lab Objectives

### Primary Objective

Understand how Endpoint Protection Platforms protect endpoints against malware and other security threats, and establish the ability to inspect and interpret endpoint protection configuration.

### Technical Objectives

1. Understand the purpose and architecture of Endpoint Protection Platforms.
2. Identify common EPP capabilities, including antivirus, malware scanning, real-time protection, and network protection.
3. Differentiate signature-based, heuristic-based, and behavioral detection.
4. Understand the relationship between prevention, detection, quarantine, and remediation.
5. Inspect Microsoft Defender services using PowerShell.
6. Identify Defender's operating mode and reported protection settings.
7. Identify antivirus products registered with Windows Security Center.
8. Examine Windows Firewall profile configuration.
9. Inspect antivirus signature version, update time, and reported signature age.
10. Query available Defender threat-detection records.
11. Collect and preserve endpoint protection configuration evidence.

### Investigation Objectives

- Determine which antivirus products are registered on the endpoint.
- Establish Microsoft Defender's reported operating mode.
- Identify protection features that report enabled or disabled.
- Distinguish signature currency from active protection.
- Record observations without making unsupported security claims.
- Identify configuration and evidence collection limitations.

### Expected Deliverables

- Defender configuration evidence.
- Registered antivirus inventory.
- Firewall configuration evidence.
- Endpoint protection investigation notes.
- Troubleshooting documentation.
- Investigation activity timeline.

### Success Criteria

The lab is considered successful when the analyst can:

- Explain the purpose of EPP.
- Describe the major antivirus detection mechanisms.
- Inspect endpoint protection configuration using PowerShell.
- Identify the registered antivirus products.
- Interpret Defender's reported operating mode.
- Distinguish installed security products from actively enforced protection.
- Document findings using an evidence-based approach.

### Skills Developed

- Windows endpoint security administration.
- PowerShell-based security inspection.
- Antivirus configuration analysis.
- Endpoint protection assessment.
- Evidence collection and documentation.
- SOC analyst investigation fundamentals.

## Lab Scenario

### Background

You are working as a junior SOC analyst responsible for understanding the endpoint security posture of a Windows workstation in an enterprise environment.

The workstation has Microsoft Defender installed, and a third-party antivirus product, McAfee, is also present.

Before beginning more advanced endpoint investigations, your team lead asks you to establish which security products are registered, how Microsoft Defender is operating, and whether its protection features are currently enabled.

The objective is to understand the endpoint's existing protection configuration rather than assume that installed security software is actively enforcing every protection capability.

### Investigation Task

You are assigned to inspect the workstation using PowerShell and collect evidence covering:

- Microsoft Defender service status.
- Defender operating mode.
- Real-time protection and behavioral monitoring status.
- Registered antivirus products.
- Windows Firewall profile configuration.
- Antivirus signature information.
- Available Defender threat-detection history.

You must document the results and explain what they indicate about the endpoint's security posture.

### Observations

During the investigation, you discover that:

- The Microsoft Defender Antivirus service is running.
- Defender reports SxS Passive Mode.
- Real-time protection and several other inspected protection settings report disabled.
- McAfee is also registered with Windows Security Center.
- Defender signature information is available and reports a signature age of zero days.
- The Defender threat-detection query returns no records.
- All three Windows Firewall profiles report enabled.

These findings require careful interpretation.

For example, a running Defender service does not necessarily establish that Defender is actively providing real-time antivirus protection.

Similarly, current signature definitions do not establish that real-time protection is enabled.

### Analyst Responsibilities

As the investigating analyst, you must:

1. Identify the registered endpoint protection products.
2. Determine Defender's reported operating mode.
3. Evaluate the reported protection settings.
4. Distinguish configuration status from actual enforcement.
5. Examine the available antivirus signature information.
6. Record the threat-history query results accurately.
7. Collect supporting evidence.
8. Document any investigation limitations.

### Expected Outcome

Produce an endpoint protection assessment explaining the workstation's observed security configuration.

The report should distinguish confirmed observations from assumptions and identify any areas requiring additional validation.

No actual malware execution, quarantine, isolation, or remediation is required for this initial assessment.

### Key Investigation Question

**Does the presence of a running antivirus service and current signature definitions prove that an endpoint is actively protected?**

The analyst must answer this question using the collected evidence rather than assumptions.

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
