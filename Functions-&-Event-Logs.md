**1.) Basic script to get login and logoff records from Windows Events**
```powershell

Get-EventLog -LogName System -Source Microsoft-Windows-Winlogon

```
> -LogName System → the log that stores logon/logoff events.

> -Source Microsoft-Windows-Winlogon → the source that records logon (7001) and logoff (7002) events.