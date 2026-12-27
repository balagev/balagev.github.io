---
title: "The AI Sandbox Breach"
description: >-
  How a developer AI playground slowly became an AI-era data risk. Part 2 of the AI-Ready Data Security series
  walks through a realistic scenario: no hackers, no malicious insiders, just unmanaged innovation.
date: 2027-01-14 09:00:00 +0100
categories: [Data Security, AI-Ready Data Security]
tags: [microsoft purview, security copilot, dlp, shadow ai, ai security]
image:
  path: /assets/img/posts/ai-ready-data-security/cover-part-2.webp
  alt: "The AI Sandbox Breach: AI-Ready Data Security, Part 2"
---

{% include series-nav.html series="ai-ready-data-security" part=2 %}

In Part 1, I described why generative AI changes the enterprise data security model.
In this part, I want to make it concrete.

This is the story of the **AI Sandbox Breach**: a fictionalized but realistic scenario that reflects a pattern
many organizations are already facing.

It is not a story about hackers.
It is not a story about malicious insiders.
It is not a story about people intentionally bypassing security.

It is a story about good people trying to innovate quickly, and unintentionally creating a serious AI-era data risk.

## Week 1: the AI Playground is created

A developer team wants to experiment with AI. They are testing:

- prompt engineering,
- embeddings,
- RAG patterns,
- Copilot Studio agents,
- document summarization,
- internal chatbot prototypes.

To move faster, they create a shared SharePoint site called **AI Playground**.

The purpose is simple: *"A sandbox where engineers can test ideas with LLMs and build quick prototypes."*

At the beginning, the site contains only harmless content:

- sample PDFs,
- open-source datasets,
- prompt templates,
- test scripts,
- architecture notes.

No one sees this as a production system. No one opens a formal security review.
No one defines a data classification policy for the workspace.

It is just a sandbox. That is how the risk begins.

## Weeks 2–3: useful becomes risky

The AI Playground becomes useful very quickly. Engineers begin uploading more realistic material:

- meeting notes,
- internal documentation,
- backlog exports,
- log files,
- support tickets,
- test data,
- customer-facing reports,
- financial spreadsheets.

The typical justification is familiar: *"We need realistic content to test the AI properly."*

That statement is technically understandable, and security-relevant.

Because the site permissions are still broad, the AI Playground slowly becomes an unmanaged data lake of business-sensitive content.
Some files are labeled. Some are not. Some contain personal data, some financial context, some internal operational details.

Nobody notices at first. There is no dramatic breach moment. There is only accumulation.

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-2/p2-03-sharepoint-site-library.webp" alt="The AI Playground document library with HR, Finance, Strategy, RAG-Datasets, FineTune and Config folders" caption="The AI Playground in the demo tenant: synthetic HR, finance and strategy files next to RAG and fine-tuning datasets" %}

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-2/p2-05-site-members-broad-group.webp" alt="Site permissions of the AI Playground with Everyone except external users in the Members group" caption="Site permissions: Everyone except external users in the Members group gives the whole company access" %}

## Week 4: Shadow AI enters the picture

A junior developer, Peter, starts building a quick RAG prototype.
He uploads a set of documents into a folder called `RAG-Datasets`. Some of the content is harmless. Some of it is not.

The prototype also needs an API key, so Peter creates a simple configuration file:

```json
{
  "openai_key": "sk-demo-not-a-real-key",
  "model": "<model-deployment-name>",
  "temperature": 0.1
}
```

He saves the file into the AI Playground so that other developers can reuse the prototype.

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-2/p2-04-config-file-fake-key.webp" alt="The fake API key configuration file opened in SharePoint" caption="The (fake) API key, shared with everyone who can open the site" %}

From his perspective, this is collaboration.
From a security perspective, it is a leaked secret in an overshared AI workspace.

Again, no one is malicious. But the risk is real.

## The paste event

One evening, Peter copies the supplier payment details from a finance document in the AI Playground and tries to paste them
into an external generative AI chatbot, to turn them into a clean table for his prototype.

This is the first visible event.

Because the copied text contains payment card and bank account numbers, a Purview DLP policy enforced in the browser blocks or warns on the action.
The user sees a message similar to: *"Blocked by your organization's policies. Complete with Microsoft 365 Copilot, the trusted AI chat companion for work."*

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-2/p2-09-edge-paste-blocked.webp" alt="Microsoft Edge for Business blocks a prompt with sensitive text in ChatGPT" caption="Microsoft Edge for Business blocks the prompt before the text leaves the browser" %}

Peter is confused. He does not think he is exfiltrating data. He thinks he is building a better prototype.

That is the core challenge of AI-era data security:
**the user intent may be productivity, while the security outcome may still be data exposure.**

## Discovery: the AI Playground becomes visible

During a routine review, the security team looks at Data Security Posture Management in Microsoft Purview.
The AI Playground appears as a high-risk location. The signals are clear:

- many sensitive documents are present,
- some files are unlabeled,
- permissions are too broad,
- several files are accessible to more users than necessary,
- an exported settings file matches a credential sensitive information type,
- at least one DLP event shows an attempted interaction with an external AI app.

