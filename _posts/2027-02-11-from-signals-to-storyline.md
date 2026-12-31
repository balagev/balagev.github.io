---
title: "From Signals to Storyline"
description: >-
  Investigating AI data risk with Security Copilot: from scattered DLP, Insider Risk and identity signals to a
  coherent incident storyline. Part 4 of the AI-Ready Data Security series.
date: 2027-02-11 09:00:00 +0100
categories: [Data Security, AI-Ready Data Security]
tags: [security copilot, microsoft purview, dlp, insider risk, soc, ai security]
image:
  path: /assets/img/posts/ai-ready-data-security/cover-part-4.webp
  alt: "From Signals to Storyline: AI-Ready Data Security, Part 4"
---

{% include series-nav.html series="ai-ready-data-security" part=4 %}

In Part 3, we looked at how Microsoft Purview Data Security Posture Management helps identify AI-era data risks:
sensitive data hotspots, oversharing, exposed credentials and risky AI workspaces.

Discovery is essential, but it is not enough. At some point the security team has to answer a harder question:
**"What actually happened?"**

This is where many organizations struggle. They may have a DLP alert, a sensitive file finding, audit events,
Insider Risk indicators, Entra sign-in context and Defender signals. But these signals often live in different places,
and the analyst has to build the storyline by hand.

## The AI Sandbox Breach investigation

The security team has found that the AI Playground contains:

- sensitive documents,
- broad permissions,
- exposed secrets,
- AI-related folders,
- at least one DLP event involving an external generative AI app.

The immediate question is not simply *"Was there an alert?"* The better questions are:

- Which users were involved?
- Which sensitive files were accessed?
- Was data only accessed, or also copied, pasted, uploaded or shared?
- Were secrets exposed?
- Is there any sign of malicious intent?
- Is this an insider risk case, a policy violation, or unmanaged innovation?
- What remediation is appropriate?

A good investigation separates **intent, impact and exposure**.

## Why AI incidents are hard to interpret

In AI-related incidents, normal productivity actions can look suspicious:

- A developer downloading documents may be preparing a RAG prototype.
- A business user pasting text into an AI app may be polishing a presentation.
- A data scientist collecting files may be building a test dataset.
- An agent reading many documents may be running a legitimate workflow.

The same action can carry very different risk depending on context. That is why the investigation needs more than raw events.
It needs correlation.

## Security Copilot as an investigation assistant

Security Copilot helps analysts reason across security signals in natural language.
It is available as a standalone portal and **embedded in the Purview portal**, next to the DLP and Insider Risk alerts.
For organizations with Microsoft 365 E5 or E7, it is now included in the license with a monthly compute allowance.

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-4/p4-02-dlp-alert-copilot-summary.webp" alt="Security Copilot summary embedded in a DLP alert in the Purview portal" caption="Security Copilot embedded in the Purview DLP alert pane" %}

In our scenario, the analyst might start with:

> "Summarize the main data security risks related to the AI Playground site in the last 14 days."

Then continue with:

> "Show a timeline of user activity involving sensitive files and AI-related DLP events."

Then:

> "Identify whether any exposed secrets were accessed or shared."

And finally:

> "Assess whether this looks like malicious exfiltration or unmanaged AI experimentation."

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-4/p4-03-copilot-risk-summary.webp" alt="Security Copilot risk summary for the AI Playground site" caption="The first answer: a risk summary for the AI Playground" %}

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-4/p4-04-copilot-timeline.webp" alt="Security Copilot timeline of user activity and DLP events" caption="The reconstructed timeline of file access and DLP events" %}

The value is not that Copilot replaces the analyst.
The value is that it helps the analyst ask better questions and connect signals faster.

## Let the agents do the first pass

Purview also includes **Security Copilot triage agents** for Data Loss Prevention and Insider Risk Management (some capabilities are still in preview).
They review incoming alerts, look at the sensitive content, the exfiltration risk and the policy involved,
and sort the alerts into *Needs attention* and *Less urgent*, with an explanation of their reasoning.

In a busy queue, this helps with the noise: alerts with a higher content, exfiltration or policy risk rise to the top,
while lower-risk alerts drop down the list.

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-4/p4-06-triage-agent-queue.webp" alt="DLP alert queue sorted by the Security Copilot triage agent" caption="The DLP Triage Agent sorts the queue into Needs attention and Less urgent" %}

Check which alert sources the agent supports. The documentation lists Exchange, SharePoint, OneDrive, Teams and devices,
and device alerts need evidence collection turned on. The Edge for Business policy that blocked Peter's paste isn't on that list,
so don't expect the agent to triage that alert. Some rule conditions are only partly triaged, and policies in simulation mode
aren't triaged at all.

DLP alerts also flow into the **Microsoft Defender portal**, where related alerts are grouped into incidents.
If insider risk data sharing is turned on, the user's insider risk severity appears there too.

