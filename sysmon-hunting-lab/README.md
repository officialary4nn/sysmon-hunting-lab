# Sysmon + Splunk threat hunting lab

I built this lab to learn how threat hunting works in practice. I installed Sysmon on a Windows 10 VM, sent its logs to Splunk, and then ran four small hunts using harmless test commands.

Everything here was done in my own VMware lab (Windows 10, Ubuntu with Splunk, Kali). The commands I ran are safe: printing text, `whoami`, a Run key that only opens Notepad, and a web request to google.com.

## What I did

1. Installed Sysmon with the SwiftOnSecurity config.
2. Forwarded the Sysmon log to Splunk with the Universal Forwarder.
3. Fixed a problem where Sysmon logs were not reaching Splunk (details in `setup.md`).
4. Ran four hunts and wrote down what I searched and what I found.

## The four hunts

| # | What I looked for | MITRE | Sysmon event |
|---|---|---|---|
| 1 | Encoded PowerShell commands | T1059.001 | 1 |
| 2 | Discovery commands run from cmd | T1059.003, T1033, T1016 | 1 |
| 3 | New Run key entry (persistence) | T1547.001 | 13 |
| 4 | PowerShell making a network connection | T1071.001 | 3 |

All four turned out to be my own test activity, so I closed them as benign. The write-up is in `hunts.md`.

## Files

- `setup.md`: how I set things up and the error I hit
- `hunts.md`: the four hunts
- `report.md`: short summary and what I learned
- `queries/queries.spl`: every search I used
- `evidence/`: screenshots, numbered in the order I took them

## What I learned

The part that taught me the most was the forwarder problem. Everything looked configured correctly, but no Sysmon data showed up, and only the log file `splunkd.log` told me why. I also learned how much noise a registry search can return before you filter it.
