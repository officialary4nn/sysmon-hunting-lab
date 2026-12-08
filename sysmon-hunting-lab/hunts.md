# Hunts

For each hunt I wrote a guess about what an attacker might do, ran a harmless version of it, and then searched for it in Splunk.

## Hunt 1: encoded PowerShell

Attackers sometimes encode a PowerShell command in Base64 so it is harder to read. I ran:

```powershell
$cmd = 'Write-Host "hunt test"'
$enc = [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($cmd))
powershell.exe -EncodedCommand $enc
```

It printed `hunt test` (screenshot 10). In Splunk:

```spl
index="windows" source="*Sysmon*" EventCode=1 EncodedCommand
```

I got 3 events (screenshot 11). The one I wanted had `-EncodedCommand` in the CommandLine, powershell.exe as both the process and its parent, user ary4n, and integrity level High because I used an admin shell (screenshot 12). The Base64 text in the log decodes to `Write-Host "hunt test"`.

Verdict: my own test. I would treat it differently if the parent was Word or a browser.

## Hunt 2: discovery commands

After getting into a machine, attackers often run commands like `whoami` and `net user` to look around. I ran them together from cmd:

```powershell
cmd.exe /c "whoami && hostname && ipconfig && net user"
```

Search:

```spl
index="windows" source="*Sysmon*" EventCode=1 whoami
```

5 events, all within the same second (screenshots 13, 14). The `net.exe` event showed `ParentImage` as cmd.exe and `ParentCommandLine` as my whole command (screenshot 15). I liked that the parent command line shows the full chain in one event.

Verdict: my own test. A bunch of discovery commands under one cmd.exe within a second looks automated, so that is the pattern I would alert on.

## Hunt 3: Run key persistence

Programs in the Run key start at logon, which is a common persistence trick. I added a test entry that opens Notepad:

```powershell
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v HuntTest /t REG_SZ /d "C:\Windows\System32\notepad.exe" /f
```

Search for all registry sets:

```spl
index="windows" source="*Sysmon*" EventCode=13
```

This gave 38 events and most were not interesting. 35 of them came from svchost.exe (Windows application inventory), which I saw by looking at the `Image` field values (screenshots 17, 18, 21). Looking at `TargetObject` values showed the two real Run key entries: my `HuntTest` and the normal `MicrosoftEdgeAutoLaunch` entry (screenshot 19). The `Image` list also had one reg.exe event, which fits my command.

Verdict: my own test, and Edge's entry is normal. Neither points to AppData or Temp. To clean up I need to run:

```powershell
reg delete "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v HuntTest /f
```

## Hunt 4: PowerShell network connection

I made PowerShell connect to a website:

```powershell
Invoke-WebRequest -Uri "https://google.com" -UseBasicParsing | Select-Object StatusCode
```

Search:

```spl
index="windows" source="*Sysmon*" EventCode=3 powershell
```

2 events (screenshots 22, 23). The connection went out over TCP to an IPv6 address in Google's range (2001:4860::/32) on port 443 (screenshot 24). Sysmon did not fill in a hostname, so I had to judge from the IP.

One thing I noticed: the ProcessGuid of this PowerShell process is the same as the ParentProcessGuid in Hunt 1. So the encoded command and this connection came from the same PowerShell window. That is a good way to connect events across searches.

Verdict: my own test. I would be more suspicious of an unusual port, an unknown IP, or the same IP being contacted over and over.
