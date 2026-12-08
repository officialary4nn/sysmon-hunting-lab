# Short report

Name: (your name)
Date: 2 December 2026

## Summary

I set up Sysmon on a Windows 10 VM, forwarded its logs to Splunk, and ran four hunts on my own harmless test activity. I found each test in Splunk and decided it was benign because I knew where it came from. I also fixed a permissions problem that blocked the Sysmon logs.

## Results

| Hunt | Result |
|---|---|
| Encoded PowerShell | 3 events, my test, benign |
| Discovery commands | 5 events within one second, my test, benign |
| Run key | 38 registry events, 2 Run key entries, both explained |
| PowerShell network | 2 events to Google on port 443, benign |

## What I would alert on

- `-EncodedCommand` when the parent is an Office app or a browser
- several discovery commands under one cmd.exe parent within a few seconds
- new Run key values that point to AppData, Temp or Public
- PowerShell connecting out on unusual ports or repeatedly to the same IP

## What I learned

- A config can be correct and still fail because of permissions. The log file showed errorCode=5 right away.
- Search by `source="*Sysmon*"`, not by the word Sysmon. My first search matched an unrelated event.
- Registry searches are noisy. Looking at the top values of a field helped me filter.
- Splunk shows UTC and my PC showed local time, so the times looked 5.5 hours apart.
- The default Sysmon config does not log every process or connection.

## Limits

This is one machine with simple tests, all run as Administrator. I did not build alerts or dashboards. The hunts are manual searches. I also did not run a negative hunt (for example, looking for shells started by Office apps).
