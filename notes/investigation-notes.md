
# Investigation Notes – Lab 01: Endpoint Protection Fundamentals (EPP)

## 1. Investigation Overview

**Lab:** 01 – Endpoint Protection Fundamentals (EPP)

**Platform:** Windows 11

**Operating System Build:** 26200

**PowerShell Version:** 7.7.0

**Investigation Date:** 06 December 2026

**Primary Focus:** Endpoint protection configuration, antivirus operating modes, security product registration, and protection status.

## 2. Investigation Objective

The objective was to inspect the endpoint's existing security configuration and understand how an Endpoint Protection Platform operates.

The investigation focused on identifying installed antivirus products, examining Microsoft Defender's operating mode, reviewing protection settings, checking firewall profiles, and collecting configuration evidence.

## 3. Environment Details

| Component | Observed Configuration |
|---|---|
| Operating System | Windows 11 |
| OS Build | 26200 |
| PowerShell | 7.7.0 |
| Microsoft Defender | Installed |
| McAfee | Installed and registered |
| Defender Service | Running |
| Defender Mode | SxS Passive Mode |
| Firewall | Windows Defender Firewall |

## 4. Investigation Activities

### 4.1 PowerShell Environment Verification

Command:

```powershell
$PSVersionTable
```

Observation:

- PowerShell version: 7.7.0
- Edition: Core
- Platform: Win32NT
- OS version reported: Microsoft Windows 10.0.26200

The environment was successfully identified as the Windows 11 host running PowerShell 7.

### 4.2 Defender Service Inspection

Command:

```powershell
Get-Service WinDefend, WdNisSvc
```

Observed results:

| Service | Status |
|---|---|
| WinDefend | Running |
| WdNisSvc | Stopped |

Interpretation:

The Microsoft Defender Antivirus service was running, while the Network Inspection Service was stopped.

A running WinDefend service alone does not establish that Defender is the active antivirus enforcement provider.

### 4.3 Defender Protection Status

Command:

```powershell
Get-MpComputerStatus | Format-List `
AMServiceEnabled,
AntivirusEnabled,
RealTimeProtectionEnabled,
BehaviorMonitorEnabled,
IoavProtectionEnabled,
NISEnabled,
AntivirusSignatureLastUpdated,
DefenderSignaturesOutOfDate
```

Observed results:

| Property | Value |
|---|---|
| AMServiceEnabled | True |
| AntivirusEnabled | True |
| RealTimeProtectionEnabled | False |
| BehaviorMonitorEnabled | False |
| IoavProtectionEnabled | False |
| NISEnabled | False |
| AntivirusSignatureLastUpdated | 05-12-2026 14:11:44 |
| DefenderSignaturesOutOfDate | False |

Interpretation:

Defender reported that its antivirus service and antivirus component were enabled. However, real-time protection, behavior monitoring, IOAV protection, and Network Inspection were reported as disabled.

These results indicate that the endpoint should not be described as receiving active Defender real-time protection based on this inspection.

### 4.4 Defender Operating Mode

Command:

```powershell
Get-MpComputerStatus | Select-Object `
AMRunningMode,
AMServiceEnabled,
AntivirusEnabled,
RealTimeProtectionEnabled
```

Observed result:

```text
AMRunningMode             : SxS Passive Mode
AMServiceEnabled          : True
AntivirusEnabled          : True
RealTimeProtectionEnabled : False
```

Interpretation:

Microsoft Defender was operating in SxS Passive Mode.

This is consistent with an environment where another security product is registered as the primary antivirus provider.

The presence of McAfee supports the possibility that it is the primary endpoint protection provider, but the precise enforcement responsibilities of each product require independent verification.

### 4.5 Registered Antivirus Products

Command:

```powershell
Get-CimInstance -Namespace root/SecurityCenter2 `
-ClassName AntivirusProduct |
Select-Object displayName,
productState,
pathToSignedProductExe,
pathToSignedReportingExe |
Format-List
```

Observed products:

| Product | Registration |
|---|---|
| Windows Defender | Present |
| McAfee | Present |

Additional observations:

- Windows Defender reported `windowsdefender://` as its product path.
- McAfee reported its executable under `C:\Program Files\McAfee\wps\`.
- Both products were registered with Windows Security Center.

The numerical `productState` values were recorded but not independently decoded. No assumptions about their exact protection state were made from those values alone.

### 4.6 Windows Firewall Inspection

Command:

```powershell
Get-NetFirewallProfile |
Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction |
Format-Table -AutoSize
```

Observed results:

| Profile | Enabled | Inbound | Outbound |
|---|---|---|---|
| Domain | True | NotConfigured | NotConfigured |
| Private | True | NotConfigured | NotConfigured |
| Public | True | NotConfigured | NotConfigured |

Interpretation:

All three firewall profiles reported enabled.

However, the inbound and outbound action properties reported NotConfigured.

Additional inspection of effective firewall policy and applicable rules would be required before concluding what traffic is permitted or blocked.

### 4.7 Antivirus Signature Inspection

Command:

```powershell
Get-MpComputerStatus |
Select-Object AntivirusSignatureVersion,
AntivirusSignatureLastUpdated,
AntivirusSignatureAge |
Format-List
```

Observed results:

| Property | Value |
|---|---|
| Signature Version | 1.463.618.0 |
| Last Updated | 05-12-2026 14:11:44 |
| Signature Age | 0 |

Interpretation:

Defender signature information was available, and the reported signature age was zero days.

This confirms signature currency according to the reported status. It does not establish active real-time enforcement.

### 4.8 Defender Threat History

Command:

```powershell
Get-MpThreatDetection |
Select-Object ThreatID,
ThreatStatusID,
InitialDetectionTime,
LastThreatStatusChangeTime,
Resources |
Format-List
```

Observation:

No records were returned.

Interpretation:

No Defender threat-detection records were returned by this query during the investigation.

This does not prove that no security incidents, alerts, or suspicious activities have occurred on the endpoint.

## 5. Evidence Collected

Evidence directory:

```text
C:\EPP-EDR-Labs\Lab01\
```

Collected files:

| Evidence File | Description |
|---|---|
| defender-status.txt | Defender configuration and protection status |
| registered-antivirus.txt | Registered antivirus products |
| firewall-status.txt | Windows Firewall profile configuration |

The Defender service inspection was performed interactively but was not exported into a separate file.

## 6. Key Findings

### Finding 1 – Defender Operating in Passive Mode

**Status:** Confirmed

Microsoft Defender reported SxS Passive Mode.

### Finding 2 – Defender Real-Time Protection Disabled

**Status:** Confirmed

RealTimeProtectionEnabled returned False.

### Finding 3 – Multiple Antivirus Products Registered

**Status:** Confirmed

Windows Defender and McAfee were both registered with Windows Security Center.

### Finding 4 – Defender Signatures Current

**Status:** Confirmed

Signature age was reported as zero days, and DefenderSignaturesOutOfDate returned False.

### Finding 5 – No Defender Threat Records Returned

**Status:** Confirmed observation

The threat-detection query returned no records. This is not sufficient to conclude that the endpoint has never experienced a threat.

### Finding 6 – Firewall Profiles Enabled

**Status:** Confirmed

Domain, Private, and Public profiles reported Enabled=True.

Effective inbound and outbound policies remain unverified.

## 7. Overall Assessment

The endpoint had multiple registered antivirus products, with Microsoft Defender operating in SxS Passive Mode.

Although the Defender service was running and signature information was current, the inspected real-time protection and behavioral monitoring settings were disabled.

The findings demonstrate why SOC analysts must distinguish between:

- Service availability
- Product registration
- Antivirus operating mode
- Signature currency
- Actual protection enforcement

The investigation successfully established the endpoint's reported protection configuration without making unsupported claims about active threat prevention.

## 8. Investigation Limitations

- No actual malware sample was introduced.
- No EICAR test was performed.
- No Defender quarantine or remediation action was tested.
- No endpoint isolation was performed.
- McAfee enforcement capabilities were not independently validated.
- Effective firewall rules were not examined.
- No historical incident timeline was reconstructed.

These activities are outside the scope of the initial EPP configuration inspection.

## 9. Conclusion

Lab 01 established the fundamentals of Endpoint Protection Platforms through direct inspection of a Windows 11 endpoint.

The most important takeaway was that an installed and running security service does not necessarily mean that it is actively enforcing protection.

Security product mode, protection settings, registration information, and supporting evidence must be evaluated together before drawing conclusions about endpoint security posture.
