# Project: connecting servers to Microsoft Sentinel with Azure Arc

**Skills shown:** Azure Arc, Microsoft Sentinel, KQL, Windows Server, Group Policy, Linux, Docker, troubleshooting

*Environment: a lab that I built and run. Identifying details have been removed.*

**[Read the full step-by-step setup guide](SETUP-GUIDE.md)**

## Summary

I connected a Windows domain controller and a Linux server running Docker to Microsoft Sentinel, so that their security logs could be searched and alerted on in one place.

```text
Server  →  Azure Arc  →  Azure Monitor Agent  →  Log Analytics workspace  →  Sentinel
```

## What I did

- Connected both servers to Azure with Azure Arc
- Collected Windows security events, Linux logins and Docker container logs using data collection rules
- Wrote and tested detections for repeated failed logins on Windows and Linux
- Set up an automatic email alert for each new case

The main commands and settings are at the end of this page. The [setup guide](SETUP-GUIDE.md) has every step.

## Problems I solved

| Problem | How I found it | Fix |
|---|---|---|
| Windows logs arrived, but no login events | `auditpol` showed that login auditing was off, and I traced it to a Group Policy | Enabled login auditing in that policy |
| The Linux monitoring agent would not install | The installer log showed that `gpg` was missing | Installed the package |
| Container logs do not reach Sentinel by default | Docker keeps them in its own files | Sent them to the server's log service |

## What I learned

1. **Connected does not mean working.** The Windows server was online and sending logs, but the most important events were missing. I now test with a real event from start to finish.
2. **Check the support list first.** My Linux version worked, but Microsoft does not list it as supported for Azure Arc. In production, I would use a supported version.

## Key commands and settings

### 1. Connect a server to Azure Arc

Azure generates the onboarding script. I checked its settings, ran it, then confirmed the connection.

Windows:

```powershell
Select-String -Path .\OnboardingScript.ps1 -Pattern "RESOURCE_GROUP|LOCATION"
.\OnboardingScript.ps1
azcmagent show
```

Linux:

```bash
grep -iE "resourceGroup=|location=" ~/OnboardingScript.sh
bash ~/OnboardingScript.sh
sudo azcmagent show
```

### 2. Choose which logs to collect

| Server | Data collection rule setting |
|---|---|
| Windows | Security events: Common |
| Linux | `LOG_AUTH`, `LOG_AUTHPRIV` and `LOG_LOCAL0` at `LOG_INFO` |

### 3. Record Windows logins

Set in Group Policy, under **Advanced Audit Policy Configuration > Audit Policies**:

| Setting | Value |
|---|---|
| Audit Logon | Success and Failure |
| Audit Special Logon | Success |
| Audit Kerberos Authentication Service | Success and Failure |

```powershell
gpupdate /force
auditpol /get /category:"Logon/Logoff","Account Logon"
```

### 4. Send Docker logs to the server's log service

Added to each service in `compose.yaml`:

```yaml
    logging:
      driver: syslog
      options:
        syslog-facility: local0
        tag: "{{.Name}}"
```

### 5. Detect repeated failed logins

Linux (SSH):

```kusto
Syslog
| where ProcessName startswith "sshd" and SyslogMessage has "Failed password"
| extend SourceIP = extract(@"from (\S+) port", 1, SyslogMessage)
| extend TargetUser = extract(@"for (?:invalid user )?(\S+) from", 1, SyslogMessage)
| summarize Failures = count(), Users = make_set(TargetUser), FirstSeen = min(TimeGenerated), LastSeen = max(TimeGenerated) by Computer, SourceIP
| where Failures >= 5
```

Windows:

```kusto
SecurityEvent
| where EventID == 4625
| summarize Failures = count(), Users = make_set(TargetAccount, 100), FirstSeen = min(TimeGenerated), LastSeen = max(TimeGenerated) by Computer, IpAddress
| where Failures >= 5
```

Both rules run every 15 minutes and look back 30 minutes.
