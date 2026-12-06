
# Troubleshooting Notes – Lab 01: Endpoint Protection Fundamentals (EPP)

## 1. Environment

- Windows 11, Build 26200
- PowerShell 7.7.0
- Microsoft Defender
- McAfee
- Windows Defender Firewall

## 2. Observed Behaviors and Important Considerations

### Issue 1 – Defender Service Running but Real-Time Protection Disabled

**Observation:**

```text
WinDefend : Running
AMRunningMode : SxS Passive Mode
RealTimeProtectionEnabled : False
```

**Explanation:**

The Defender Antivirus service can remain running even when Defender is operating in passive mode.

The presence of the service does not prove that Defender is the active antivirus enforcement provider.

**Troubleshooting approach:**

Inspect:

```powershell
Get-MpComputerStatus |
Select-Object AMRunningMode,
AMServiceEnabled,
AntivirusEnabled,
RealTimeProtectionEnabled
```

Also identify registered antivirus products:

```powershell
Get-CimInstance -Namespace root/SecurityCenter2 `
-ClassName AntivirusProduct |
Select-Object displayName, productState
```

**Lesson learned:**

Always distinguish between service status and actual protection status.

Do not attempt to force Defender into active mode simply to make the lab output look different.

### Issue 2 – WdNisSvc Service Stopped

**Observation:**

```text
WdNisSvc : Stopped
```

**Explanation:**

WdNisSvc is associated with Microsoft Defender Antivirus Network Inspection Service.

Its stopped state should be interpreted alongside Defender's operating mode and configuration.

**Troubleshooting approach:**

Inspect:

```powershell
Get-Service WdNisSvc
```

Check the reported Defender configuration:

```powershell
Get-MpComputerStatus |
Select-Object NISEnabled, AMRunningMode
```

**Lesson learned:**

A stopped service does not automatically indicate a system failure. Its relevance depends on the product's operating mode and enabled features.

### Issue 3 – Multiple Antivirus Products Registered

**Observation:**

Windows Security Center returned:

```text
Windows Defender
McAfee
```

**Explanation:**

Multiple registered antivirus products can exist on an endpoint.

Microsoft Defender may operate in passive mode when another antivirus product is registered as the primary provider.

**Troubleshooting approach:**

Inspect the registered products:

```powershell
Get-CimInstance -Namespace root/SecurityCenter2 `
-ClassName AntivirusProduct |
Format-List displayName, productState,
pathToSignedProductExe,
pathToSignedReportingExe
```

Do not interpret the numerical productState field without validating its documented meaning.

**Lesson learned:**

Product registration, active protection, and security enforcement are separate concepts.

### Issue 4 – Defender Threat History Returned No Records

**Observation:**

```powershell
Get-MpThreatDetection
```

returned no results.

**Explanation:**

The query did not return any Defender threat-detection records.

Possible explanations include:

- No records available in the queried threat-detection history.
- No Defender detections recorded in the accessible history.
- Defender operating in passive mode.
- Detection information being available through another security product or telemetry source.

**Troubleshooting approach:**

Inspect:

```powershell
Get-MpThreat
```

And:

```powershell
Get-MpThreatDetection
```

If historical endpoint investigation is required, examine relevant Windows Event Logs and available security product telemetry.

**Lesson learned:**

No results from one query do not establish that no suspicious activity occurred.

### Issue 5 – Firewall Actions Reported as NotConfigured

**Observation:**

```text
Domain  : NotConfigured
Private : NotConfigured
Public  : NotConfigured
```

**Explanation:**

The queried DefaultInboundAction and DefaultOutboundAction properties did not contain explicitly configured values.

The enabled state of a firewall profile does not independently establish the effective filtering policy.

**Troubleshooting approach:**

Inspect the profiles:

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
Format-List *
```

Inspect firewall rules:

```powershell
Get-NetFirewallRule -PolicyStore ActiveStore |
Select-Object DisplayName, Enabled, Direction, Action |
Format-Table -AutoSize
```

For a complete assessment, examine applicable policies, rule filters, and effective policy precedence.

**Lesson learned:**

Do not conclude that a firewall is allowing or blocking all inbound or outbound traffic based only on NotConfigured.

### Issue 6 – Defender Signatures Current but Real-Time Protection Disabled

**Observation:**

```text
AntivirusSignatureAge : 0
DefenderSignaturesOutOfDate : False
RealTimeProtectionEnabled : False
```

**Explanation:**

Signature currency describes the reported state of antivirus definitions.

Real-time protection describes a separate protection capability.

Updated definitions do not automatically mean that the product is actively enforcing real-time protection.

**Troubleshooting approach:**

Inspect:

```powershell
Get-MpComputerStatus |
Select-Object AntivirusSignatureVersion,
AntivirusSignatureAge,
RealTimeProtectionEnabled,
AMRunningMode
```

**Lesson learned:**

Signature updates and active endpoint protection must be evaluated independently.

## 3. Command Execution Considerations

### Running PowerShell as Administrator

Some security configuration queries may require elevated privileges.

If access is denied, reopen PowerShell using Run as Administrator.

### Defender Cmdlets Unavailable

If commands such as Get-MpComputerStatus are unavailable:

Check whether the Defender PowerShell module is accessible:

```powershell
Get-Module -ListAvailable Defender
```

Try importing it:

```powershell
Import-Module Defender
```

If unavailable, inspect the installed Windows security management components before attempting any installation or configuration changes.

### CIM Query Returns No Antivirus Products

If SecurityCenter2 returns no results:

Check the namespace:

```powershell
Get-CimInstance -Namespace root/SecurityCenter2 `
-ClassName AntivirusProduct
```

Remember that this query is primarily applicable to supported Windows client Security Center registrations and should not be treated as a universal inventory mechanism.

## 4. Evidence Collection Notes

The following files were successfully created:

```text
C:\EPP-EDR-Labs\Lab01\
│
├── defender-status.txt
├── registered-antivirus.txt
└── firewall-status.txt
```

The following export was planned but not executed:

```text
defender-services.txt
```

To collect it:

```powershell
Get-Service WinDefend, WdNisSvc |
Format-List * |
Out-File "$LabPath\defender-services.txt"
```

Verify:

```powershell
Get-ChildItem $LabPath
```

## 5. General Troubleshooting Principles

1. Verify the command and its output before drawing conclusions.
2. Distinguish configuration values from actual enforcement.
3. Do not change security settings merely to obtain expected lab results.
4. Preserve original endpoint configuration.
5. Avoid interpreting undocumented numeric status values.
6. Use multiple telemetry sources when investigating endpoint activity.
7. Record unavailable information as a limitation rather than inventing findings.

## 6. Final Takeaway

The most important troubleshooting lesson from this lab is that endpoint security cannot be evaluated using a single service status or configuration property.

A reliable assessment requires examining product registration, operating mode, protection settings, signature status, and available enforcement evidence together.
