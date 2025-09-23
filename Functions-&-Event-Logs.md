**1.) Basic script to get login and logoff records from Windows Events**
```powershell

Get-EventLog -LogName System -Source Microsoft-Windows-Winlogon

```
> -LogName System → the log that stores logon/logoff events.

> -Source Microsoft-Windows-Winlogon → the source that records logon (7001) and logoff (7002) events.

***
## Key Event IDs

Event ID | Log | Description
-- | -- | --
4624 | Security | User Logon
4634 | Security | User Logoff
6005 | System | System Start
6006 | System | System Shutdown

***

SID to Username Conversion 
```powershell
function Convert-SIDToUsername {
    param([string]$SID)
    try {
        $SecurityID = New-Object System.Security.Principal.SecurityIdentifier($SID)
        return $SecurityID.Translate([System.Security.Principal.NTAccount]).Value
    }
    catch { return $SID }
}
```

### Retrieving Event Logs

`Get-WinEvent`: This is the modern cmdlet for accessing Windows Event Logs (Vista and later). It's more efficient and flexible than its predecessor, `Get-EventLog`.

**Filter by Log Name**: To get all events from the "System" log, use ``Get-WinEvent -LogName System.``

**Filter by ID**: To get events with a specific ID, use ``Get-WinEvent -FilterHashtable @{LogName='Application'; ID=1001}``.

**Filter by Time**: To find events from the last 24 hours, use: ``Get-WinEvent -LogName System | Where-Object { $_.TimeCreated -ge (Get-Date).AddDays(-1) }.``

**Filter by Level**: To find all errors in the System log, use: ``Get-WinEvent -FilterHashtable @{LogName='System'; Level=2}``.

   Levels: 2 (Error), 3 (Warning), 4 (Information), 0 (Verbose), 5 (Success Audit), 9 (Failure Audit).


