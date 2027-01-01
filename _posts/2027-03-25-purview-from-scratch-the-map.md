---
title: "Microsoft Purview from scratch: what is in it, and where do you start?"
description: >-
  Purview is one name for many products. Part 1 of a hands-on series sorts them into five jobs, shows what you get
  with E3 and E5, and tells you which parts to ignore at the beginning.
date: 2027-03-25 09:00:00 +0100
categories: [Data Security, Purview from scratch]
tags: [microsoft purview, information protection, dlp, insider risk management, licensing, getting started]
image:
  path: /assets/img/posts/purview-from-scratch/cover-part-1.webp
  alt: "Microsoft Purview from scratch, Part 1: what is in it, and where do you start?"
---

{% include series-nav.html series="purview-from-scratch" part=1 %}

*This article is also available in [Hungarian](/posts/purview-from-scratch-the-map-hu/).*

Open the Microsoft Purview portal for the first time and you see a handful of cards: Information Protection, Data Loss
Prevention, Insider Risk Management. Select **View all solutions**, and there are many more: Audit, eDiscovery, DSPM and
others. Each one is a product with its own settings,
roles and documentation. It's hard to tell which one comes first.

This series starts at zero and builds one small lab, step by step. Every part adds one piece and ends with something you
can check yourself. This first part has no lab. It gives you the map, so the other nine make sense.

## Purview is five jobs

I find it easier to forget the product names for a moment and look at the jobs. Each job answers one question.

| Job | The question | Purview solutions |
|---|---|---|
| **Know** | What sensitive data do we have, and where is it? | Classifiers, data explorer, DSPM |
| **Label and protect** | How do we mark it, and who may open it? | Information Protection (sensitivity labels) |
| **Prevent** | How do we stop it from leaving? | Data Loss Prevention |
| **Watch** | What happened, and who needs attention? | Audit, activity explorer, Insider Risk Management |
| **Keep or delete** | How long do we need it? | Data Lifecycle Management, Records Management, eDiscovery |

{% include screenshot.html src="/assets/img/posts/purview-from-scratch/part-1/map-five-jobs.webp" alt="Map of Microsoft Purview: know, label and protect, prevent, watch, keep or delete" caption="Five jobs, and the Purview solutions behind them" %}

This series covers the first four jobs. The fifth is just as important, but it has a different audience, usually legal and
records management, and it would double the length.

## The two building blocks everything shares

Two things appear in almost every Purview solution. If you understand them, the rest gets much easier.

**Classifiers** recognize content. The most common one is the *sensitive information type* (SIT): a pattern that finds an
IBAN, a credit card number or a tax ID. You don't configure it once per product. A SIT that you create is available in
DLP, in auto-labeling and in Insider Risk Management.

**Sensitivity labels** mark content. A label such as *Confidential* is stored in the file itself and travels with it. DLP
can react to it, Copilot respects it, and Audit records when somebody changes it.

That also explains the order of this series: first teach Purview to recognize your data (Part 3), then mark it (Parts 4
and 5), then build rules on top (Parts 6 and 7). You can create a DLP policy on day one, but you'll rebuild it once you
have labels.

## What do you get with E3, and what needs E5?

This question decides which parts of the series you can follow in your own tenant.

| Capability | Microsoft 365 E3 | Microsoft 365 E5 |
|---|---|---|
| Apply sensitivity labels by hand | Yes | Yes |
| Apply labels automatically (Office apps and service) | No | Yes |
| Default label for a SharePoint library | No | Yes |
| DLP for Exchange, SharePoint and OneDrive | Yes | Yes |
| DLP for Teams chat and channel messages | No | Yes |
| Endpoint DLP (Windows and macOS devices) | No | Yes |
| Activity explorer and data explorer | Only summary counts in data explorer | Yes |
| Insider Risk Management, Adaptive Protection | No | Yes |
| Audit log | 180 days | One year for Entra ID, Exchange and SharePoint activity |

Business Premium includes manual labels and DLP for Exchange, SharePoint and OneDrive too. If you have E3, you don't have
to move everybody to E5: the *Microsoft Purview Suite* add-on (it used to be called Microsoft 365 E5 Compliance) brings
the same Purview features.

