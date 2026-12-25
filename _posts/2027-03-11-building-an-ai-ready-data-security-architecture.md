---
title: "Building an AI-Ready Data Security Architecture"
description: >-
  From unmanaged experimentation to governed AI adoption: a three-plane reference model, a closed loop and a maturity path
  for AI-ready data security. The final part of the AI-Ready Data Security series.
date: 2027-03-11 09:00:00 +0100
categories: [Data Security, AI-Ready Data Security]
tags: [microsoft purview, security copilot, entra agent id, ai governance, architecture]
image:
  path: /assets/img/posts/ai-ready-data-security/cover-part-6.webp
  alt: "Building an AI-Ready Data Security Architecture: AI-Ready Data Security, Part 6"
---

{% include series-nav.html series="ai-ready-data-security" part=6 %}

Across this series, we followed one scenario: the AI Sandbox Breach.

A developer team created an AI Playground to test prompts, RAG, embeddings and quick prototypes. The workspace started harmlessly.
Then real business data appeared. Permissions stayed broad. API keys were stored in files.
Sensitive content became part of experimentation. A DLP event revealed that confidential data was moving toward an external AI app.

The lesson is not that AI experimentation is bad. **The lesson is that AI experimentation needs architecture.**

## AI security starts with data architecture

Many AI programs begin with model and platform selection:

- Which LLM should we use?
- Should we use Microsoft 365 Copilot, Microsoft Foundry, OpenAI or another platform?
- Should we build agents?
- Should we use RAG?
- Should we fine-tune?

These are important questions. But before an organization can safely scale AI, it must answer a more fundamental one:
**"Is our data ready for AI?"**

If sensitive data is unlabeled, overshared, unmanaged or full of secrets, AI will amplify the problem.

- A model does not fix bad data governance.
- An agent does not fix excessive permissions.
- A chatbot does not fix unclassified content.
- A RAG pipeline does not fix uncontrolled data exposure.

AI-ready architecture begins with data security posture.

## The reference model: three planes

A useful way to design AI-ready data security is to split the architecture into three planes.

### 1. Data plane

The data plane answers: what data do we have, where is it, how sensitive is it, who can access it,
is it overshared, is it labeled, and is it approved for AI use?

Key capabilities:

- Microsoft Purview classification and sensitivity labels,
- Data Security Posture Management,
- DLP,
- Insider Risk Management signals,
- eDiscovery and audit,
- credential detection with sensitive information types,
- data lifecycle management.

The data plane is the foundation. Without it, AI governance stays theoretical.

### 2. Identity and access plane

The identity plane answers: who can use AI tools, who can reach sensitive datasets, which groups may build AI prototypes,
which service principals, managed identities and **agents** can access data, and whether Conditional Access and least privilege are enforced.

Key capabilities:

- Microsoft Entra ID and Conditional Access,
- access reviews and identity governance,
- privileged access management,
- group-based segmentation,
- workload identity controls,
- **Microsoft Entra Agent ID**: a dedicated identity for each AI agent, with sponsors and owners,
  Conditional Access for agents, and agent risk detection.

AI systems are not only applications. They are access paths. If identity is weak, AI access is weak.
Giving every agent its own identity is what makes it possible to apply policy to it and to recognize it in audit logs.

{% include screenshot.html src="/assets/img/posts/ai-ready-data-security/part-6/p6-01-entra-agent-identities.webp" alt="Agent identities in the Microsoft Entra admin center" caption="Microsoft Entra Agent ID: every agent gets its own identity, sponsor and owner" %}

Don't expect the identity plane and the AI control plane to show the same list. In my demo tenant, Entra listed three agent identities,
including the project identity that Microsoft Foundry creates for every project, and none of them appeared in Purview AI observability.
Purview reads the Agent 365 registry, and an identity alone doesn't put an agent there. The inventory you trust has to come from both.

### 3. AI control plane

The AI plane answers: which AI tools are approved, which are unmanaged, which agents exist, which data can be used
for prompts, RAG or fine-tuning, whether AI actions are observable, whether risky interactions are blocked, warned or logged,
and whether the SOC can investigate AI-related activity.

Key capabilities:

- approved Copilot and agent platforms,
- DSPM **AI observability**: an inventory of agents and their sensitive interactions,
- Purview DLP for Copilot and agent interactions,
- Browser Data Security and Network Data Security for unmanaged AI apps,
- Microsoft Defender for Cloud Apps where applicable,
- Security Copilot and its triage agents for investigation,
- **Microsoft Agent 365** as the registry and control point for agents across Microsoft 365, where licensed.

This plane connects AI usage with data security and security operations.

## The closed-loop model

