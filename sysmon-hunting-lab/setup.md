# Setup

## Sysmon

I downloaded Sysmon (v15.22) from Microsoft and the SwiftOnSecurity config from GitHub (screenshots 01, 03, 04). Then in PowerShell as Administrator:

```powershell
cd $env:USERPROFILE\Downloads
.\Sysmon64.exe -accepteula -i .\sysmonconfig-export.xml
```

In Event Viewer I could see Sysmon Event ID 1 events, so Sysmon itself was working (screenshot 02).

## Sending logs to Splunk

I added this to the forwarder's `inputs.conf` (screenshot 05):

```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = windows
renderXml = false
start_from = oldest
```

## The problem

Application, Security and Defender logs were already coming into Splunk, but Sysmon data was not.

- My first search, `index=windows Sysmon`, showed a Security event that only had "sysmon.ocx" in a file name. That was not Sysmon data at all (screenshot 06).
- `btool` showed that the Sysmon stanza was loaded, so the config file was fine.
- `splunkd.log` had the real answer: `unable to subscribe to Windows Event Log channel 'Microsoft-Windows-Sysmon/Operational': errorCode=5`. Error 5 is access denied (screenshot 07).
- The forwarder service was running as `NT SERVICE\SplunkForwarder` (screenshot 08), which cannot read that log.

I changed the service account to LocalSystem:

```powershell
sc.exe config SplunkForwarder obj= LocalSystem
Restart-Service SplunkForwarder
```

After that, 666 Sysmon events showed up in Splunk (screenshot 09). This is fine for a lab. On a real network I would give the forwarder account read permission on the Sysmon log instead of using LocalSystem.
