---
title: "The New Threat Model of the AI Era"
description: >-
  Generative AI changed how data moves. Part 1 of the AI-Ready Data Security series explains why AI readiness
  is a data security topic first, and where Microsoft Purview, DSPM and Security Copilot fit.
date: 2026-12-19 09:00:00 +0100
categories: [Data Security, AI-Ready Data Security]
tags: [microsoft purview, security copilot, dspm, dlp, generative ai, ai security]
image:
  path: /assets/img/posts/ai-ready-data-security/cover-part-1.webp
  alt: "AI-Ready Data Security: Purview meets Security Copilot, Part 1"
---

> **AI-Ready Data Security: Purview meets Security Copilot.** This is **Part 1** of a six-part series.
>
> 1. **The New Threat Model of the AI Era** (this article)
> 2. The AI Sandbox Breach: how a developer playground became an AI data risk (coming soon)
> 3. Finding the Problem: how Data Security Posture Management discovers AI-era data risks (coming soon)
> 4. From Signals to Storyline: investigating AI data risk with Security Copilot (coming soon)
> 5. Responding to AI Data Risks: DLP, browser protection and AI guardrails (coming soon)
> 6. Building an AI-Ready Data Security Architecture (coming soon)
{: .prompt-info }

Generative AI did not simply add another productivity tool to the enterprise. It changed how data moves.

For years, data protection teams monitored relatively predictable channels: email forwarding, file sharing, USB copy,
cloud uploads, screenshots, endpoint sync, or uploads to known SaaS platforms. These risks were not always easy to manage,
but they were at least familiar.

GenAI introduced a different pattern.

A user can now paste sensitive business context into a prompt. A developer can send source code to an external model
through an API. A project team can build a RAG prototype on top of unclassified SharePoint content. A data scientist can
prepare fine-tuning data using real customer records because "test data was not realistic enough." An autonomous agent can
access, summarize, transform, or act on data at a scale that traditional review processes were not designed for.

That is the new threat model of the AI era.

The question is no longer only: *"Where is our sensitive data stored?"*

The question is also: *"How is that data being used by AI systems, prompts, agents, models, and automation flows?"*

## The prompt box became a new data movement channel

Traditional data loss scenarios were often tied to well-understood actions:

- sending a file by email,
- copying data to removable media,
- uploading documents to unsanctioned cloud storage,
- sharing folders too broadly,
- synchronizing data to unmanaged devices.

AI workflows are more subtle.

Sensitive content may be copied into a prompt for rewriting, summarization, translation, code review, classification,
or analysis. The user may not think of this as data movement at all. From their perspective, they are simply being productive.

But from a security perspective, the data has moved into a new processing context.

This is why AI security cannot be treated only as a model governance topic. **It is a data security topic first.**

Before organizations can safely scale Copilot, agents, or custom AI applications, they need to understand:

- what sensitive data exists,
- where it is located,
- who has access to it,
- whether it is overshared,
- whether secrets or credentials are present,
- whether it is being used in prompts, RAG pipelines, fine-tuning datasets, or AI agents.

## Shadow AI is usually not malicious

One of the most important realities of AI adoption is that Shadow AI is often created by good people with good intentions.

Developers test embeddings. Business users test summarization. Analysts upload spreadsheets to accelerate reporting.
Teams create unofficial AI workspaces because waiting for a full enterprise AI platform takes too long.

Typical patterns include:

- personal or unmanaged AI accounts,
- API keys stored in scripts or notebooks,
- internal documents uploaded to external AI tools,
- RAG indexes built from mixed or unlabeled datasets,
- experimental agents connected to production data,
- broad SharePoint access inherited from older collaboration sites.

The problem is not that people want to bypass security. The problem is that AI makes ungoverned data movement extremely easy.

Innovation moves faster than governance.
Data moves faster than classification.
AI workflows move faster than traditional controls.

## Why traditional DLP alone is not enough

Classic DLP remains important. It still protects sensitive content across files, email, endpoints, cloud services,
and collaboration platforms.

But AI workflows add new dimensions:

- prompts,
- grounding data,
- RAG datasets,
- model ingestion,
- generated responses,
- agent actions,
- browser-based AI usage,
- unmanaged AI applications.

This does not make DLP obsolete. It means DLP needs to become part of a broader, AI-aware data security posture.

Organizations need to move from isolated controls to a closed-loop model:

**Discover → Classify → Protect → Monitor → Investigate → Remediate → Improve**

That is where Microsoft Purview, Data Security Posture Management, DLP, browser-based protection, Insider Risk signals,
and Security Copilot become relevant.

## The three pillars of AI-ready data security

For this series, I will focus on three Microsoft security pillars.

### 1. Microsoft Purview: know and protect your data

Purview provides the foundation: classification, sensitivity labels, DLP, audit, eDiscovery, Insider Risk Management,
and data security posture visibility.

For AI, this matters because AI systems are only as safe as the data they can access.

If sensitive data is unlabeled, overshared, or hidden in unmanaged locations, AI adoption will amplify the risk.

### 2. Data Security Posture Management: find exposure before it becomes an incident

Microsoft Purview Data Security Posture Management (DSPM) now brings the earlier *DSPM* and *DSPM for AI* experiences together
in one place. It helps you answer four practical questions: what data you have, where it is stored, who can access it,
and how it is protected. It covers traditional apps as well as AI apps and agents.

In practice, this means:

- data risk assessments that surface **oversharing** in SharePoint before Copilot or an agent can retrieve that content,
- insight into **AI interactions**, including prompts that contain sensitive information and DLP matches on AI sites,
- an **inventory of AI agents** and their sensitive interactions,
- and, through Purview classification, **credential detection** with sensitive information types such as the
  *All credentials* bundle, which finds API keys, connection strings and tokens in files.

In the AI era, this is especially important for developer workspaces, RAG datasets, fine-tuning data,
collaboration sites, and agent-accessible content.

### 3. Security Copilot: turn signals into an investigation

Security teams do not need more isolated alerts. They need context.

Security Copilot helps analysts reason across signals from Purview, Defender, Entra, and other sources. It is now
embedded in the Purview portal, and its agents (some still in preview) can triage DLP and Insider Risk Management alerts, sorting
them into what needs attention now and what can wait. For organizations with Microsoft 365 E5 or E7, Security Copilot is included
in the license, with a monthly compute allowance.

The value is not only alert summarization. The value is turning scattered events into a storyline:

- What happened?
- Which user or agent was involved?
- Which sensitive data was accessed?
- Was data pasted, uploaded, shared, or exposed?
- Is this malicious behavior or unmanaged innovation?
- What should we do next?

## Introducing the recurring scenario: The AI Sandbox Breach

To make this practical, the next articles follow a fictionalized but realistic scenario:

A developer team creates an internal **AI Playground** to test prompts, RAG, embeddings, and quick prototypes.
At first, the site contains harmless sample files. Over time, real business data appears. Permissions remain broad.
API keys are stored in configuration files. Sensitive documents are used for testing. Eventually, a developer tries to paste
confidential content into an external AI tool.

This is not a story about hackers or malicious insiders.

It is a story about unmanaged innovation.

And that is exactly why it matters.

In the next part, we will walk through the full AI Sandbox Breach narrative: how it starts, how the risk grows,
how Purview discovers it, and how Security Copilot helps reconstruct the timeline.

AI did not just add another tool.
AI changed how data moves.
And where data moves, risk follows.

## Further reading

- [Learn about Data Security Posture Management](https://learn.microsoft.com/purview/data-security-posture-management-learn-about)
- [Microsoft Purview data security and compliance protections for generative AI apps](https://learn.microsoft.com/purview/ai-microsoft-purview)
- [Security Copilot agents in Microsoft Purview](https://learn.microsoft.com/purview/copilot-in-purview-agents-overview)
- [All credentials sensitive information type](https://learn.microsoft.com/purview/sit-defn-all-creds)

> The scenario in this series is fictionalized and uses only synthetic demo data. Product capabilities, names and
> availability vary by tenant, license, preview status and configuration. Checked against Microsoft documentation in December 2026.
{: .prompt-warning }
