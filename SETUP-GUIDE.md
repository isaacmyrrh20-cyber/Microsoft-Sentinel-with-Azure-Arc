# Setup guide: connecting servers to Microsoft Sentinel with Azure Arc

The full steps I followed in my lab, for Windows and Linux servers. Example names and addresses are made up.

[Back to the project summary](README.md)

## The steps at a glance

1. **Prepare:** check the server is supported, and take a backup or snapshot.
2. **Create the workspace,** if there isn't one already.
3. **Connect the server to Azure Arc:** generate a script in the Azure portal, then run it on the server.
4. **Send the logs to Sentinel:** install the connector, then create a data collection rule.
5. **Test it:** create a failed login, and find it in Sentinel.

## 1. Prepare

| What is needed | Detail |
|---|---|
| Supported system | Listed in Microsoft's [Azure Arc requirements](https://learn.microsoft.com/en-us/azure/azure-arc/servers/prerequisites) |
| A way back | A tested backup or a VM snapshot |
| Rights on the server | Local administrator on Windows, or `sudo` on Linux |
| Rights in Azure | Contributor on one resource group, removed after setup |
| Network | Outbound TCP 443 to Microsoft's [listed addresses](https://learn.microsoft.com/en-us/azure/azure-arc/servers/network-requirements). Arc needs no inbound ports |

## 2. Create the workspace

1. In the Azure portal, search for **Log Analytics workspaces** and click **Create**.
2. Choose the subscription, resource group, name and region. The region cannot be changed later.
3. Search for **Microsoft Sentinel**, click **Create**, select the workspace and click **Add**.
4. In the workspace, go to **Usage and estimated costs > Daily cap** and set a limit.

## 3. Connect the server to Azure Arc

### Windows

1. In the Azure portal, go to **Azure Arc > Machines > Onboard/Create > Onboard existing machines**.
2. Under **Add a single server**, click **Generate script**. Choose the resource group, region, **Windows** and **Public endpoint**.
3. Copy the script to the server's desktop.
4. In PowerShell as administrator, check that it points to the right resource group and region:

```powershell
cd $env:USERPROFILE\Desktop
Select-String -Path .\OnboardingScript.ps1 -Pattern "RESOURCE_GROUP|LOCATION"
```

5. Run it, and sign in when the browser opens:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force
.\OnboardingScript.ps1
```

6. Open a **new** administrator window and confirm that **Agent Status** says **Connected**:

```powershell
azcmagent show
```

### Linux

1. Prepare the server:

```bash
sudo dnf install -y wget tar rsyslog openssl gnupg2
sudo systemctl enable --now rsyslog
hostname
```

2. Generate the script in the portal, as for Windows, but choose **Linux**.
3. From the Windows PC, copy the script to the server:

```powershell
scp "$env:USERPROFILE\Downloads\OnboardingScript.sh" adminuser@10.0.0.25:~/
```

4. On the server, check it, then run it:

```bash
grep -iE "resourceGroup=|location=" ~/OnboardingScript.sh
bash ~/OnboardingScript.sh
```

5. Enter the code it shows at `https://login.microsoft.com/device`, on another computer.
6. Confirm the connection:

```bash
sudo azcmagent show
```

## 4. Send the logs to Sentinel

Arc only connects the server. A data collection rule says which logs to collect, and creating it makes Azure install the monitoring agent.

1. In Sentinel's **Content hub**, install **Windows Security Events** or **Syslog**.
2. Go to **Data connectors**, open the **via AMA** version, and click **Create data collection rule**.
3. Fill in the tabs:

| Tab | Windows | Linux |
|---|---|---|
| Resources | The server only | The server only |
| Collect | **Common** | `LOG_AUTH`, `LOG_AUTHPRIV` and `LOG_LOCAL0` at `LOG_INFO` |

4. Check the server's **Extensions** page in Azure Arc until the monitoring agent is installed.

### Make sure Windows records logins

Sentinel can only collect what Windows records. Check first:

```powershell
auditpol /get /category:"Logon/Logoff","Account Logon"
```

If **Logon** says **No Auditing**, find the policy that applies with `gpresult /r /scope computer`. Edit it in **Group Policy Management**, under **Computer Configuration > Policies > Windows Settings > Security Settings > Advanced Audit Policy Configuration > Audit Policies**:

| Folder | Setting | Value |
|---|---|---|
| Logon/Logoff | Audit Logon | Success and Failure |
| Logon/Logoff | Audit Special Logon | Success |
| Account Logon | Audit Kerberos Authentication Service | Success and Failure |

Apply it with `gpupdate /force`, then run the check again.

### Collect Docker container logs

Docker keeps container logs in its own files by default, so the monitoring agent does not see them.

1. Check where the containers log now. `json-file` means the logs stay inside Docker:

```bash
sudo docker inspect -f '{{.Name}} {{.HostConfig.LogConfig.Type}}' $(sudo docker ps -q)
```

2. Add this under each service in `compose.yaml`:

```yaml
    logging:
      driver: syslog
      options:
        syslog-facility: local0
        tag: "{{.Name}}"
```

3. Check the file and apply it. This recreates the changed containers:

```bash
sudo docker compose config -q
sudo docker compose up -d
```

## 5. Test it

**Connected** proves the link to Azure, not that logs are arriving. Create one failed login with a made-up account.

Windows server:

```powershell
net use \\<server>\IPC$ /user:<domain>\fakeuser WrongPass123
```

Linux server:

```powershell
ssh fakeuser@<server>
```

After a few minutes, look for it in Sentinel.

Windows:

```kusto
SecurityEvent
| where TimeGenerated > ago(1h)
| where EventID in (4624, 4625)
| summarize Logs = count(), Latest = max(TimeGenerated) by Computer, EventID
```

Linux:

```kusto
Syslog
| where TimeGenerated > ago(1h)
| where ProcessName startswith "sshd" and SyslogMessage has "Failed password"
| project TimeGenerated, Computer, SyslogMessage
```

## Problems and fixes

| What I saw | Cause | Fix |
|---|---|---|
| `azcmagent` was not recognised | The window was opened before the agent was installed | Opened a new administrator window |
| The Linux monitoring agent stayed on **Creating** | `gpg` was missing, so the download could not be verified | `sudo dnf install -y gnupg2` |
| Windows logs arrived without 4624 or 4625 | A Group Policy had switched login auditing off | Enabled it in that policy |
| The connector was missing | It had been installed in a different workspace | Installed it in the right one |
| Logs had the wrong time | The server's clock was behind after the VM was paused | Corrected the clock |

For a Linux agent that will not install, the installer log shows why:

```bash
sudo tail -20 /var/lib/GuestConfig/ext_mgr_logs/gc_ext.log
```
