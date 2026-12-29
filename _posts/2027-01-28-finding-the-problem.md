---
title: "Finding the Problem"
description: >-
  How Microsoft Purview Data Security Posture Management discovers AI-era data risks: sensitive data hotspots,
  oversharing, exposed credentials and AI-related exposure. Part 3 of the AI-Ready Data Security series.
date: 2027-01-28 09:00:00 +0100
categories: [Data Security, AI-Ready Data Security]
tags: [microsoft purview, dspm, data security, ai security, oversharing]
image:
  path: /assets/img/posts/ai-ready-data-security/cover-part-3.webp
  alt: "Finding the Problem: AI-Ready Data Security, Part 3"
---

{% include series-nav.html series="ai-ready-data-security" part=3 %}

In the previous article, I introduced the AI Sandbox Breach: a realistic scenario where a developer AI Playground
slowly becomes a high-risk data location.

The important point was this: **the risk did not appear suddenly. It accumulated.**

A few files became many files. Sample data became real business data. A harmless workspace became an overshared repository.
A small prototype introduced API keys. A single paste event revealed a much larger governance problem.

This is where Data Security Posture Management becomes critical.
In the AI era, security teams cannot simply wait for the final DLP alert. They need to see exposure patterns earlier.

## AI data risk starts before the model

When organizations discuss AI security, the conversation often starts with models:

- Which LLM are we using?
- Is the model approved?
- Where is it hosted?
- Is the prompt logged?
- Is the response safe?

Those questions matter. But many AI risks start before the model is ever called. They start in the data layer.

- A RAG solution is only as safe as the documents it can retrieve.
- A fine-tuning workflow is only as safe as the training data it uses.
- An agent is only as safe as the content and actions available to it.
- A Copilot experience is only as safe as the permissions and labels behind the data.

AI readiness begins with data visibility.

## What should we look for?

In the AI Sandbox Breach, the security team needs to answer several questions:

- Where is sensitive data stored?
- Which files are labeled, and which are not?
- Are highly confidential documents sitting in experimental workspaces?
- Are SharePoint locations overshared?
- Are there secrets, API keys or tokens in files?
- Are users collecting sensitive data into AI-related folders?
- Are RAG or fine-tuning datasets built from approved sources?
- Can AI agents or apps reach sensitive content?

These questions cannot be answered reliably through manual review. They require posture visibility.

## Where DSPM fits today

Microsoft Purview Data Security Posture Management (DSPM) now brings the earlier *DSPM* and *DSPM for AI* experiences together.
Instead of starting from a list of features, it starts from **data security objectives**, such as preventing oversharing of sensitive data,
preventing exfiltration to risky destinations, discovering sensitive data, and preventing data exposure in Copilot interactions.
Each objective groups the relevant Purview solutions and suggests prioritized actions.

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-3/p3-01-dspm-posture-objectives.webp" alt="Data Security Posture Management objectives in the Microsoft Purview portal" caption="DSPM starts from data security objectives, such as preventing oversharing of sensitive data" %}

For the AI Playground, four signals matter most.

## Signal 1: sensitive data hotspots

The AI Playground contains a growing mix of documents: HR templates, customer reports, financial spreadsheets,
internal architecture documents, backlog exports, support tickets and meeting notes.

Most of these files have no sensitivity label: the data risk assessment of my demo site counted 18 items, none of them as labeled.
Purview can still detect the sensitive ones through sensitive information types or trainable classifiers.

The value of posture management is that the team can see not only individual sensitive files, but **risky concentrations** of sensitive data.

That distinction matters. One confidential document in the right location may be fine.
Many confidential documents in an unmanaged AI workspace are a pattern.

## Signal 2: oversharing

A file is not risky only because it contains sensitive data.
It becomes risky when sensitive data is accessible to too many people, the wrong people, or systems that do not need it.

In the AI Playground, the inherited permission model is too broad.
"Everyone except external users" may look convenient during experimentation, but it is a poor default for AI datasets,
internal prototypes or documents used for grounding.

DSPM **data risk assessments** are built for exactly this: they identify overshared SharePoint sites and the sensitive items in them,
and help you fix the sharing before Copilot or an agent can retrieve that content.

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-3/p3-03-dra-results-site.webp" alt="Data risk assessment results for the AI Playground site" caption="A custom data risk assessment for the AI Playground: sensitive items and how the site is shared" %}

<details markdown="1">
<summary>PowerShell alternative: who can access the site, and who accessed it</summary>

```powershell
# Members of the site's Members group (PnP PowerShell)
Connect-PnPOnline -Url "https://<tenant>.sharepoint.com/sites/AI-Playground-Demo" -Interactive -ClientId $env:ENTRAID_APP_ID
$members = (Get-PnPWeb -Includes AssociatedMemberGroup).AssociatedMemberGroup
Get-PnPGroupMember -Group $members.Title | Select-Object Title, LoginName

# File activity in the site in the last 14 days (Exchange Online PowerShell, audit log)
Connect-ExchangeOnline
Search-UnifiedAuditLog -StartDate (Get-Date).AddDays(-14) -EndDate (Get-Date) -RecordType SharePointFileOperation -ResultSize 5000 |
  Where-Object { $_.AuditData -like "*AI-Playground-Demo*" } | Select-Object CreationDate, UserIds, Operations
```

</details>