AI-ready data security is not a one-time deployment. It is a loop:

1. **Discover** sensitive and exposed data.
2. **Classify** and label it.
3. **Govern** access, for users and agents.
4. **Protect** data movement with DLP, browser and network controls.
5. **Monitor** user, app and agent activity.
6. **Investigate** with Security Copilot and security tooling.
7. **Remediate** access, policy and data issues.
8. **Improve** the architecture based on real signals.

This is how organizations move from reactive blocking to mature governance.

## A maturity model for AI data security

Most organizations will not reach full maturity in one step. A practical path:

**Level 1: Ad-hoc AI usage.** Users and teams experiment independently. Data is copied into AI tools without a consistent policy.
Security has limited visibility.

**Level 2: Basic controls.** Approved AI tools are defined, obvious risky destinations are blocked,
and the first sensitivity labels and DLP policies are in place.

**Level 3: Data posture visibility.** DSPM identifies sensitive data, oversharing, secrets and risky AI workspaces.
Security prioritizes based on exposure patterns.

**Level 4: AI-aware guardrails.** DLP, browser and network controls, access governance and monitoring are aligned with AI usage.
Approved RAG and fine-tuning datasets are defined.

**Level 5: Governed, agent-aware AI ecosystem.** Agents have their own identities and owners, AI apps and agents are monitored,
sensitive data use is governed, investigations are supported by Security Copilot, and policy improves continuously based on real behavior.

The goal is not perfection from day one. **The goal is measurable progress.**

## What a secure AI sandbox looks like

The AI Playground in the story was unmanaged. A mature version would look very different:

- created through an approved request process,
- assigned to a business owner and a technical owner,
- restricted to an approved group,
- connected only to approved data sources,
- monitored by Purview and security tooling,
- covered by sensitivity labels and DLP,
- scanned for secrets, with secrets kept in an approved secret store,
- any agents registered with their own identity and sponsor,
- reviewed regularly,
- documented as an AI experimentation environment.

This does not slow innovation down. It stops every team from reinventing AI governance on its own.

## Security Copilot's role in the architecture

Security Copilot should not be seen only as a chatbot for analysts. In this architecture, it helps close the loop:

- summarize posture risks,
- triage DLP and Insider Risk alerts with its agents,
- explain which sensitive data was involved,
- reconstruct timelines,
- suggest remediation steps,
- draft user coaching messages,
- generate investigation queries,
- help the SOC move from signal to decision.

The key value is context. AI security generates many signals; Copilot helps turn them into a usable operational story.

## The practical starting point

For organizations starting this journey, I would not begin with a massive transformation program. I would begin with five practical steps:

1. Find out where AI experimentation is already happening.
2. Find sensitive data hotspots and overshared locations.
3. Define approved AI tools and approved AI workspaces.
4. Put initial DLP and browser protections in place for sensitive data going into AI apps.
5. Set up an investigation and remediation workflow using Purview, Defender, Entra and Security Copilot.

This creates the foundation. From there, the organization can mature toward agent identities and observability,
approved RAG datasets, and closed-loop security operations.

> The [demo kit](https://github.com/balagev/purview-ai-sandbox-demo) for this series includes architecture notes,
> the full demo runbook and a [step-by-step walkthrough](https://github.com/balagev/purview-ai-sandbox-demo/blob/main/docs/walkthrough/README.md) for every part, with screenshots and
> PowerShell alternatives, so you can rebuild the AI Sandbox Breach in a test tenant.
{: .prompt-tip }

## Final takeaway

AI readiness is not only about models. It is about data.

The organizations that succeed with AI will be the ones that know their data, classify it, govern access to it,
monitor how it flows into AI systems, and respond quickly when risk appears.

The AI Sandbox Breach started as a simple developer experiment. It became a data security lesson.
And that is the point of this series:

AI did not just change productivity.
AI changed data movement.
And data security must evolve with it.

## Further reading

- [Learn about Data Security Posture Management](https://learn.microsoft.com/purview/data-security-posture-management-learn-about)
- [What is Microsoft Entra Agent ID?](https://learn.microsoft.com/entra/agent-id/identity-professional/microsoft-entra-agent-identities-for-ai-agents)
- [Protect agent identities with Microsoft Entra (Agent 365)](https://learn.microsoft.com/microsoft-agent-365/admin/capabilities-entra)
- [Security Copilot agents in Microsoft Purview](https://learn.microsoft.com/purview/copilot-in-purview-agents-overview)

> The scenario in this series is fictionalized and uses only synthetic demo data. Product capabilities, names and
> availability vary by tenant, license, preview status and configuration. Checked against Microsoft documentation in December 2026.
{: .prompt-warning }
