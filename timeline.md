
# Timeline – Lab 01: Endpoint Protection Fundamentals (EPP)

## Investigation Details

| Field | Value |
|---|---|
| Lab | Lab 01 – Endpoint Protection Fundamentals |
| Date | 06 December 2026 |
| Platform | Windows 11 |
| OS Build | 26200 |
| PowerShell | 7.7.0 |
| Working Directory | C:\EPP-EDR-Labs\Lab01 |
| Investigation Type | Endpoint protection configuration assessment |

## Activity Timeline

| Step | Activity | Action / Command | Observation |
|---|---|---|---|
| 01 | Environment verification | `$PSVersionTable` | PowerShell 7.7.0 verified |
| 02 | Defender service inspection | `Get-Service WinDefend, WdNisSvc` | WinDefend running; WdNisSvc stopped |
| 03 | Defender configuration inspection | `Get-MpComputerStatus` | Protection settings inspected |
| 04 | Operating mode identification | `Get-MpComputerStatus` | SxS Passive Mode |
| 05 | Antivirus inventory | `Get-CimInstance` | Windows Defender and McAfee registered |
| 06 | Firewall inspection | `Get-NetFirewallProfile` | All three profiles enabled |
| 07 | Signature inspection | `Get-MpComputerStatus` | Signature age reported as zero days |
| 08 | Threat history query | `Get-MpThreatDetection` | No records returned |
| 09 | Evidence directory creation | `New-Item` | Lab directory created |
| 10 | Defender evidence export | `Out-File` | defender-status.txt created |
| 11 | Antivirus inventory export | `Out-File` | registered-antivirus.txt created |
| 12 | Firewall evidence export | `Out-File` | firewall-status.txt created |
| 13 | Evidence verification | `Get-ChildItem` | Three files verified |

## Key Observations

### Defender Operating Mode

Microsoft Defender reported SxS Passive Mode.

### Protection Configuration

The following properties returned False:

- RealTimeProtectionEnabled
- BehaviorMonitorEnabled
- IoavProtectionEnabled
- NISEnabled

### Antivirus Registration

Windows Security Center returned two registered antivirus products:

- Windows Defender
- McAfee

### Signature Status

- Version: 1.463.618.0
- Last Updated: 05 December 2026, 14:11:44
- Signature Age: 0 days

### Firewall Status

Domain, Private, and Public profiles reported enabled.

The effective inbound and outbound policies were not established during this investigation.

## Evidence Inventory

| Evidence File | Status |
|---|---|
| defender-status.txt | Collected |
| registered-antivirus.txt | Collected |
| firewall-status.txt | Collected |
| defender-services.txt | Not separately exported |

## Timeline Limitations

This document records the order of investigative activities, not a reconstructed security incident timeline.

Exact execution timestamps for each command were not separately recorded.

No malware execution, security incident, containment, or remediation event was established during this lab.

## Conclusion

The investigation successfully established the reported endpoint protection configuration and collected three supporting evidence files.

The findings provide a baseline for subsequent EDR labs involving endpoint telemetry, process execution, alert validation, and incident response.
