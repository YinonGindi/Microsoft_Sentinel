# Windows DHCP Server audit logs to Microsoft Sentinel (ASimDhcpEventLogs)

Collects **Windows DHCP Server (IPv4) audit logs** with **Azure Monitor Agent** and normalizes each event to the **ASIM DHCP schema** at ingestion time, writing to the Microsoft Sentinel native table **`ASimDhcpEventLogs`**. No custom table, Logic App or collector script.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FYinonGindi%2FMicrosoft_Sentinel%2Frefs%2Fheads%2Fmain%2FConnectors%2FWindowsDHCP%2Fdeploy.json)

> **Status: experimental.** Microsoft documents Azure Monitor Agent text-file collection for **custom tables only**; sending it to the native `ASimDhcpEventLogs` table is not a documented scenario. The template and transform were validated offline (ARM-TTK, Bicep, transform run on sample lines). End-to-end ingestion into the native table is not yet confirmed, so test in a lab first.

## What it deploys

```text
DHCP server  (DhcpSrvLog-*.log)
     |   Azure Monitor Agent reads each line as one record
     v
Data collection endpoint (DCE)
     v
Data collection rule (DCR)   KQL transform: Windows DHCP CSV -> ASIM DHCP schema
     v
Microsoft Sentinel workspace  ->  ASimDhcpEventLogs
```

| Resource | Type | Purpose |
|---|---|---|
| Data collection endpoint | `Microsoft.Insights/dataCollectionEndpoints` | Endpoint used together with the rule |
| Data collection rule | `Microsoft.Insights/dataCollectionRules` | Reads the audit-log files, transforms each line and writes to `ASimDhcpEventLogs` |