> Licensing changes more often than the technology. Check the
> [Microsoft Purview service description](https://learn.microsoft.com/office365/servicedescriptions/microsoft-365-service-descriptions/microsoft-365-tenantlevel-services-licensing-guidance/microsoft-purview-service-description)
> before you plan a rollout. Checked in January 2027.
{: .prompt-info }

## A tour of the portal in five minutes

Everything lives at [purview.microsoft.com](https://purview.microsoft.com). Four places are worth knowing before Part 2:

- **Solutions** in the left navigation: the full list of products. The home page only shows some of them as cards.
- **Settings**: portal-wide and per-solution settings. Device onboarding and many DLP options are here, not in the
  solution itself.
- **Settings → Roles and scopes → Role groups**: who may do what. Purview has its own role groups, next to the Entra
  roles.
- **Trials and recommendations** on the home page: this is where you start a trial.

{% include screenshot.html src="/assets/img/posts/purview-from-scratch/part-1/portal-home.webp" alt="Microsoft Purview portal home page with the solution cards and the left navigation" caption="The Purview portal: Solutions, Settings and the solution cards" %}

If a solution is missing, it's usually one of two things: your account doesn't have the role, or the tenant doesn't have
the license. The portal simply doesn't show what you can't use, so check both first.

## What you can ignore for now

Some of these never come back in this series, and one does. I note it at each item.

**Data governance.** Purview also has a catalog for data teams: Unified Catalog and the older, classic data governance
features. Many introductions still present it as one of the main pillars. In November 2026, Microsoft announced that it is
being retired. New accounts can no longer be created, the existing features stay in maintenance mode until November 12,
2027, and Microsoft Fabric takes over the role. **Data security and compliance in Purview are not affected.** If you start
today, skip the catalog. This series doesn't cover it.

**Security Copilot and the agents.** They're useful, but they summarize signals from the other solutions. Without labels
and policies, there isn't much to summarize. They aren't part of this series either. When your basics are in place, read
[From Signals to Storyline](/posts/from-signals-to-storyline/), where I use them to investigate an incident.

**DSPM, until Part 10.** Data Security Posture Management shows how well your data is protected, so it has more to say once
there are labels and policies. We open it in the last part. If you explore it earlier, check the version: the portal still
has the older *DSPM for AI (classic)*, and Microsoft Learn also describes a *DSPM (classic)*. The current one is simply
called *DSPM*.

## Three expectations to set early

**Purview is slow, and that's normal.** A new label can take up to 24 hours to appear in the apps. Counts in data explorer
can lag by up to seven days, and up to fourteen days for SharePoint files. If something doesn't work after ten minutes, it
may not be broken. I'll tell you the waiting time in every part.

**Start with simulation.** DLP and auto-labeling can both run without touching anything. We'll do that every time.

**Technology is the smaller half.** Purview can block a file, but it can't decide what "confidential" means in your
company. Ask the people who own the data before you create the first label.

## What you need to follow along

A test tenant with E5 features, never your production tenant. If your organization has Microsoft 365 E3, or Office 365 E3
together with Enterprise Mobility + Security E3, you can start the
[Microsoft Purview Suite trial](https://learn.microsoft.com/purview/purview-trial): 25 licenses for 90 days. For Part 7 you
also need one Windows 11 device, and a virtual machine is fine.

## The plan

Part 2 builds the lab: three SharePoint sites, a few test users, files with fake data and an admin account that isn't
Global Administrator. If you already know the basics and want the advanced topics, have a look at the
[AI-Ready Data Security series](/posts/the-new-threat-model-of-the-ai-era/) instead.

## Further reading

- [Where to start with Microsoft Purview](https://learn.microsoft.com/purview/purview-where-to-start)
- [Learn about the Microsoft Purview portal](https://learn.microsoft.com/purview/purview-portal)
- [Permissions in the Microsoft Purview portal](https://learn.microsoft.com/purview/purview-permissions)
- [Data governance roles and permissions](https://learn.microsoft.com/purview/data-governance-roles-permissions), with the
  retirement notice

> Checked against Microsoft documentation in January 2027. Names, licensing and availability change, and they can differ in
> your tenant.
{: .prompt-warning }
