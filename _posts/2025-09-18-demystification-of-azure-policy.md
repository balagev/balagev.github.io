---
title: "Talk: Demystification of Azure Policy"
description: >-
  Recording and slides of my Azure Policy talk (techConference Vienna and Experts Live Café, 2025) on best practices:
  effects, assignment scope, exemptions, Terraform coexistence and Enterprise Policy as Code.
date: 2025-09-18 18:00:00 +0200
categories: [Talks, Azure Governance]
tags: [azure policy, cloud governance, epac, policy as code, terraform, experts live]
image:
  path: /assets/img/posts/azure-policy/cover-demystify-azure-policy.webp
  alt: "Demystification of Azure Policy: best practices for effective cloud governance and security"
---

> This session was recorded at **Experts Live Café, September 2025**, hosted by Experts Live Austria.
> I also presented it at **Microsoft techConference 2025** at Messe Wien, Vienna, in June 2025.
> I added it to the blog in December 2026 so that my earlier talks are in one place.
> Azure Policy evolves quickly, so check the linked Microsoft documentation for anything that changed since.
{: .prompt-info }

## Recording

My session starts at **1:44:29** in the stream.

{% include embed/youtube.html id='rBGf8obliMY?start=6269' %}

[Watch on YouTube from my session](https://www.youtube.com/watch?v=rBGf8obliMY&t=6269s)

## Slides

[Download the slides (PDF, 4 MB)](/assets/slides/2025-09-demystify-azure-policy.pdf)

## What the talk covers

### The most common mistakes I see

- Following Microsoft guidance such as Azure Landing Zones, but treating it as a one-time deployment instead of an operating model.
- Using only the bare minimum of Azure Policy and leaving most of its value unused.
- Misusing exclusions, which quietly weakens enforcement.
- Not using initiatives, which makes policies hard to organize and maintain.

### RBAC and Azure Policy work together

RBAC answers *who can do what*. Azure Policy answers *what is allowed to exist*.
RBAC may allow someone to create a virtual machine, while a policy restricts the regions where it can be created.
You need both for real control.

### Core concepts

- A **policy definition** is a condition plus an effect: when the rule applies, and what happens then.
- An **initiative** groups policies for a common purpose, for example compliance with DORA or NIS2,
  and makes complex governance scenarios much easier to manage.
- **Effects** range from reporting only (`audit`, `auditIfNotExists`) through changing the request (`append`, `modify`)
  and deploying missing configuration (`deployIfNotExists`) to blocking (`deny`, `denyAction`).
- **Evaluation order matters.** `disabled` is checked first, then `append` and `modify`, then `deny`, `audit`, `manual`,
  `auditIfNotExists` and finally `denyAction`. Changes are applied before enforcement, so audit records reflect the final request.

### Remediation needs a managed identity

`modify` and `deployIfNotExists` change resources, so the assignment needs a managed identity with the right RBAC roles.
System-assigned identities are tied to a single assignment and limit the risk of reuse. User-assigned identities help keep
the number of role assignments under control in large environments.

### Assign at the right level

Assign policies high in the management group hierarchy and let inheritance do the work.
Subscription placement then decides which controls apply, which is also how you prevent "rogue" subscriptions.

### Working with policies day to day

- Start with built-in policies before writing custom ones.
- Run new policies in `audit` mode first, then move to enforcement.
- Group custom policies into initiatives.
- Monitor the compliance dashboard and automate remediation where you can.
- Use `audit` and `auditIfNotExists` for monitoring, `deny` for strict control,
  and `modify` and `deployIfNotExists` for automatic remediation.

### Azure Policy and Terraform

`modify` and `append` can conflict with desired-state tools such as Terraform, which then tries to revert the change.
Terraform's `lifecycle { ignore_changes = [...] }` handles this. Using [Azure Verified Modules](https://aka.ms/avm) that are already
policy-compliant avoids most of the friction.

### The art of exemptions

- **Mitigated** exemptions are permanent, but only when compensating controls are in place.
- **Waivers** are temporary and give teams time to remediate.
- Record the reason, the approver and the linked work item in the exemption metadata.
- Clean up orphaned exemptions that remain after a policy is deleted.

### Policy as code

[Enterprise Policy as Code (EPAC)](https://azure.github.io/enterprise-azure-policy-as-code/) brings policy definitions, initiatives, assignments and exemptions into Git
and deploys them through CI/CD pipelines to management groups, subscriptions or resource groups. This is how governance scales.

## Key takeaways

- RBAC plus Azure Policy gives you full control.
- Apply policies high in the hierarchy.
- Use initiatives for scalability.
- Start small, and grow with experience.

## Further reading

- [What is Azure Policy?](https://learn.microsoft.com/azure/governance/policy/overview)
- [Azure Policy effect basics and order of evaluation](https://learn.microsoft.com/azure/governance/policy/concepts/effect-basics)
- [Remediate non-compliant resources](https://learn.microsoft.com/azure/governance/policy/how-to/remediate-resources)
- [Azure Policy exemption structure](https://learn.microsoft.com/azure/governance/policy/concepts/exemption-structure)
- [Enterprise Policy as Code (EPAC)](https://azure.github.io/enterprise-azure-policy-as-code/)
