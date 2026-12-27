---
title: "Responding to AI Data Risks"
description: >-
  DLP, browser and network protection, and AI guardrails: how to stop sensitive data flowing into unmanaged AI apps
  without stopping innovation. Part 5 of the AI-Ready Data Security series.
date: 2027-02-25 09:00:00 +0100
categories: [Data Security, AI-Ready Data Security]
tags: [microsoft purview, dlp, edge for business, sensitivity labels, ai security]
image:
  path: /assets/img/posts/ai-ready-data-security/cover-part-5.webp
  alt: "Responding to AI Data Risks: AI-Ready Data Security, Part 5"
---

{% include series-nav.html series="ai-ready-data-security" part=5 %}

In Part 4, we investigated the AI Sandbox Breach with Security Copilot. The conclusion was clear:
this was not a malicious insider case. It was unmanaged AI experimentation.

But unmanaged does not mean harmless. The AI Playground contained sensitive files, broad permissions, exposed secrets,
and at least one attempt to move confidential content into an external AI app.

Now the question becomes: **"What do we do about it?"** This is where AI guardrails matter.

## Guardrails are not blockers by default

A common misconception is that security guardrails exist to stop innovation. In reality, good guardrails make innovation safer.

Without guardrails, every AI experiment becomes a potential exception. With guardrails, teams can move faster inside defined boundaries.

The goal is not to stop developers, analysts or business users from using AI.
The goal is to stop sensitive data from moving into places where it cannot be governed, audited, protected or recovered.

## The response model

In the AI Sandbox Breach, the response has several layers:

1. Restrict access.
2. Classify and label the data.
3. Remove and rotate exposed secrets.
4. Configure DLP for AI interactions.
5. Add browser and network protection.
6. Coach users.
7. Close the loop.

No single control solves the whole problem:

- DLP alone does not fix oversharing.
- Labels alone do not rotate leaked keys.
- Access reviews alone do not block risky prompts.
- Browser controls alone do not classify data.
- Copilot alone does not enforce policy.

**AI-ready data security needs layered controls.**

## Step 1: restrict access

The first step is to reduce exposure. The AI Playground should not be shared with broad groups such as "Everyone except external users."
Access should be limited to:

- approved AI developers,
- workspace owners,
- data owners,
- security or compliance reviewers,
- approved service principals, managed identities or agent identities if required.

This turns the workspace from an open collaboration site into a controlled experimentation environment.

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-5/p5-02-site-members-after.webp" alt="AI Playground site permissions after remediation, with only the approved group" caption="After remediation: only the approved developer group has access" %}

<details markdown="1">
<summary>PowerShell alternative</summary>

The demo kit's remediation script removes the broad group, adds the approved group and turns off external sharing.
Run it in WhatIf mode first:

```powershell
./scripts/06-Restrict-AIPlayground-Access.ps1 -TenantName "<tenant>" `
  -SiteUrl "https://<tenant>.sharepoint.com/sites/AI-Playground-Demo" `
  -ApprovedPrincipalLoginName "ai-developers@<tenant>.onmicrosoft.com" `
  -RemoveEveryoneExceptExternalUsers -WhatIfMode