The template does **not** assign the rule to any machine. See [After deployment](#after-deployment).

## Prerequisites

- **Microsoft Sentinel** enabled on the Log Analytics workspace.
- DHCP servers that are **Azure VMs or Azure Arc-enabled servers**, with DHCP audit logging turned on.
- Outbound HTTPS (443) from the servers to the Azure Monitor endpoints ([network requirements](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-network-configuration)).
- **Contributor** on the workspace's resource group (creates the DCE and DCR) and **Contributor** (or equivalent) on the DHCP servers (associates the rule and installs the agent).

## Deploy

1. Select **Deploy to Azure** above and sign in.
2. **Resource group**: choose the one that contains the Log Analytics workspace. The template looks the workspace up by name in that group.
3. **Workspace Name**: the name of the Sentinel-enabled workspace. Keep the other values unless you moved the DHCP audit-log folder.
4. If the resource group is in a different region than the workspace, set **Location** to the workspace's region.
5. Select **Review + create**, then **Create**.

Command line:

```bash
az deployment group create \
  --resource-group <workspace-resource-group> \
  --template-uri https://raw.githubusercontent.com/YinonGindi/Microsoft_Sentinel/refs/heads/main/Connectors/WindowsDHCP/deploy.json \
  --parameters workspaceName=<workspace-name>
```

## Parameters

| Parameter | Required | Default | Description |
|---|---|---|---|
| `workspaceName` | Yes | - | Name of the Sentinel-enabled Log Analytics workspace. Must be in the resource group you deploy to |
| `dataCollectionRuleName` | | `dcr-dhcp-asimdhcpeventlogs` | Name of the data collection rule |
| `dataCollectionEndpointName` | | `dce-dhcp-asimdhcpeventlogs` | Name of the data collection endpoint |
| `location` | | Resource group location | Region of the DCE and DCR. Must be the workspace's region |
| `logFilePath` | | `C:\Windows\System32\dhcp\DhcpSrvLog-*.log` | File pattern of the IPv4 audit logs on the DHCP server. The default is the standard folder; change it if the folder was moved |

## After deployment

The rule only collects from machines it is associated with.

1. Azure portal > **Monitor** > **Data Collection Rules** > `dcr-dhcp-asimdhcpeventlogs` > **Configuration** > **Resources** > **Add**.
2. Select the DHCP servers. The portal installs Azure Monitor Agent where it is missing and enables a system-assigned managed identity.
3. Wait 10-15 minutes for the agent to install and download the rule.
4. Generate DHCP activity (for example `ipconfig /renew` on a client), then query:

```kusto
ASimDhcpEventLogs
| where EventVendor == "Microsoft" and EventProduct == "DHCP Server"
| sort by TimeGenerated desc
| take 50
```

## What gets normalized

| Audit-log field | ASIM column |
|---|---|
| ID | `EventOriginalType` |
| Description | `EventMessage` |
| IP Address | `SrcIpAddr` |
| Host Name | `SrcHostname`, `SrcFQDN`, `SrcDomain` (split at the first dot; `SrcHostname` is the IP address when the name is empty) |
| MAC Address | `SrcMacAddr` (lower case, colon separated) |
| User Name | `SrcUsername`, `SrcUsernameType` |
| TransactionID | `DhcpSessionId` (empty when 0) |
| Dhcid | `DhcpSrcDHCId` |
| VendorClass hex / ASCII | `DhcpVendorClassId` / `DhcpVendorClass` |
| UserClass hex / ASCII | `DhcpUserClassId` / `DhcpUserClass` |
| Date, Time, QResult, Probationtime, CorrelationID, RelayAgentInformation, DnsRegError, file path | `AdditionalFields` |
| Server the log was read from | `DvcHostname`, `DvcFQDN`, `DvcDomain` |
| Derived | `EventType`, `EventSubType`, `EventResult`, `EventResultDetails`, `EventSeverity`, `DvcAction` |
| Fixed | `EventVendor` = Microsoft, `EventProduct` = DHCP Server, `EventSchema` = DhcpEvent, `EventSchemaVersion` = 1.0.0 |

Event IDs that are ingested:

| Event ID | `EventType` | `EventResult` |
|---|---|---|
| 10, 20, 21 | Assign | Success |
| 11 | Renew | Success |
| 12, 16, 17, 18, 23 | Release | Success |
| 13, 14, 15, 22, 33, 36 | Assign | Failure |
| 30 / 32 / 31, 34, 35 | DNS Update | NA / Success / Failure |

Every other line is dropped by the transform: the file header, log start/stop events (00-02), server authorization and rogue-detection events (50-64) and any other ID.

## Troubleshooting: no data in ASimDhcpEventLogs

Work through the checks in order; each one rules out a layer.

| # | Check | Where | Expected |
|---|---|---|---|
| 1 | Agent is running | Query 1 below; VM > Extensions: `AzureMonitorWindowsAgent` | Heartbeat rows; "Provisioning succeeded"; `MonAgentCore.exe` running |
| 2 | Rule is associated | DCR > Configuration > Resources | The DHCP server is listed |
| 3 | Agent downloaded the rule | Azure VM: `C:\WindowsAzure\Resources\AMADataStore.<vm-name>\mcs\mcsconfig.latest.xml` | File exists. If not: no association, no managed identity, or the instance metadata service is unreachable |
| 4 | Network | Firewall or proxy | Outbound 443 allowed to `global.handler.control.monitor.azure.com`, `<region>.handler.control.monitor.azure.com`, `<workspace-id>.ods.opinsights.azure.com`, `management.azure.com` and the DCE's endpoints (DCE > Overview) |
| 5 | Log lines are being written | `Get-ChildItem C:\Windows\System32\dhcp\DhcpSrvLog-*.log`, then `ipconfig /renew` on a client | Today's file grows after the rule is associated. Entries are collected as they are written |
| 6 | Pipeline | DCR > Metrics; Query 2 below | **Logs Rows Received per Min** above 0, **Logs Transformation Errors per Min** at 0, no `DCRLogErrors` rows |

```kusto
// Query 1 - agent heartbeat
Heartbeat
| where Category == "Azure Monitor Agent" and Computer == "<server-name>"
| take 10

// Query 2 - rule errors (first enable DCR > Diagnostic settings > category "Log Errors" > send to the workspace)
DCRLogErrors
| where _ResourceId contains "dcr-dhcp-asimdhcpeventlogs"
| sort by TimeGenerated desc
```

Reading the DCR metrics: received = 0 means the agent is not collecting (checks 1-5). Some dropped rows are normal because the transform drops the file header and non-event lines; investigate when every data line is dropped or transformation errors are above 0.

### Smoke test: separate the pipeline from DHCP activity

Lab only. Set `logFilePath` to `C:\dhcp-test\DhcpSrvLog-*.log` (redeploy, or edit the rule's file pattern), then on the associated server:

```powershell
New-Item -ItemType Directory -Force C:\dhcp-test | Out-Null
$f = 'C:\dhcp-test\DhcpSrvLog-test.log'
New-Item -ItemType File -Force $f | Out-Null
# wait about 5 minutes for the agent to pick up the rule, then append a sample event
Add-Content -Path $f -Value '11,12/05/26,17:53:36,Renew,10.20.0.12,host-b.example.test,A1B2C3D4E5F7,,100000002,0,,,,0x4D53465420352E30,MSFT 5.0,,,,0'
```

```kusto
ASimDhcpEventLogs
| where SrcIpAddr == "10.20.0.12"
```

- **The row appears**: the pipeline works. The real server is not writing new lines, or the agent cannot read them (checks 1-5). Restore the default path.
- **The row never appears** while the agent is healthy, the rule is associated and the DCR metrics show rows received: the native table is probably not accepting agent text-log data. Use a custom table (`Custom-<Name>_CL`) as the output stream, which is the documented path.

## Limitations

- IPv4 audit logs only. IPv6 logs (`DhcpV6SrvLog-*.log`) use a different layout and are not collected.
- `TimeGenerated`, `EventStartTime` and `EventEndTime` hold the collection time. The log's own date and time (server local time) are kept in `AdditionalFields.LogTimestamp`.
- Windows DHCP writes one file per weekday. Microsoft requires text logs to be append-only (overwritten content is lost), so confirm collection continues across the daily file rollover.
- The data collection endpoint is created with public network access enabled; adjust it if you use Private Link.

## Version history

| Version | Change |
|---|---|
| 1.1.0.2 | `EventCode` is typed as long so the data collection rule service accepts the `in (...)` comparisons |
| 1.1.0.1 | Rule description shortened to the 256-character service limit |
| 1.1.0.0 | Azure Monitor Agent file collection with the ASIM transform |

## Uninstall

Remove the rule's associations (DCR > Configuration > Resources), then delete the data collection rule and the data collection endpoint. Data already ingested stays in `ASimDhcpEventLogs` until its retention expires.

## References

- [Collect text logs with Azure Monitor Agent](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/data-collection-log-text)
- [ASIM DHCP schema](https://learn.microsoft.com/en-us/azure/sentinel/normalization-schema-dhcp)
- [Supported KQL in transformations](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-transformations-kql)
- [Monitor data collection rules (metrics and error logs)](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-monitor)
- [Troubleshoot Azure Monitor Agent on Windows](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-troubleshoot-windows-vm)
- [Azure Monitor Agent network requirements](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-network-configuration)
