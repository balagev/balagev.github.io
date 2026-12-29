---
title: "Keeping confidential data out of my AI app with Purview DLP"
description: >-
  How to make a custom AI app refuse prompts that contain high-confidence sensitive data, using an app-scoped
  Microsoft Purview DLP policy built in PowerShell and the Purview APIs.
date: 2026-12-21 16:00:00 +0100
categories: [Data Security, Microsoft Purview]
tags: [microsoft purview, dlp, entra id, powershell, generative ai, ai security]
image:
  path: /assets/img/posts/purview-app-dlp/cover-app-dlp.webp
  alt: "A prompt with an IBAN is stopped by Purview DLP before it reaches the model"
---

I recently vibe-coded a small AI app. It now refuses any prompt in which Microsoft Purview detects sensitive information
with high confidence, meaning a confidence level of 85 or above. The prompt never reaches the model.

The Purview portal can't build this kind of policy yet. You create it in Security & Compliance PowerShell, scope it to
the app's Entra application ID, and then make the app ask Purview before it forwards anything. This post shows both
halves. The PowerShell part builds on
[Santosh Pargi's walkthrough on Tech Community](https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/creating-an-app-id-scoped-purview-dlp-policy-and-rule-with-powershell/4584058).

## How the pieces fit

![No prompt reaches the model without a Purview verdict](/assets/img/posts/purview-app-dlp/prompt-check-flow.webp){: width="1344" height="480" }
_The prompt check: one decision before the model_

The app asks Purview about every prompt. A high-confidence match comes back as a `restrictAccess` action, and the app
stops the prompt there.

## What counts as confidential here

A prompt is blocked when it contains at least one match of a listed sensitive information type (SIT) at a confidence
level of 85 to 100. One match is enough: in a chat prompt, a single IBAN or card number is already one too many.

My tests covered two types, and they are the ones in the script below: **Credit Card Number** and
**International Banking Account Number (IBAN)**. Country-specific identifiers, such as German identity card numbers or
Hungarian personal identification numbers, can go in the same list. Get their exact names with
`Get-DlpSensitiveInformationType` first, because the rule only accepts the names as Purview spells them.

Check each SIT's definition before you add it. Not every type can reach high confidence: the Austria identity card, for
example, is only ever detected at medium confidence, so a rule that demands 85 or above would never fire on it.

## Prerequisites

- Purview licensing, plus pay-as-you-go billing where the Entra app scenario requires it
- A role that can manage Purview DLP policies and rules
- The ExchangeOnlineManagement PowerShell module
- An Entra ID app registration for the app, with the `ProtectionScopes.Compute.User` and `Content.Process.User`
  Microsoft Graph permissions (both need admin consent)
- Users who sign in with a work or school account from the same tenant (more on this below)

## Building the policy in PowerShell

**1. Connect**

```powershell
Install-Module -Name ExchangeOnlineManagement -Scope CurrentUser
Connect-IPPSSession
```

**2. Define the condition.** Each type needs confidence 85 to 100 and a single match.

```powershell
$SitCondition = @{
    operator = "Or"
    groups = @(
        @{
            operator = "Or"
            name = "High-confidence sensitive data"
            sensitivetypes = @(
                @{ name = "Credit Card Number"; minconfidence = 85; maxconfidence = 100; mincount = 1; maxcount = -1 }
                @{ name = "International Banking Account Number (IBAN)"; minconfidence = 85; maxconfidence = 100; mincount = 1; maxcount = -1 }
            )
        }
    )
}
```

**3. Scope the policy to the app.** The location is the app's client ID, with the whole tenant included.

```powershell
$AppId   = "<your app's client ID>"
$AppName = "My AI app"
$Locations = "[{`"Workload`":`"Applications`",`"Location`":`"$AppId`",`"LocationDisplayName`":`"$AppName`",`"LocationSource`":`"Entra`",`"LocationType`":`"Individual`",`"Inclusions`":[{`"Type`":`"Tenant`",`"Identity`":`"All`"}]}]"
```

**4. Create the policy and the rule.** `-EnforcementPlanes Application` ties the policy to Entra apps instead of
Microsoft 365 workloads, and the rule blocks the `UploadText` activity, which is the prompt.

```powershell
New-DlpCompliancePolicy -Name "AI app - block confidential prompts" -Mode Enable `
    -Locations $Locations -EnforcementPlanes @("Application")

New-DlpComplianceRule -Name "Block high-confidence sensitive data" `
    -Policy "AI app - block confidential prompts" `
    -ContentContainsSensitiveInformation $SitCondition `
    -RestrictAccess @(@{ setting = "UploadText"; value = "Block" }) `
    -GenerateIncidentReport "SiteAdmin" `
    -ReportSeverityLevel High
```

**5. Verify** with `Get-DlpCompliancePolicy` and `Get-DlpComplianceRule`: the mode, the location, the enforcement plane
and the condition should all be as you set them.

## Wiring the check into the app

The policy only decides. Enforcement happens in the app's own code, on every prompt, before the model sees it.

1. **Ask what applies.** Call `protectionScopes/compute` for the signed-in user. It tells the app whether `uploadText`
   is in scope and whether evaluation has to be inline, in which case the app waits for the verdict before doing
   anything else. Cache the result and refresh it when Purview reports that the scopes have changed.
2. **Submit the prompt.** Send the text to `POST /me/dataSecurityAndGovernance/processContent` as an `uploadText`
   activity, using the user's delegated token.
3. **Act on the verdict.** If the response contains a `restrictAccess` action, drop the prompt and tell the user why.
   If it doesn't, forward the prompt to the model as usual.

The last step is the one that matters most. Purview has no way into your request pipeline: if the app ignores the
verdict, nothing is blocked.

The same calls also leave a trail you can check. With the DSPM for AI policy *Capture interactions for enterprise AI apps*
turned on, the prompts the app submits appear in **DSPM** → **Activity explorer** under the *Enterprise AI apps* category,
together with the sensitive information types Purview found in them. It's the quickest way to confirm that the app
really sends every prompt, not only the ones you tested.

## If it doesn't work the first time

It didn't work for me on the first attempt. These are the points worth checking before you start debugging the code:

- **Portal policies don't reach the app.** If `compute` keeps returning `evaluateOffline` and `policyActions` stays
  empty, the policy was most likely built in the portal for Microsoft 365 locations. Only a PowerShell policy on the
  Application enforcement plane applies to an Entra app.
- **Only work or school accounts are covered.** `processContent` runs in the context of a user in your tenant, and
  personal Microsoft accounts aren't supported. If your app also lets people sign in with Google or another provider,
  their prompts can't be checked this way, so the app needs its own rule for them.
- **`-Mode Enable` enforces straight away.** Test with a pilot group or a copy of the app first.
- **Names and activities must match exactly.** A misspelt SIT name or an activity the app doesn't send (`UploadText`)
  means the rule never fires.
- **Valid JSON isn't proof of a valid policy.** `ConvertFrom-Json` only checks the syntax of the locations string.
  Confirm with the `Get-` cmdlets, real prompts and the DLP alerts in Purview.

## Sources

- [Creating an App ID-scoped Purview DLP policy and rule with PowerShell](https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/creating-an-app-id-scoped-purview-dlp-policy-and-rule-with-powershell/4584058) (Microsoft Tech Community)
- [New-DlpComplianceRule, Example 4](https://learn.microsoft.com/powershell/module/exchangepowershell/new-dlpcompliancerule) (Microsoft Learn)
- [Use Microsoft Purview APIs to leverage your policies in your apps](https://learn.microsoft.com/purview/developer/use-the-api) (Microsoft Learn)
- [Compute protection scopes API reference](https://learn.microsoft.com/graph/api/userprotectionscopecontainer-compute) (Microsoft Learn)
- [Test your Purview API integration in DSPM for AI](https://learn.microsoft.com/purview/developer/testconfiguration) (Microsoft Learn)
- [processContent API reference](https://learn.microsoft.com/graph/api/userdatasecurityandgovernance-processcontent) (Microsoft Learn)
- [Austria identity card SIT definition](https://learn.microsoft.com/purview/sit-defn-austria-identity-card) (Microsoft Learn)

> The scripts are samples: review and test them in your own tenant before you use them. Product capabilities, names
> and availability vary by tenant, license, preview status and configuration. Checked against Microsoft documentation
> in December 2026.
{: .prompt-warning }