```

</details>

## Step 2: classify and label

Next, the organization needs to understand and label the data. Sensitivity labels are not just visual markings.
They are the foundation for downstream controls: DLP rules, access restrictions, encryption, user coaching, audit,
investigation context, and Copilot and agent protections.

For AI scenarios, labels help decide whether content is appropriate for prompts, RAG grounding, fine-tuning, agent retrieval,
or interaction with external AI apps. Encrypted labeled content can also prevent AI apps from processing it at all.

If the data is not classified, policy decisions become guesswork.

## Step 3: remove secrets and rotate keys

The exposed API key in the AI Playground should be treated as compromised. Even without evidence of abuse, the correct response is:

- remove the key from the workspace,
- rotate or revoke the credential,
- find out where it was used,
- review the access logs,
- explain the issue to the developer team,
- move secrets into an approved secret store such as Azure Key Vault.

This is a good example of where AI security and cloud security overlap.
AI prototypes need API access, service identities, storage accounts, vector databases and automation scripts.
**Secret hygiene is part of AI governance.**

## Step 4: DLP for AI interactions

DLP policies can detect, warn, audit or block sensitive information when users try to share it through risky channels.
For AI workflows, DLP should cover:

- pasting sensitive content into AI apps,
- uploading sensitive files to unmanaged AI apps,
- using sensitive documents in Copilot and agent interactions where policy requires a restriction.

The action does not always need to be "block."
Sometimes "warn" with a business justification is better. For highly confidential or regulated data, blocking is the right control.
Start in simulation mode, check the results in activity explorer, and then tighten.

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-5/p5-04-dlp-policy-edge-ai.webp" alt="DLP policy for unmanaged AI apps in Edge for Business, in simulation mode" caption="A DLP policy for all unmanaged AI apps in Edge for Business, running in simulation mode first" %}

<details markdown="1">
<summary>PowerShell alternative: credentials in AI workspaces</summary>

The Edge for Business and browser settings are configured in the portal. The SharePoint part of the guardrail, files with
credentials in the AI workspace, can be created with Security & Compliance PowerShell:

```powershell
Connect-IPPSSession -UserPrincipalName "admin@<tenant>.onmicrosoft.com"

New-DlpCompliancePolicy -Name "DEMO - Credentials in AI workspaces" `
  -SharePointLocation "https://<tenant>.sharepoint.com/sites/AI-Playground-Demo" -Mode TestWithoutNotifications

New-DlpComplianceRule -Name "DEMO - Block access to files with credentials" -Policy "DEMO - Credentials in AI workspaces" `
  -ContentContainsSensitiveInformation @{ Name = "SQL Server Connection String"; minCount = "1" } -BlockAccess $true