This is the moment when the situation changes.
The team realizes that the issue is not one blocked paste event.
The real issue is an unmanaged AI development workspace that has accumulated sensitive data, broad access and secrets.

## Investigation: turning alerts into a storyline

The analyst opens Security Copilot in the Purview portal and starts with a simple prompt:

> "Summarize the main risks related to the AI Playground site in the last 14 days."

The goal is not only to see alerts. The goal is to understand the sequence:

- who accessed the sensitive documents,
- which files were involved,
- whether any data was shared externally,
- whether secrets were present,
- whether DLP events were triggered,
- whether the activity looks malicious or operational.

A useful investigation does not stop at "something was blocked." It answers a better question: *"What is really happening here?"*

In this scenario, the conclusion is important: there are no strong indicators of malicious theft.
The pattern is more consistent with unmanaged AI experimentation.
That is still a serious risk, but it needs a different response than an insider theft investigation.

## The real problem is governance, not people

The team concludes that the developers were not trying to bypass policy. They were trying to move fast.
The organization did not yet provide enough structure around:

- approved AI experimentation environments,
- data classification for AI datasets,
- DLP for AI interactions,
- browser-based controls,
- secret scanning,
- access reviews,
- RAG dataset governance,
- content that agents can access.

In other words, the problem is not only a technical misconfiguration. It is a governance gap.

## Remediation: from sandbox to controlled innovation

The response should not be "stop using AI." The response should be: **make AI experimentation safe enough to scale.**

The remediation plan includes:

1. Restrict access to the AI Playground.
2. Remove broad access such as "Everyone except external users."
3. Apply or enforce sensitivity labels.
4. Remove exposed secrets and rotate the keys.
5. Create approved data locations for RAG and fine-tuning experiments.
6. Configure DLP policies for sensitive data going into AI apps.
7. Enable browser-based controls where appropriate.
8. Monitor AI-related user and agent activity.
9. Use Security Copilot to support investigation and response.
10. Document the pattern as an AI governance lesson learned.

The goal is not to punish the team. The goal is to turn unmanaged innovation into governed innovation.

## Rebuild it in your lab

You can build the AI Playground in a test tenant in about an hour. In the SharePoint admin center, create a team site
called *AI Playground Demo*, upload the synthetic files from the demo kit, and add *Everyone except external users* to the site's Members group.
The [demo kit](https://github.com/balagev/purview-ai-sandbox-demo) contains the files, including the fake API key, and the Bicep
template for the Azure side.

Expect small differences in your tenant. Microsoft keeps updating the built-in sensitive information types, so the classification
results (which types match, with what confidence) can differ from what I show here. Check them before you build DLP rules on them.

Two details from my own test runs save a lot of time. Sign in to ChatGPT before you paste: a signed-out session sent the prompt in an
encoded form that DLP didn't recognize, so it went through. And use ChatGPT for the demo: in my tenant, Gemini prompts went to an address
the Edge policy didn't inspect, so they weren't blocked. Endpoint DLP blocked both cases in a second test tenant.
Part 5 covers both policies, and the paste test needs one of them.

<details markdown="1">
<summary>PowerShell alternative</summary>

```powershell
# One-time: your own Entra app for PnP PowerShell (see the demo kit README)
$env:ENTRAID_APP_ID = "<client-id>"

./scripts/02-Create-AIPlayground-SharePoint.ps1 -TenantName "<tenant>" -OwnerUpn "admin@<tenant>.onmicrosoft.com"
./scripts/04-Upload-DemoFiles-To-SharePoint.ps1 -SiteUrl "https://<tenant>.sharepoint.com/sites/AI-Playground-Demo"

# Test tenant only: creates the intentional oversharing
./scripts/03-Configure-Oversharing-Demo.ps1 -SiteUrl "https://<tenant>.sharepoint.com/sites/AI-Playground-Demo" `
  -UseEveryoneExceptExternalUsers -IUnderstandThisCreatesIntentionalOversharing
```

</details>

> **Step by step:** the full click-by-click walkthrough for this part, with screenshots and PowerShell alternatives, is in the demo kit:
> [Part 2 walkthrough](https://github.com/balagev/purview-ai-sandbox-demo/blob/main/docs/walkthrough/part-2-build-the-scenario.md).
{: .prompt-info }

## Lesson learned

The AI Sandbox Breach is not a story about failure. It is a story about the default adoption pattern of generative AI:

People move faster than governance.
AI workflows move faster than security review.
Data moves faster than classification.

The good news is that this can be managed, but only if organizations treat AI readiness as a data security discipline.

In Part 3, I will go deeper into the discovery phase: how Microsoft Purview Data Security Posture Management helps
identify sensitive data hotspots, oversharing, exposed secrets and AI-related risk patterns before they become full incidents.

> The scenario in this series is fictionalized and uses only synthetic demo data. Product capabilities, names and
> availability vary by tenant, license, preview status and configuration. Checked against Microsoft documentation in December 2026.
{: .prompt-warning }