One recent change can make this step look broken. Since October 2026, a built-in alert tuning rule in Defender XDR sets DLP signals as
*behaviors* instead of alerts: they stay in the Purview portal and in Advanced hunting (`BehaviorInfo`), but no alert or incident appears in Defender.
If you want DLP incidents in Defender, turn the rule off under **Settings** → **Microsoft Defender XDR** → **Alert tuning**.
The change can take an hour or more, and it applies only to new signals: in my tenant, a paste right after turning the rule off still became a behavior, and one about 90 minutes later became an incident.
Julian Kusenberg looks at a related puzzle from the Purview side, where Audit shows a DLP rule match but the Alerts
dashboard stays empty: [Purview Saw It. So Where Is My Alert?](https://kusenberg.net/purview-saw-it-so-where-is-my-alert)

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-4/p4-07-defender-incident.webp" alt="Microsoft Defender incident created from the demo DLP alert" caption="The DLP alert as an incident in the Defender portal, with the matched sensitive info types" %}

<details markdown="1">
<summary>KQL alternative: Advanced hunting</summary>

The same timeline is available in Defender Advanced hunting (Investigation & response → Hunting → Advanced hunting).
A shortened version of the demo kit query:

```kusto
let AIDomains = dynamic(["chatgpt.com", "chat.openai.com", "gemini.google.com", "chat.deepseek.com", "copilot.microsoft.com"]);
CloudAppEvents
| where Timestamp > ago(14d)
| where ActionType has_any ("Dlp", "Paste", "Upload") or tostring(RawEventData) has_any (AIDomains)
| project Timestamp, AccountDisplayName, ActionType, Application, ObjectName
| order by Timestamp asc
```

The full queries are in the demo kit's [`kql`](https://github.com/balagev/purview-ai-sandbox-demo/tree/main/kql) folder;
query `07` works in Advanced hunting without Microsoft Sentinel.

</details>

## Turning alerts into a timeline

In the AI Sandbox Breach, the timeline might show:

1. Peter accessed several internal documents in the AI Playground.
2. He uploaded more files into a RAG dataset folder.
3. A configuration file with a potential API key appeared in the workspace.
4. The site stayed broadly accessible.
5. A DLP policy blocked or warned on an attempted paste into an external AI app.
6. Other users also accessed the same sensitive workspace.

On their own, these look like separate findings. Together they tell a story:
**an unmanaged AI experimentation workspace became a sensitive data exposure point.**

## The most important investigation question

In many AI security cases, the most important question is not *"Which control fired?"*
It is **"What business process created this risk?"**

In our scenario, the answer is clear. The organization allowed AI experimentation before it defined safe patterns
for data access, approved datasets, DLP controls, secret handling and workspace governance.
The DLP event was only the visible symptom. The root cause was missing AI data governance.

## What the analyst needs at the end

A useful Security Copilot-assisted investigation should produce practical output:

- a summary of the incident,
- the users involved,
- the files and locations involved,
- sensitivity and classification context,
- DLP and policy events,
- exposed secrets or credentials,
- likely intent,
- business impact,
- recommended remediation,
- follow-up controls.

Not just "something happened," but "this is what happened, this is why it matters, and this is what should happen next."

## Human decision-making remains critical

Security Copilot can summarize, correlate and recommend. The final interpretation still belongs to the security team.
Especially in AI-related cases, telling malicious behavior from unmanaged innovation needs human judgment. The team still decides:

- Should this become an Insider Risk case?
- Should the user receive coaching?
- Should access be restricted immediately?
- Should the API keys be rotated?
- Should we create an approved AI development workspace?
- Should the DLP policy be tuned to reduce false positives?

**Copilot accelerates the work. It does not remove accountability.**

## What I would show in a demo

1. A natural-language investigation prompt in Security Copilot.
2. The generated summary of risks for the AI Playground.
3. A timeline of access, DLP and file activity.
4. The DLP triage agent's view of the alert queue.
5. The intent assessment: malicious exfiltration or unmanaged AI experimentation.
6. A remediation plan generated from the findings.

The key moment is not the prompt itself. It is the shift from scattered signals to a coherent storyline.

> **Step by step:** the full click-by-click walkthrough for this part, with screenshots and PowerShell alternatives, is in the demo kit:
> [Part 4 walkthrough](https://github.com/balagev/purview-ai-sandbox-demo/blob/main/docs/walkthrough/part-4-investigate.md). The full prompt script is in the [demo kit](https://github.com/balagev/purview-ai-sandbox-demo/tree/main/copilot-prompts).
{: .prompt-info }

## Why this matters

AI will generate more security signals, not fewer: more prompts, more agents, more datasets, more browser interactions,
more data movement. The winning capability will not be alert volume. It will be the ability to reason across signals quickly and accurately.

In Part 5, we move from investigation to enforcement: how DLP, browser and network protection, and AI guardrails help stop
sensitive data from flowing into unmanaged AI apps.

## Further reading

- [Security Copilot agents in Microsoft Purview](https://learn.microsoft.com/purview/copilot-in-purview-agents-overview)
- [Security Copilot for Microsoft 365 E5 and E7 customers](https://learn.microsoft.com/copilot/security/security-copilot-inclusion)
- [Learn about investigating DLP alerts](https://learn.microsoft.com/purview/dlp-alert-investigation-learn)
- From the community: [Data Security Investigations – a first look](https://kusenberg.net/data-security-investigations-a-first-look) by Julian Kusenberg (Microsoft MVP)
- From the community: [Purview Saw It. So Where Is My Alert?](https://kusenberg.net/purview-saw-it-so-where-is-my-alert) by Julian Kusenberg (Microsoft MVP)

> The scenario in this series is fictionalized and uses only synthetic demo data. Product capabilities, names and
> availability vary by tenant, license, preview status and configuration. Checked against Microsoft documentation in December 2026.
{: .prompt-warning }
