# Intune Cloud PKI Audit Events – Microsoft Sentinel CCF Connector

This solution ingests **Microsoft Intune Cloud PKI audit events** into Microsoft Sentinel by polling the Microsoft Graph endpoint `deviceManagement/auditEvents` using the **Codeless Connector Framework (CCF)**.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FYinonGindi%2FMicrosoft_Sentinel%2Frefs%2Fheads%2Fmain%2FConnectors%2FCloudPKI%2Fdeploy.json)

> **Why Graph and not Intune Diagnostic Settings?**
> Cloud PKI administrative events are visible in **Intune admin center → Tenant administration → Audit logs**, but in practice they were not observed in the `IntuneAuditLogs` table exported through Intune Diagnostic Settings. Microsoft documents Graph `deviceManagement/auditEvents` as a supported way to retrieve Cloud PKI audit logs ([Microsoft Cloud PKI audit logs](https://learn.microsoft.com/en-us/intune/cloud-pki/audit-logs)), so this connector uses that path.

---

## Table of contents

1. [Architecture](#architecture)
2. [Files](#files)
3. [Prerequisites](#prerequisites)
4. [Template walkthrough](#template-walkthrough)
   - [Parameters](#parameters)
   - [Variables](#variables)
   - [Resources](#resources)
5. [Data flow and schema](#data-flow-and-schema)
   - [Cloud PKI activity types](#cloud-pki-activity-types)
6. [Deployment](#deployment)
   - [Upgrading from an earlier version](#upgrading-from-an-earlier-version)
7. [Connecting the connector](#connecting-the-connector)
8. [Testing the app registration (PowerShell)](#testing-the-app-registration-powershell)
9. [Validation queries](#validation-queries)
10. [Monitoring and health](#monitoring-and-health)
11. [Troubleshooting](#troubleshooting)
12. [Limitations](#limitations)
13. [Uninstalling](#uninstalling)
14. [Security considerations](#security-considerations)
15. [Version history](#version-history)

---

## Architecture

```
Intune Cloud PKI
      │  (admin actions → Intune audit events)
      ▼
Microsoft Graph  GET /v1.0/deviceManagement/auditEvents
      │  $filter = activityDateTime gt {start} and activityDateTime le {end}
      ▼
Sentinel CCF RestApiPoller  (OAuth2 client_credentials, every 5 min)
      │
      ▼
Data Collection Endpoint (DCE)
      │
      ▼
Data Collection Rule (DCR)  → transform: keep Cloud PKI events only
      │
      ▼
Log Analytics / Sentinel  →  CloudPKIAudit_CL
```

---

## Files

| File | Purpose |
|---|---|
| `intunecloudpkiaudit.json` (published as `deploy.json` in the repository) | ARM template (Content Hub–style CCF solution) |
| `README_IntuneCloudPKIAudit.md` | This document, including the PowerShell test script |

---

## Prerequisites

### Licensing

| Requirement | Why |
|---|---|
| **Active Intune license** for the tenant | Microsoft Graph Intune APIs (including `deviceManagement/auditEvents`) require it |
| **Microsoft Cloud PKI license** (Intune Suite or standalone add-on) | Cloud PKI must be in use to generate Cloud PKI audit events |
| **Microsoft Sentinel** enabled on the Log Analytics workspace | Required for the connector definition, content package and data connector |

### Azure permissions (person deploying)

| Scope | Role | Used for |
|---|---|---|
| Resource group of the workspace | **Contributor** (or Log Analytics Contributor + Monitoring Contributor) | Creating the custom table and DCR when you click **Connect** (and the DCE, if the workspace has none yet) |
| Sentinel workspace | **Microsoft Sentinel Contributor** | Creating the connector definition, content templates, content package, and clicking **Connect** |

> Deploy the template **into the same resource group as the Log Analytics workspace** – the template resolves the workspace, and the DCE and DCR that **Connect** creates, in the deployment resource group.

### Entra ID (app registration)

| Requirement | Details |
|---|---|
| Role to create the app | Application Administrator / Cloud Application Administrator (or app creation allowed for users) |
| Role to grant consent | **Privileged Role Administrator** or **Global Administrator** (admin consent for Microsoft Graph application permissions) |
| App registration | Single-tenant app with a **client secret** |
| Graph permission | **Application** permission `DeviceManagementApps.Read.All` – least privileged permission listed for `GET /deviceManagement/auditEvents`. `DeviceManagementApps.ReadWrite.All` also works but is **not** needed |
| Admin consent | **Required** – without it the token contains no roles and Graph returns 403 |

**Create the app (portal):**

1. **Entra admin center → App registrations → New registration** → name e.g. `Sentinel-CloudPKI-Audit` → *Accounts in this organizational directory only* → **Register**.
2. Copy the **Application (client) ID** and **Directory (tenant) ID**.
3. **API permissions → Add a permission → Microsoft Graph → Application permissions** → `DeviceManagementApps.Read.All` → **Add**.
4. **Grant admin consent for &lt;tenant&gt;** → status must show **Granted**.
5. **Certificates & secrets → New client secret** → copy the **Value** (not the Secret ID) and note the expiry date.

### Intune / Cloud PKI

| Requirement | Details |
|---|---|
| Cloud PKI configured | At least one root/issuing CA exists |
| Audit events present | Cloud PKI actions are visible in **Intune admin center → Tenant administration → Audit logs** |
| Test event (recommended) | Perform a harmless change (e.g. edit a CA description) before testing so there is fresh data |

### Network / tooling

| Requirement | Details |
|---|---|
| Outbound from Sentinel | No configuration needed – CCF runs in Microsoft's cloud and calls `login.microsoftonline.com` and `graph.microsoft.com` |
| Test machine (PowerShell) | PowerShell ISE / Windows PowerShell 5.1 or PowerShell 7, outbound HTTPS to `login.microsoftonline.com` and `graph.microsoft.com` |
| Deployment (optional) | Azure CLI if deploying from the command line |

---

## Template walkthrough

The template follows the standard Microsoft Sentinel solution layout used by Content Hub codeless connectors (the same layout as shipped solutions such as CyberArk Audit). Two **content templates** are stored with the solution and are deployed by Sentinel when the user clicks **Connect**: a `DataConnector` template that creates the DCR and the custom table, and a `ResourcesDataConnector` template that creates the poller. Only the connector definition, its metadata and the content package are deployed directly.

### Parameters

| Parameter | Default | Description |
|---|---|---|
| `location` | `resourceGroup().location` | Not used directly; required by arm-ttk (`Location-Should-Not-Be-Hardcoded`) |
| `workspace-location` | *(empty)* | Region of the Log Analytics workspace. **Must match the workspace region.** |
| `subscription` | Current subscription ID | Subscription where Sentinel is deployed |
| `resourceGroupName` | Current resource group | Resource group where Sentinel is deployed |
| `workspace` | *(empty)* | Log Analytics workspace name |
| `supportEmail` | `support@microsoft.com` | Support contact email shown as author and support contact in Content Hub. Optional – override it to show your own |

> Credentials (tenant ID, client ID, secret) are **not** ARM parameters. They are entered in the connector page and passed to the poller only when you click **Connect**.

### Variables

| Variable | Value | Purpose |
|---|---|---|
| `_solutionName` | `Intune Cloud PKI Audit` | Display name in Content Hub |
| `_solutionVersion` | `3.0.0` | Solution version – Microsoft requires 3.0.0 or higher for the content-template layout |
| `solutionId` | `custom.intune-cloudpki-audit` | Unique solution ID |
| `email` | `[parameters('supportEmail')]` | Support contact, taken from the `supportEmail` parameter |
| `tableName` | `CloudPKIAudit_CL` | Destination custom table |
| `dcrName` | `dcr-cloudpkiaudit-<hash>` | Data Collection Rule name. The suffix is a 13-character hash of the resource group and workspace, so the name is unique per workspace and always 31 characters (DCR names are limited to 64) |
| `dataCollectionEndpointId` | `.../dataCollectionEndpoints/<workspace>` | DCE named after the workspace (CCF convention): one DCE per workspace, shared by all codeless connectors. Like shipped solutions, this template does not create it |
| `_dataConnectorContentIdConnectorDefinition1` | `IntuneCloudPKIAuditDefinition` | Connector definition ID |
| `_dataConnectorContentIdConnections1` | `IntuneCloudPKIAuditConnections` | Connection (poller) content ID |
| `dataConnectorCCPVersion` | `1.0.0` | Version of the connector content |

### Resources

The template deploys **5 resources**. Two of them are *content templates*: Sentinel stores them with the solution and deploys them when you click **Connect**.

#### 1. Content template – `contentTemplates` (kind `DataConnector`)

Stored with the solution and deployed on **Connect**. Its inner template creates, in this order:

- the **connector definition** (an identical copy of resource 2) and its **metadata**;
- the **Data Collection Rule** `dcr-cloudpkiaudit-<hash>`;
- the custom table **`CloudPKIAudit_CL`** with 90-day retention and the output schema (see [Data flow and schema](#data-flow-and-schema)).

Its `contentId` is the connector definition ID (`IntuneCloudPKIAuditDefinition`). **Connect** looks this template up by that ID; if it is missing, Connect fails with *content template … not found* (see [Troubleshooting](#troubleshooting)).

The DCR sends data through the data collection endpoint (DCE) named after the workspace. This template does not create the DCE (shipped codeless connectors don't either) – there is one DCE per workspace, shared by every codeless connector.

Data Collection Rule details:

- **Input stream:** `Custom-CloudPKIAudit` – mirrors the raw Graph `auditEvent` fields (camelCase).
- **Destination:** the Sentinel workspace.
- **Transform (KQL):**

```kql
source
| where activityType contains 'CloudCertificationAuthority'
    or displayName contains 'CloudCertificationAuthority'
    or tostring(resources) contains 'CloudCertificationAuthority'
| extend TimeGenerated = activityDateTime
| project TimeGenerated,
          Id = id,
          DisplayName = displayName,
          ComponentName = componentName,
          Activity = activity,
          ActivityDateTime = activityDateTime,
          ActivityType = activityType,
          ActivityOperationType = activityOperationType,
          ActivityResult = activityResult,
          CorrelationId = correlationId,
          Category = category,
          InitiatedByUpn = tostring(actor.userPrincipalName),
          InitiatedByAppId = tostring(actor.applicationId),
          InitiatedByIp = tostring(actor.ipAddress),
          Actor = actor,
          Resources = resources
```

What the transform does:

- **Filters** all Intune audit events down to Cloud PKI only (the Graph endpoint returns every Intune audit event).
- Uses `contains` (substring), **not** `has` (whole-term match). Microsoft documents ten Cloud PKI actions (see [Cloud PKI activity types](#cloud-pki-activity-types)). Two of them – `Search CloudCertificationAuthorityLeafCertificate` and `RevokeLeafCertAsync CloudCertificationAuthorityLeafCertificate` – contain `CloudCertificationAuthority` only inside the longer word `CloudCertificationAuthorityLeafCertificate`, so `has` would silently drop them, including leaf-certificate revocations.
- **Sets `TimeGenerated`** to the real event time (`activityDateTime`) instead of ingestion time.
- **Flattens** the actor (UPN, app ID, IP) into dedicated columns for easier detection rules.
- Keeps the full `actor` and `resources` objects as `dynamic` for investigation.

> If the Cloud PKI `activityType` values in your tenant differ, adjust the `where` clause. The PowerShell test script below prints the real values.

#### 2. Connector definition – `dataConnectorDefinitions` (kind `Customizable`)

Deployed directly. Defines the connector page in the Sentinel data connectors gallery:

- Title, description, sample queries, "last data received" query.
- Connectivity criteria: `HasDataConnectors` (shows **Connected** once a poller exists).
- Permissions section (workspace RW + Graph application permission).
- **Instruction steps** with UI inputs: `tenantId`, `clientId`, `clientSecret` (password box) and a **Connect** toggle button.

#### 3. Connector definition metadata – `workspaces/providers/metadata`

Links the connector definition to the solution and declares its dependency on the connection content (`IntuneCloudPKIAuditConnections`).

#### 4. Connection content template – `contentTemplates` (kind `ResourcesDataConnector`)

Stored with the solution. Its inner `mainTemplate` runs after the `DataConnector` template when **Connect** is clicked. It deploys:

- Metadata for the connection.
- The **RestApiPoller** data connector:

| Section | Setting | Value |
|---|---|---|
| (root) | `connectorDefinitionName` | `IntuneCloudPKIAuditDefinition` (the definition ID, hard-coded as in shipped solutions) |
| `auth` | `type` | `OAuth2` (`client_credentials`) |
| | `TokenEndpoint` | `https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/token` |
| | `Scope` | `https://graph.microsoft.com/.default` |
| `request` | `apiEndpoint` | `https://graph.microsoft.com/v1.0/deviceManagement/auditEvents` |
| | `httpMethod` | `GET` |
| | `queryWindowInMin` | `5` |
| | `queryTimeFormat` | `yyyy-MM-ddTHH:mm:ssZ` |
| | `queryParameters.$filter` | `activityDateTime gt {_QueryWindowStartTime} and activityDateTime le {_QueryWindowEndTime}` |
| | `rateLimitQps` / `retryCount` / `timeoutInSeconds` | `1` / `3` / `60` |
| `paging` | `pagingType` | `NextPageUrl` |
| | `nextPageTokenJsonPath` | `$['@odata.nextLink']` |
| `response` | `eventsJsonPaths` | `$.value` |
| `dcrConfig` | `streamName` | `Custom-CloudPKIAudit` |
| | `dataCollectionEndpoint`, `dataCollectionRuleImmutableId` | Filled in by Sentinel at **Connect** from the DCR it has just created |

> Inside this content template only the values that must be created at **Connect** time are escaped with `[[` (the poller name with its new GUID, the credentials, and the DCR endpoint and immutable ID). Everything the portal reads as plain text is resolved when the solution is deployed, as in shipped solutions: the metadata `name` and `parentId` and the poller `location`. This matters because the portal turns the last `/` part of each resource name into an ARM deployment name, which is limited to 64 characters – an escaped metadata name would be read as the raw expression (78 characters) and Connect would fail. Do not add or remove `[[` here without checking this. The `DataConnector` content template is the opposite: none of its expressions are escaped, so the stored template holds the final names.

**How the `activityDateTime` filter works:** every 5 minutes CCF substitutes `{_QueryWindowStartTime}` and `{_QueryWindowEndTime}` with the current window boundaries, so each poll only retrieves events whose `activityDateTime` falls inside that window. Using `gt` / `le` prevents duplicates at window edges. Results larger than one page are retrieved by following `@odata.nextLink`.

#### 5. Content package – `contentPackages`

Registers the whole thing as a **Solution** in Content Hub (name, version, author, support, dependencies, categories).

---

## Data flow and schema

**Input (DCR stream `Custom-CloudPKIAudit`) → Output (`CloudPKIAudit_CL`)**

| Graph field (input) | Type | Table column (output) | Type |
|---|---|---|---|
| `activityDateTime` | datetime | `TimeGenerated`, `ActivityDateTime` | datetime |
| `id` | string | `Id` | string |
| `displayName` | string | `DisplayName` | string |
| `componentName` | string | `ComponentName` | string |
| `activity` | string | `Activity` | string |
| `activityType` | string | `ActivityType` | string |
| `activityOperationType` | string | `ActivityOperationType` | string |
| `activityResult` | string | `ActivityResult` | string |
| `correlationId` | string | `CorrelationId` | string |
| `category` | string | `Category` | string |
| `actor` | dynamic | `Actor`, `InitiatedByUpn`, `InitiatedByAppId`, `InitiatedByIp` | dynamic / string |
| `resources` | dynamic | `Resources` | dynamic |

### Cloud PKI activity types

Microsoft documents ten Cloud PKI audit actions ([source](https://learn.microsoft.com/en-us/intune/cloud-pki/audit-logs)). Graph returns each as `<operation> <entity>` in `activityType`. All of them contain `CloudCertificationAuthority`, so the transform keeps all ten.

| `activityType` | Meaning | Kind |
|---|---|---|
| `Create CloudCertificationAuthority` | Creates a CA | Write |
| `Patch CloudCertificationAuthority` | Updates CA properties | Write |
| `Delete CloudCertificationAuthority` | Deletes a CA | Write |
| `ChangeCloudCertificationAuthorityStatusAsync CloudCertificationAuthority` | Changes a CA's status | Write |
| `UploadExternallySignedCertificationAuthorityCertificateAsync CloudCertificationAuthority` | Uploads an externally signed CA certificate | Write |
| `RevokeCloudCertificationAuthorityCertificateAsync CloudCertificationAuthority` | Revokes a CA certificate (renders it invalid) | Write |
| `RevokeLeafCertAsync CloudCertificationAuthorityLeafCertificate` | Revokes a leaf certificate | Write |
| `Search CloudCertificationAuthority` | Searches CAs | Read |
| `Get CloudCertificationAuthority` | Reads one CA | Read |
| `Search CloudCertificationAuthorityLeafCertificate` | Lists leaf certificates issued by a CA | Read |

The three read actions are ingested too. They can be noisy – exclude them in detection rules (see [Validation queries](#validation-queries)).

---

## Deployment

The template asks for these values:

- **Resource group** – the Sentinel workspace's resource group
- **Workspace-location** – the workspace region (e.g. `westeurope`)
- **Workspace** – the workspace name
- **Support Email** – optional; leave the default (`support@microsoft.com`) or enter your own contact

**Option 1 – Deploy to Azure button (recommended).** Sign in with an account that has the roles listed under [Prerequisites](#prerequisites) and select the button. It opens the Azure portal's custom deployment page with this template already loaded from the repository (`Connectors/CloudPKI/deploy.json`); enter the values above and choose **Review + create**.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FYinonGindi%2FMicrosoft_Sentinel%2Frefs%2Fheads%2Fmain%2FConnectors%2FCloudPKI%2Fdeploy.json)

**Option 2 – Paste the template in the portal.** Azure portal → **Deploy a custom template** → **Build your own template in the editor** → paste the JSON → **Save**, enter the values above and choose **Review + create**.

**Option 3 – Azure CLI:**

```bash
az deployment group create \
  --resource-group <rg-name> \
  --template-file intunecloudpkiaudit.json \
  --parameters workspace=<workspace-name> workspace-location=<region>
```

The support contact defaults to `support@microsoft.com`; add `supportEmail=<email>` to the `--parameters` list to use your own.

The deployment only registers the solution and the connector page. The DCR and the table are created when you click **Connect** (next section).

### Upgrading from an earlier version

Redeploy this template over the existing solution (same resource group and parameters); nothing needs to be deleted first. Earlier versions (1.x) deployed the table, DCE and DCR directly and had no `DataConnector` content template, so **Connect** failed with *content template IntuneCloudPKIAuditDefinition not found*. The table, DCE and DCR created by those versions are left in place. **Connect** re-uses the table and the DCE and creates a new DCR named `dcr-cloudpkiaudit-<hash>`; if a DCR named `dcr-cloudpkiaudit-<workspace>` exists from an old version, it is no longer used and can be deleted. If Content Hub still shows the old version afterwards, uninstall the solution first (see [Uninstalling](#uninstalling)) and deploy again.

---

## Connecting the connector

1. Open the connector gallery – **Microsoft Sentinel → Data connectors** (Azure portal) or **Microsoft Sentinel → Setup & configuration → Data & connectors** (Defender portal; Sentinel moves to the Defender portal only after 31 March 2027) – and search **Intune Cloud PKI Audit Events (via Microsoft Graph)** → **Open connector page**.
2. Enter **Tenant ID**, **Client ID**, **Client Secret**.
3. Click **Connect**. Sentinel creates the DCR and the table, then the poller.
4. Wait for the first polling cycle (a few minutes) and check the table.

> Run the PowerShell test below **before** clicking Connect to confirm the app can actually read the data.

---

## Testing the app registration (PowerShell)

This code performs the same calls as the connector: client-credentials token → Graph `auditEvents` with the same `activityDateTime` filter → `@odata.nextLink` paging → same Cloud PKI filter as the DCR transform. No modules are required.

**How to run:**

1. Open **PowerShell ISE**.
2. Paste the whole block below into the script pane (**File → New** if the pane isn't visible).
3. Set `$TenantId`, `$ClientId`, `$LookbackHours` and (optionally) `$GraphVersion` at the top.
4. Press **F5** (Run Script). You'll be prompted for the client secret.

Nothing needs to be saved to disk. The secret is entered in a secure prompt, so it isn't left in the script pane. To test another time range, change `$LookbackHours` and press **F5** again.

```powershell
<#
  Test Entra app -> Microsoft Graph -> Intune Cloud PKI audit events
  Paste into PowerShell ISE and press F5 - no need to save as a file
  Mirrors the CCF poller: client_credentials + activityDateTime filter + @odata.nextLink paging
#>

# ===== SET THESE VALUES =====
$TenantId      = '<tenant-guid>'
$ClientId      = '<app-client-id>'
$LookbackHours = 24
$GraphVersion  = 'v1.0'   # the connector uses v1.0; Microsoft's Cloud PKI article shows 'beta' - compare both
# ============================

$ErrorActionPreference = 'Stop'
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

try {
    # --- 1. Secret (prompted, not stored in script pane/history) ---
    $secSecret    = Read-Host -Prompt 'Client secret' -AsSecureString
    $clientSecret = (New-Object System.Net.NetworkCredential('', $secSecret)).Password

    # --- 2. Get token (client credentials) ---
    Write-Host "`n[1] Requesting token..." -ForegroundColor Cyan
    $tokenResp = Invoke-RestMethod -Method POST `
        -Uri "https://login.microsoftonline.com/$TenantId/oauth2/v2.0/token" `
        -ContentType 'application/x-www-form-urlencoded' `
        -Body @{
            client_id     = $ClientId
            client_secret = $clientSecret
            grant_type    = 'client_credentials'
            scope         = 'https://graph.microsoft.com/.default'
        }
    $token = $tokenResp.access_token
    Write-Host "    Token OK (expires in $($tokenResp.expires_in)s)" -ForegroundColor Green

    # --- 3. Decode token and show granted application roles ---
    $payload = $token.Split('.')[1].Replace('-', '+').Replace('_', '/')
    switch ($payload.Length % 4) { 2 { $payload += '==' } 3 { $payload += '=' } }
    $claims = [System.Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($payload)) | ConvertFrom-Json

    Write-Host "`n[2] Graph application roles in token:" -ForegroundColor Cyan
    if ($claims.roles) { $claims.roles | ForEach-Object { Write-Host "    - $_" } }
    else { Write-Warning 'No roles in token - add Graph APPLICATION permissions and grant admin consent.' }

    # --- 4. Call auditEvents with the same filter as the connector ---
    $end    = (Get-Date).ToUniversalTime()
    $start  = $end.AddHours(-$LookbackHours)
    $fmt    = 'yyyy-MM-ddTHH:mm:ssZ'
    $inv    = [System.Globalization.CultureInfo]::InvariantCulture   # keeps the year correct on Thai/Arabic/Persian calendars
    $filter = "activityDateTime gt $($start.ToString($fmt, $inv)) and activityDateTime le $($end.ToString($fmt, $inv))"

    $uri     = "https://graph.microsoft.com/$GraphVersion/deviceManagement/auditEvents?`$filter=$([uri]::EscapeDataString($filter))"
    $headers = @{ Authorization = "Bearer $token"; Accept = 'application/json' }

    Write-Host "`n[3] GET auditEvents ($GraphVersion)" -ForegroundColor Cyan
    Write-Host "    Filter: $filter"

    $all  = New-Object System.Collections.Generic.List[object]
    $page = 0
    do {
        $page++
        $resp = Invoke-RestMethod -Method GET -Uri $uri -Headers $headers
        $resp.value | ForEach-Object { $all.Add($_) }
        Write-Host "    Page $page : $(@($resp.value).Count) events"
        $uri = $resp.'@odata.nextLink'
    } while ($uri)

    Write-Host "    Total audit events: $($all.Count)" -ForegroundColor Green

    # --- 5. Apply the same Cloud PKI filter as the DCR transform ---
    $pki = @($all | Where-Object {
        $_.activityType -like '*CloudCertificationAuthority*' -or
        $_.displayName  -like '*CloudCertificationAuthority*' -or
        ($_.resources | ConvertTo-Json -Depth 10 -Compress) -like '*CloudCertificationAuthority*'
    })

    Write-Host "`n[4] Cloud PKI events: $($pki.Count)" -ForegroundColor Cyan

    if ($pki.Count -gt 0) {
        $pki | Select-Object activityDateTime, activityType, activityResult, componentName,
            @{n='InitiatedBy'; e={ if ($_.actor.userPrincipalName) { $_.actor.userPrincipalName } else { $_.actor.applicationDisplayName } }} |
            Sort-Object activityDateTime -Descending | Format-Table -AutoSize | Out-String -Width 300 | Write-Host

        Write-Host "Sample raw event (matches DCR input stream):" -ForegroundColor Cyan
        $pki | Select-Object -First 1 | ConvertTo-Json -Depth 10 | Write-Host
    }
    else {
        Write-Host "    No Cloud PKI events in the last $LookbackHours h. Distinct activityType values returned:" -ForegroundColor Yellow
        $all | Group-Object activityType | Sort-Object Count -Descending |
            Select-Object Count, Name -First 20 | Format-Table -AutoSize | Out-String -Width 300 | Write-Host
    }
}
catch {
    $status = $null
    if ($_.Exception.Response) { $status = [int]$_.Exception.Response.StatusCode }
    Write-Host "`nFAILED (HTTP $status): $($_.Exception.Message)" -ForegroundColor Red
    if ($_.ErrorDetails.Message) { Write-Host $_.ErrorDetails.Message -ForegroundColor Red }
    if ($status -eq 401) { Write-Warning 'Unauthorized: check tenant ID, client ID and secret.' }
    if ($status -eq 403) { Write-Warning 'Forbidden: app lacks DeviceManagementApps.Read.All (application) or admin consent.' }
    if ($status -eq 400) { Write-Warning 'Bad request: check the activityDateTime filter format.' }
}
finally {
    # cleanup - remove the secret and both tokens (access token + the Authorization header) from the session; $all / $pki stay for inspection
    Remove-Variable -Name clientSecret, secSecret, token, tokenResp, headers, claims, payload -ErrorAction SilentlyContinue
}
```

### Reading the results

| Step | Checks | If it fails |
|---|---|---|
| **[1] Token** | Tenant ID, client ID, secret | Wrong/expired secret, wrong client ID or tenant |
| **[2] Roles** | Graph application permissions in the token | No roles → add **application** permission and **grant admin consent** |
| **[3] auditEvents** | Permission to the endpoint + filter syntax | **403** → permission insufficient; **400** → `activityDateTime` filter rejected |
| **[4] Cloud PKI** | Same filter as the DCR transform | 0 events → the output lists the real `activityType` values; adjust the DCR `where` clause |

> **Tip:** perform a harmless Cloud PKI action first (e.g. edit and save a CA description), then set `$LookbackHours = 2` and press **F5** to guarantee a fresh event.
>
> **v1.0 vs beta:** the connector polls `v1.0`, but Microsoft's Cloud PKI audit-logs article shows `beta`. Run the script once with `$GraphVersion = 'v1.0'` and once with `'beta'`: the Cloud PKI counts should match. If `beta` returns more, change `apiEndpoint` in the template to `/beta/`.

---

## Validation queries

**Data is arriving:**

```kql
CloudPKIAudit_CL
| summarize Events = count(), LastEvent = max(TimeGenerated)
```

**Latest events:**

```kql
CloudPKIAudit_CL
| sort by TimeGenerated desc
| project TimeGenerated, ActivityType, ActivityResult, InitiatedByUpn, InitiatedByAppId, InitiatedByIp
| take 50
```

**Events per activity type (confirms the filter keeps all Cloud PKI actions):**

```kql
CloudPKIAudit_CL
| summarize Events = count(), LastEvent = max(TimeGenerated) by ActivityType
| sort by Events desc
```

**Write operations only (hides the Search / Get noise):**

```kql
CloudPKIAudit_CL
| where ActivityType !startswith "Search " and ActivityType !startswith "Get "
| project TimeGenerated, ActivityType, ActivityResult, InitiatedByUpn, InitiatedByAppId, InitiatedByIp
| sort by TimeGenerated desc
```

**High-risk operations (CA creation / deletion / revocation / status change / external CA certificate upload):**

```kql
CloudPKIAudit_CL
| where ActivityType startswith "Create "
    or ActivityType contains "Delete"
    or ActivityType contains "Revoke"
    or ActivityType contains "ChangeCloudCertificationAuthorityStatus"
    or ActivityType contains "UploadExternallySigned"
| project TimeGenerated, ActivityType, ActivityResult, InitiatedByUpn, InitiatedByIp, Resources
```

---

## Monitoring and health

**DCR error logs.** Ingestion and transformation errors are written to the `DCRLogErrors` table, which only exists after you enable it: open the DCR whose name starts with `dcr-cloudpkiaudit-` (in the workspace's resource group) → **Diagnostic settings** → add a setting with category **Log Errors** → send to the Sentinel workspace. Then:

```kql
DCRLogErrors
| where TimeGenerated > ago(1d)
| where _ResourceId has "dcr-cloudpkiaudit"
| project TimeGenerated, OperationName, InputStreamId, Message
| sort by TimeGenerated desc
```

**DCR metrics** (DCR → **Metrics**): compare **Logs Rows Received per Min** with **Logs Rows Dropped per Min**. The dropped count includes rows removed by the transform's `where` filter, so it is normally high (all non-Cloud PKI Intune events). If rows are received but nothing reaches the table, the `where` clause is dropping everything – check the `activityType` values with the PowerShell test.

**Connector health.** Turn on [Sentinel health monitoring](https://learn.microsoft.com/en-us/azure/sentinel/enable-monitoring) for the workspace; codeless connectors then report to the `SentinelHealth` table:

```kql
SentinelHealth
| where TimeGenerated > ago(1d)
| where SentinelResourceType == "Data connector"
| where SentinelResourceName has_any ("IntuneCloudPKI", "Cloud PKI")
| where OperationName == "Data fetch status change"
| project TimeGenerated, SentinelResourceName, Status, Reason, Description
| sort by TimeGenerated desc
```

Adjust the name filter if your connector appears under a different name. Create an Azure Monitor alert on `Status == "Failure"` to be notified of failures (for example an expired secret).

---

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| **Connect** fails: *content template IntuneCloudPKIAuditDefinition not found* | The deployed solution has no `DataConnector` content template (versions before 3.0.0 deployed the table, DCE and DCR directly) | Redeploy the current `intunecloudpkiaudit.json` over the existing solution, then click **Connect** again (see [Upgrading](#upgrading-from-an-earlier-version)) |
| **Connect** fails: *The provided deployment name '…concat('DataConnector-', variables(…' has a length of '78' which exceeds the maximum length of '64'* | In the connection content template the nested metadata `name` (and `parentId`) were escaped with `[[`, so the portal read the raw 78-character expression as a deployment name | Redeploy the current template, where those fields are resolved at deployment time, then click **Connect** again. If it still fails, uninstall the solution and deploy again (stale stored template) |
| **Connect** fails: *Data collection rule is invalid … 'Name' must be between 1 and 64 characters* | The first 3.0.0 build named the DCR `dcr-cloudpkiaudit-<workspace>`, which is 65 characters or more when the workspace name has 47 or more characters | Redeploy the current template (the DCR name is now a fixed-length hash), then click **Connect** again. If Connect still reports the old name, uninstall the solution and deploy again (stale stored template) |
| **Connect** fails creating the DCR or table | `workspace-location` ≠ workspace region, or missing permissions (Monitoring Contributor / Log Analytics Contributor) | Redeploy with the correct region; check the roles in [Prerequisites](#prerequisites) |
| **Connect** fails: data collection endpoint `<workspace>` not found | The workspace has no DCE yet (there is one per workspace, named after it) | Create it, then click **Connect** again: `az monitor data-collection endpoint create --name <workspace> --resource-group <rg> --location <region> --public-network-access Enabled` |
| Connector page shows **Not connected** | Connect not clicked / failed | Re-enter credentials and click **Connect**; check the Activity log |
| Connected but table empty | No Cloud PKI activity in the window, or `activityType` values don't match the transform. Note: CCF only collects from the time you connect – it does not backfill history | Run the PowerShell test; check `DCRLogErrors` and the DCR metrics ([Monitoring and health](#monitoring-and-health)); adjust the DCR `where` clause |
| Data in Graph but not in table | Transform filter too strict | Temporarily remove the `where` line in the DCR, confirm data arrives, then refine |
| 403 from Graph | Missing permission / consent | Add Graph application permission and grant admin consent |
| Secret expired | Client secret lifetime ended | Create a new secret, disconnect and reconnect the connector |

---

## Limitations

- **Public cloud only.** The token endpoint (`login.microsoftonline.com`) and Graph host (`graph.microsoft.com`) are hard-coded. US Government and China clouds need their own endpoints ([Graph national cloud deployments](https://learn.microsoft.com/en-us/graph/deployments)).
- **Client secret only.** The codeless connector framework's OAuth2 does not support client certificate credentials, so the secret must be rotated by hand.
- **No history.** Polling starts when you connect; earlier events are not collected.
- **Windowed polling.** Each poll asks for a fixed five-minute `activityDateTime` window, so an event that only becomes visible in Graph after its window was polled would be missed. Compare counts with the Intune admin center audit log from time to time.
- **Network isolation.** The poller runs in Microsoft's cloud and sends data to the DCE. If the workspace restricts ingestion with Private Link, confirm that the DCE is reachable by the connector.
- **Read actions are ingested.** `Search` and `Get` events are kept (see [Cloud PKI activity types](#cloud-pki-activity-types)).
- **Volume.** The poller pulls every Intune audit event and the DCR keeps only Cloud PKI events; only rows that reach the table are ingested.
- **API version.** The connector uses Graph `v1.0`; Microsoft's Cloud PKI article documents `beta` (see the test script).

---

## Uninstalling

1. **Disconnect** the connector on its connector page (removes the poller).
2. **Content hub** → *Intune Cloud PKI Audit* → **Uninstall** (removes the connector definition, content templates and package).
3. Optional – remove what **Connect** created. Deleting the table deletes the collected data:

   ```bash
   az monitor data-collection rule list --resource-group <rg-name> --query "[?starts_with(name,'dcr-cloudpkiaudit-')].name" --output tsv
   az monitor data-collection rule delete --name <name-returned-above> --resource-group <rg-name>
   az monitor log-analytics workspace table delete --workspace-name <workspace> --resource-group <rg-name> --name CloudPKIAudit_CL
   ```

   Keep the DCE named after the workspace: other codeless connectors in the workspace share it.
4. Delete the Entra app registration (or at least its client secret).

---

## Security considerations

- Use a **dedicated app registration** for this connector only.
- Grant only `DeviceManagementApps.Read.All`; do not grant `DeviceManagementApps.ReadWrite.All`.
- The client secret is entered in the connector UI and stored by Sentinel; never put it in the ARM template, parameter files or source control.
- Track the **secret expiry** and rotate before it expires (disconnect → reconnect with the new secret).
- Restrict who can modify the connector and the DCR (Microsoft Sentinel Contributor / Monitoring Contributor).
- Consider an analytics rule on `CloudPKIAudit_CL` for CA creation, deletion, revocation, status change and external CA certificate upload, since these directly affect certificate-based authentication and Wi-Fi/VPN access. A starting point (run every 15 minutes over a one-hour lookback; map `Account` to `InitiatedByUpn` and `IP` to `InitiatedByIp`):

  ```kql
  CloudPKIAudit_CL
  | where TimeGenerated > ago(1h)
  | where ActivityType startswith "Create "
      or ActivityType contains "Delete"
      or ActivityType contains "Revoke"
      or ActivityType contains "ChangeCloudCertificationAuthorityStatus"
      or ActivityType contains "UploadExternallySigned"
  | project TimeGenerated, ActivityType, ActivityResult, Account = InitiatedByUpn, IP = InitiatedByIp, InitiatedByAppId, Resources
  ```

---

## Version history

| Version | Change |
|---|---|
| 3.0.0 | Added the `DataConnector` content template (definition, metadata, DCR, table) – fixes **Connect** failing with *content template … not found*. The table, DCE and DCR are no longer deployed directly. The DCR name is a fixed-length hash (`dcr-cloudpkiaudit-<hash>`), so it stays within the 64-character limit for any workspace name. The connection template now resolves the nested metadata `name`/`parentId` and the poller `location` at deployment (the portal reads them as plain text), and uses the `innerWorkspace` parameter for the poller name, like shipped solutions. Poller bound to the definition ID, package dependency listed like shipped solutions, `supportEmail` parameter, solution version raised to the required 3.0.0. |
| 1.x | Initial version (table, DCE and DCR deployed directly). |
