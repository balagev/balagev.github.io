---
title: "6 things that broke my Purview auto-labeling script (and how I fixed them)"
description: >-
  SIT names that don't match the docs, a missing switch for simulations, a simulation that needs a restart, parent
  labels, WAM sign-in errors and slow adaptive scopes: six small gotchas when you script Microsoft Purview
  auto-labeling in PowerShell.
date: 2027-01-21 09:00:00 +0100
categories: [Data Security, Microsoft Purview]
tags: [microsoft purview, sensitivity labels, auto-labeling, powershell, information protection]
image:
  path: /assets/img/posts/purview-auto-labeling/cover-auto-labeling-gotchas.webp
  alt: "6 things that broke my Purview auto-labeling script"
---
I was building a Purview demo. The plan was simple: two SharePoint sites with HR and finance documents, fake Hungarian tax IDs in them, and an auto-labeling policy in simulation mode that finds them. One PowerShell script, created from the docs, should do it all.

It didn't work on the first run. Or the second. None of the problems were big, but each one cost me time. Here they are, so they don't cost you the same.

## 1. The SIT name in your tenant may not match the docs

The rule needs a sensitive information type (SIT). Microsoft Learn calls the built-in one **"Hungary tax identification number"**. So I wrote this:

```powershell
Get-DlpSensitiveInformationType -Identity "Hungary tax identification number"
```

Nothing found. So I listed what my tenant actually has:

```powershell
Get-DlpSensitiveInformationType | Where-Object Name -like "*Hungar*" |
    Format-Table Name, Id
```

There it was: **"Hungary Tax identification Number"**. Same SIT, different capital letters. The docs page title and the name in the tenant don't match, and my lookup was an exact match.

**The fix:** don't trust the display name. Look up the SIT once, case-insensitively, and use its ID from then on:

```powershell
$allSits = Get-DlpSensitiveInformationType
$sit = $allSits | Where-Object { $_.Name -ieq "Hungary tax identification number" }

New-AutoSensitivityLabelRule -Name "HU-TaxId-Rule" -Policy "HU-TaxId-Confidential" `
    -Workload SharePoint `
    -ContentContainsSensitiveInformation @{ name = $sit.Name; id = $sit.Id; mincount = "1" }
```

The ID is a GUID, and it's the same in every tenant for built-in SITs. Your script doesn't break when someone changes a display name.

## 2. Simulation from PowerShell needs `-EnableSearchOnlySession`

A normal `Connect-IPPSSession` lets you create the policy. But the simulation that starts afterwards may never finish. The docs say it clearly, it's just easy to miss:

> The *EnableSearchOnlySession* switch is required so that the simulation job can be submitted correctly.
{: .prompt-info }

```powershell
Connect-IPPSSession -UserPrincipalName admin@contoso.onmicrosoft.com -EnableSearchOnlySession
```

The switch needs version 3.9.0 or later of the ExchangeOnlineManagement module, so update the module first if PowerShell doesn't know it.

If a simulation is already stuck "in progress", open a new PowerShell session with this switch and rerun it, or restart it from the Purview portal.

## 3. Adding the rule is a change: restart the simulation

The policy and the rule are two separate cmdlets. First `New-AutoSensitivityLabelPolicy` in simulation mode, then `New-AutoSensitivityLabelRule`. That's what the docs show, and that's what my script did. But when the rule was created, PowerShell printed this:

```
WARNING: Any updates to auto labeling policy requires simulation to be restarted.
Please use Set-AutoSensitivityLabelPolicy to set StartSimulation to $true for changes to be reflected.
```

So adding the rule counts as an update to the policy. I didn't test what happens if you stop here. But the way I read the warning, the simulation may not see your rule, and you could be waiting for results that never come.

**The fix:** restart the simulation right after the rule is created:

```powershell
Set-AutoSensitivityLabelPolicy -Identity "HU-TaxId-Confidential" -StartSimulation $true
```

Do the same after any later change to the policy or the rule. And run it in a session connected with `-EnableSearchOnlySession` (see gotcha 2).

With the restart in place, my simulation ran for less than two minutes: "Simulation complete", 25 matches on two small SharePoint sites. My real rule also had a second SIT, the Hungarian social security number (TAJ), and both showed up in the results.