```

</details>

Know the limits, too. For Microsoft 365 Copilot and Copilot Chat, DLP checks the text typed into the prompt,
but it can't scan the content of files that users upload directly into a prompt.
Julian Kusenberg explains why this matters in [The Copilot DLP Blind Spot: Prompt Uploads](https://kusenberg.net/the-copilot-dlp-blind-spot-prompt-uploads).

**Policy design should reflect business risk, not only technical capability.**

## Step 5: browser and network protection

Many AI interactions happen in the browser, which makes browser-level protection important. Purview now offers three layers:

- **Endpoint DLP** on devices onboarded to Purview: block pasting and uploading sensitive information to AI websites in Edge, Chrome and Firefox.
- **Browser Data Security** in Microsoft Edge for Business: inspects text that users type or paste into prompts of consumer AI apps
  such as ChatGPT, Gemini, DeepSeek and the consumer version of Microsoft Copilot, and blocks it before it leaves the browser.
- **Network Data Security**: extends detection to non-Microsoft browsers, apps and APIs through SASE or SSE integrations.

Test each AI app you care about. In my demo tenant, the Edge policy blocked ChatGPT prompts only from a signed-in session,
and Gemini prompts weren't blocked at all, because Gemini sent them to an address the policy didn't inspect.

Endpoint DLP closed both gaps. In a second test tenant with full Microsoft 365 E5 licenses, it blocked the same paste in Gemini
and in signed-out ChatGPT, because it checks the text at the moment of the paste, before the app sends anything.

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-5/p5-09-endpoint-dlp-block-gemini.webp" alt="Microsoft Purview message in Edge: pasting protected content into Gemini is blocked, and the prompt stays empty" caption="Endpoint DLP blocks the paste into Gemini before anything is sent" %}

With **Adaptive Protection**, these controls can also react to user risk: for example, block-with-override for users with an elevated insider risk level.

This addresses one of the most common Shadow AI patterns:
*a user opens an external AI chatbot in the browser and pastes internal content into it.*

One detail matters for the policy design: when text is pasted into a browser, DLP evaluates the **text** against sensitive information types,
not the sensitivity label of the file it was copied from. In the demo, the built-in Credit Card Number and IBAN types do that job,
and labels protect the file uploads.

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-5/p5-05-edge-paste-blocked.webp" alt="Microsoft Edge for Business blocks a prompt with sensitive text to ChatGPT" caption="Edge for Business blocks the prompt before it leaves the browser" %}

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-5/p5-07-activity-explorer-event.webp" alt="Activity explorer event for the blocked prompt" caption="The blocked event in activity explorer, with the user, the app and the matched sensitive information type" %}

## Step 6: user coaching

Not every AI data risk should be handled like an attack. In the AI Sandbox Breach, Peter did not try to steal data. He tried to build a better prototype.

A good response includes coaching:

- explain why the action was blocked,
- point to approved AI alternatives,
- clarify what data can and cannot be used,
- document safe prompt patterns,
- define approved RAG and fine-tuning data sources.

Security teams should not only say "no." **They should provide a safe "yes."**

## Step 7: close the loop

After remediation, the organization should not simply move on. It should:

- review the incident pattern,
- update DLP policies,
- refine sensitivity labels,
- create an approved AI sandbox pattern,
- define onboarding rules for RAG datasets,
- add secret scanning to developer workflows,
- monitor recurring risky behavior,
- use Security Copilot and its triage agents for future investigations.

This turns a near-miss into a maturity improvement.

## What I would show in a demo

1. The original AI Playground permissions, and the restricted model after remediation.
2. A sensitivity label applied to a test document.
3. A DLP policy targeting AI-related sharing, in simulation mode first.
4. A browser block or warning when sensitive content is pasted into an unmanaged AI app in Edge for Business.
5. The event in activity explorer.
6. A Security Copilot remediation summary.

The message is simple: **detection is useful, investigation is better, enforcement closes the loop.**

> **Step by step:** the full click-by-click walkthrough for this part, with screenshots and PowerShell alternatives, is in the demo kit:
> [Part 5 walkthrough](https://github.com/balagev/purview-ai-sandbox-demo/blob/main/docs/walkthrough/part-5-respond.md). The demo kit also contains a [DLP policy design for AI apps](https://github.com/balagev/purview-ai-sandbox-demo/tree/main/policies) and a demo label taxonomy.
{: .prompt-info }

## Why this matters

AI adoption will not slow down. The organizations that succeed will not be the ones that ban experimentation.
They will be the ones that provide safe patterns for it: approved workspaces, classified data, least-privilege access,
DLP, browser and network controls, secret hygiene, monitoring, and clear user guidance.

In Part 6, I bring the series together into an AI-ready data security architecture:
a repeatable blueprint for moving from ad-hoc AI usage to governed, monitored and scalable AI adoption.

## Further reading

- [Learn about Browser Data Security](https://learn.microsoft.com/purview/dlp-browser-dlp-learn)
- [Learn about Network Data Security](https://learn.microsoft.com/purview/dlp-network-data-security-learn)
- [Block sensitive data going to AI apps (deployment model)](https://learn.microsoft.com/purview/deploymentmodels/depmod-data-leak-shadow-ai-step3)
- [Use Purview to manage data security and compliance for other AI apps](https://learn.microsoft.com/purview/ai-other-apps)
- From the community: [The Copilot DLP Blind Spot: Prompt Uploads](https://kusenberg.net/the-copilot-dlp-blind-spot-prompt-uploads) by Julian Kusenberg (Microsoft MVP)

> The scenario in this series is fictionalized and uses only synthetic demo data. Product capabilities, names and
> availability vary by tenant, license, preview status and configuration. Checked against Microsoft documentation in December 2026.
{: .prompt-warning }