Oversharing is especially dangerous with AI, because AI amplifies access mistakes.
If a user or agent can reach overshared content, that content becomes available for summarization, retrieval, grounding and automation.

**Bad permissions become bad AI answers.**

## Signal 3: exposed credentials

AI experimentation brings scripts, notebooks, APIs, test apps, connectors and configuration files. That creates a familiar, dangerous pattern:

- API keys in config files,
- tokens in notebooks,
- connection strings in documentation,
- test credentials in scripts,
- cloud service keys in shared folders.

Purview finds these with **credential sensitive information types**, for example the *All credentials* bundle,
which covers API keys, connection strings, access tokens and private keys for many services. Credential scanning requires an E5-level license,
and for endpoint DLP you also need to enable advanced classification.

In the AI Sandbox Breach, a configuration file with an API key is saved into the AI Playground.
The developer sees a reusable sample. The security team sees a credential exposure risk.

There is a catch I only found while building the demo: SharePoint doesn't parse `.json` files, so Purview never classifies their content.
A secret in a JSON, `.env` or similar config file stays invisible to data explorer (the new name of content explorer; the portal still shows both) and data risk assessments. The same connection string
in an exported `.txt` file was found at once. Don't treat a clean result as proof that no secrets are stored, and keep secret scanning in
your code repositories and pipelines too.

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-3/p3-04-credential-match.webp" alt="Data explorer (content explorer) showing the exported connection strings file matched by a credential sensitive information type" caption="The exported connection strings match the SQL Server Connection String credential type" %}

This is not only an AI problem, but AI accelerates it: more experiments, more integrations, more quick prototypes.

## Signal 4: AI-related data exposure

A folder named `RAG-Datasets` or `FineTune` changes how the same data should be read.

- Sensitive files in a regular team site may be a classification issue.
- Sensitive files in a RAG dataset may become an AI grounding risk.
- Sensitive files in a fine-tuning folder may become a model ingestion risk.
- Sensitive files accessible to an agent may become an action and retrieval risk.

DSPM adds the AI context: the **AI activities** view in activity explorer shows when users visit generative AI sites,
whether prompts contained sensitive information, and when a DLP rule matched. **AI observability** lists the AI agents in use,
how many have sensitive interactions, and which policies govern them.

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-3/p3-05-activity-explorer-ai.webp" alt="AI activities tab in activity explorer showing a paste attempt to an AI site" caption="Activity explorer, AI activities: the paste attempt and the DLP rule match" %}

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-3/p3-06-ai-observability.webp" alt="AI observability page in DSPM" caption="AI observability lists the agents from the Agent 365 registry: in my demo tenant, 670 catalog agents that users can turn on" %}

## From discovery to prioritization

A common mistake is to treat discovery as a reporting exercise. Discovery is not the end state. It is the beginning of prioritization.

In the AI Sandbox Breach, the team does not need to fix every document in the tenant. They need to find the riskiest intersection:

- sensitive data,
- broad access,
- AI experimentation,
- exposed secrets,
- suspicious or policy-violating activity.

That intersection is where the real risk lives, and where the investigation should start.

## What I would show in a demo

1. The DSPM **objectives** page, with the oversharing objective opened.
2. A **data risk assessment** for the AI Playground site.
3. The sensitive files found in the site, including the exported settings file that matches a credential type.
4. The **AI activities** view in activity explorer, with the blocked paste event.
5. **AI observability**, to show which agents could reach the content.

The goal is to help the audience see the shift: *"This is not just a SharePoint site. This is an AI data risk hotspot."*

> **Step by step:** the full click-by-click walkthrough for this part, with screenshots and PowerShell alternatives, is in the demo kit:
> [Part 3 walkthrough](https://github.com/balagev/purview-ai-sandbox-demo/blob/main/docs/walkthrough/part-3-find-the-problem.md). The synthetic files, including the fake API key, are in the [demo kit](https://github.com/balagev/purview-ai-sandbox-demo/tree/main/sample-data/generated).
{: .prompt-info }

## Why this matters

AI security discussions often jump straight to prompt controls, model safety or red teaming. Those are important.
But if the underlying data is overshared, unlabeled, unmanaged or full of secrets, the AI layer inherits that risk.

**Data posture is the foundation of AI security.**

In Part 4, we move from discovery to investigation: how Security Copilot helps turn scattered signals, such as DLP events,
sensitive data findings, user activity and oversharing, into a coherent incident storyline.

## Further reading

- [Learn about Data Security Posture Management](https://learn.microsoft.com/purview/data-security-posture-management-learn-about)
- [Prevent oversharing with data risk assessments](https://learn.microsoft.com/purview/data-security-posture-management-oversharing)
- [All credentials sensitive information type](https://learn.microsoft.com/purview/sit-defn-all-creds)
- From the community: [Restricted Content Discovery Hid the File. The Agent Took Another Route.](https://kusenberg.net/restricted-content-discovery-hid-the-file-the-agent-took-another-route) by Julian Kusenberg (Microsoft MVP)
- From the community: [Data Breaches Rarely Start With AI. But AI Can Make Them Faster](https://kusenberg.net/data-breaches-rarely-start-with-ai-but-ai-can-make-them-faster) by Julian Kusenberg (Microsoft MVP)

> The scenario in this series is fictionalized and uses only synthetic demo data. Product capabilities, names and
> availability vary by tenant, license, preview status and configuration. Checked against Microsoft documentation in December 2026.
{: .prompt-warning }
