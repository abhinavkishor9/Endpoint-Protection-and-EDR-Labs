# Timeline 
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