## 4. Use the label GUID, not the display name

My first attempt was `-ApplySensitivityLabel "Confidential"`. Two problems:

- In many tenants, **Confidential** is a *parent* label. You can't apply a parent label, only its sublabels (for example *Confidential \ Anyone (unrestricted)*).
- Display names aren't unique. My demo tenant had more than one label with the same display name.

**The fix:** look up the label and use its `Guid`. The `Name` property is unique too, and in my demo tenant it was also a GUID, but it can be plain text, so don't count on it:

```powershell
Get-Label | Format-Table DisplayName, Name, Guid, ParentId, ContentType
```

Then pass the GUID:

```powershell
New-AutoSensitivityLabelPolicy -Name "HU-TaxId-Confidential" `
    -SharePointAdaptiveScopes "Demo-HR-Finance" `
    -ApplySensitivityLabel "<label GUID>" `
    -Mode TestWithoutNotifications
```

My script now also checks two things before it creates anything: the label is not a parent (no other label has it as `ParentId`), and its `ContentType` includes `File`. A label scoped only to email won't work for SharePoint.

## 5. No window, no login: `-DisableWAM`

I ran part of the work from a background shell. `Connect-IPPSSession` failed with:

```
A window handle must be configured.
```

Newer versions of the ExchangeOnlineManagement module sign in through WAM (Web Account Manager), the Windows sign-in broker. WAM wants a window to attach to. In a shell without one (a background job, some terminals, automation) it fails.

**The fix:** turn it off for that session:

```powershell
Connect-IPPSSession -UserPrincipalName admin@contoso.onmicrosoft.com `
    -EnableSearchOnlySession -DisableWAM
```

The switch is there from module version 3.7.2. In my script it's optional, so I only use it when I need it. Microsoft also calls it a temporary workaround. For scripts that run unattended, use certificate-based authentication instead.

## 6. Adaptive scopes take days, not minutes

For more than a handful of sites, an adaptive scope is the nice way to go. Mine says "every site whose URL starts with `/sites/Demo-`", and `-SharePointAdaptiveScopes` connects it to the policy.

But the scope is a query that runs in the background, and it can take **up to five days** to fill. If you create the scope and the policy on the same evening, the simulation finds nothing. Nothing is wrong with your SIT or your files, the scope is just empty.

**The fix:** create the scope first and check its members before you connect it to a policy. My script warns me if the scope is younger than three days. For a quick test, use `-SharePointLocation` with explicit site URLs, so you don't have to wait for a scope. One catch: a brand-new site has to be indexed before you can add it to a policy.

## The pattern behind all six

Every problem came down to the same thing: **the script assumed, the tenant decided.** Names, label hierarchy, simulation state, sign-in method, timing. So my script now has a `-CheckOnly` switch. It connects, checks the label, the scope and the SITs, tells me what it found, and changes nothing. I run that first, every time.

## Sources

- [Automatically apply a sensitivity label to Microsoft 365 data](https://learn.microsoft.com/purview/apply-sensitivity-label-automatically)
- [Hungary tax identification number (SIT definition)](https://learn.microsoft.com/purview/sit-defn-hungary-tax-identification-number)
- [Connect-IPPSSession](https://learn.microsoft.com/powershell/module/exchangepowershell/connect-ippssession)
- [Resolve issues in Exchange Online PowerShell module after WAM integration](https://learn.microsoft.com/troubleshoot/exchange/administration/wam-integration-issues)
- [PowerShell tips for sensitivity labels (name, display name, GUID)](https://learn.microsoft.com/purview/create-sensitivity-labels#powershell-tips-for-specifying-the-advanced-settings)
- [New-AutoSensitivityLabelRule](https://learn.microsoft.com/powershell/module/exchangepowershell/new-autosensitivitylabelrule)
- [Set-AutoSensitivityLabelPolicy](https://learn.microsoft.com/powershell/module/exchangepowershell/set-autosensitivitylabelpolicy)
- [Adaptive scopes](https://learn.microsoft.com/purview/purview-adaptive-scopes)

> The tax IDs in my demo are made up. They only have a valid check digit, so the SIT recognizes them.
{: .prompt-tip }
