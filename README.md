# Project: connecting servers to Microsoft Sentinel with Azure Arc

**Skills shown:** Azure Arc, Microsoft Sentinel, KQL, Windows Server, Group Policy, Linux, Docker, troubleshooting

*Environment: a lab that I built and run. Identifying details have been removed.*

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

Example detection, for repeated failed Windows logins:

```kusto
SecurityEvent
| where EventID == 4625
| summarize Failures = count() by Computer, IpAddress
| where Failures >= 5
```

## Problems I solved

| Problem | How I found it | Fix |
|---|---|---|
| Windows logs arrived, but no login events | `auditpol` showed that login auditing was off, and I traced it to a Group Policy | Enabled login auditing in that policy |
| The Linux monitoring agent would not install | The installer log showed that `gpg` was missing | Installed the package |
| Container logs do not reach Sentinel by default | Docker keeps them in its own files | Sent them to the server's log service |

## What I learned

1. **Connected does not mean working.** The Windows server was online and sending logs, but the most important events were missing. I now test with a real event from start to finish.
2. **Check the support list first.** My Linux version worked, but Microsoft does not list it as supported for Azure Arc. In production, I would use a supported version.
