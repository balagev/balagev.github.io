---
title: "Your pipeline is exempt from Azure Policy. Now what?"
description: >-
  You can exempt a pipeline or a group from an Azure Policy assignment. I tested what comes next: the compliance state,
  changes by other people, and the minute the exemption expires.
date: 2027-01-26 09:00:00 +0100
categories: [Azure, Azure Governance]
tags: [azure policy, exemptions, governance, github actions, bicep, resource graph]
image:
  path: /assets/img/posts/azure-policy-identity-exemptions/cover-policy-exemptions.webp
  alt: "The policy lets the exempt pipeline through and denies the developer, but the new storage account is non-compliant"
---

You have a deny policy that blocks public storage accounts. One deployment pipeline has a good reason to create one.
What do you do?

Until recently, you exempted a scope, for example the resource group. That lets the pipeline in, but it also lets in
everyone else who can deploy there. An identity-based exemption is narrower. It says who may pass, not only where.

In November 2026 I introduced this feature in a short
[LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7528411229804138496/). Now I have finally tried it.
Setting one up is easy. I wanted to know what happens **after** that, so I built a small lab and tested it. Three results
matter most:

- The resource created with the exemption shows up as **non-compliant**, not as exempt.
- Anyone with write access can switch public access off on it, but only an exempt caller can switch it back on.
- Within 30 seconds of the expiry, the same pipeline with the same template was denied.

Everything is in the lab repo, so you can repeat it:
[balagev/azure-policy-identity-exemption-lab](https://github.com/balagev/azure-policy-identity-exemption-lab).

## The setup

The policy is the built-in *Storage accounts should disable public network access*, assigned with `Deny` to one resource
group. Three callers have the Contributor role on that group:

| Caller | Exempt? |
|---|---|
| GitHub Actions pipeline (managed identity, OIDC) | Yes, directly |
| Platform engineer | Yes, through a security group |
| Developer | No |

I also gave one storage account a classic exemption, to have something to compare with.

The exemption is a normal `policyExemptions` object. The new part is the selector:

```bicep
resource exemption 'Microsoft.Authorization/policyExemptions@2026-01-01-preview' = {
  name: 'idex-pipeline'
  properties: {
    policyAssignmentId: assignment.id
    exemptionCategory: 'Mitigated'
    expiresOn: '<yyyy-MM-ddTHH:mm:ssZ>'
    displayName: 'Reviewed deployment pipeline'
    resourceSelectors: [
      {
        name: 'callers'
        selectors: [
          {
            kind: 'userPrincipalId'
            in: [ '<pipeline-object-id>' ]
          }
        ]
      }
    ]
  }
}
```

Don't let the name mislead you: `userPrincipalId` also covers service principals and managed identities. For a security
group, use `groupPrincipalId`. One list can hold up to 50 IDs.

{% include screenshot.html src="/assets/img/posts/azure-policy-identity-exemptions/exemption-selector.webp" alt="Update resource selector pane in the Azure portal, with groupPrincipalId turned on and a group object ID as the value" caption="The same selector in the portal, here for a security group" %}

The portal has these selectors too, but they are easy to miss: the text above them still talks only about locations and
resource types.

`Mitigated` means that you meet the goal of the policy in another way. For a pipeline, that is only true if someone really
reviews the changes. If nobody does, use `Waiver`.

> Use the **object ID**, not the client ID. I tried the client ID on purpose. Azure accepted it without an error or a
> warning, and the pipeline was still denied.
{: .prompt-warning }

With the right ID, the pipeline could create its public storage account. The platform engineer could too. The developer
was still denied, and the error gave no hint that an exemption existed for someone else.

{% include screenshot.html src="/assets/img/posts/azure-policy-identity-exemptions/developer-denied.webp" alt="Create a storage account in the Azure portal: validation failed with RequestDisallowedByPolicy" caption="The developer has the same role, but no exemption" %}

## The compliance view says non-compliant

This was my main question. A compliance scan looks at resources, and there is no caller at that point. So what does it do
with an exemption that depends on the caller?

I started a scan by hand and got this:

| Storage account | Compliance state | Compliance substate |
|---|---|---|
| Created by the exempt pipeline | **Non-compliant** | empty |
| Created by the exempt platform engineer | **Non-compliant** | empty |
| With a classic exemption on the resource | Exempt | Non-compliant |
| With public access disabled | Compliant | empty |

{% include screenshot.html src="/assets/img/posts/azure-policy-identity-exemptions/compliance-view.webp" alt="Policy compliance view: two accounts non-compliant, one compliant, one exempt with a non-compliant substate" caption="Only the classic exemption shows up as Exempt" %}

I did not want to rely on a manual scan only, so I also waited for the automatic evaluation. It ran that night and showed
the same states.

So an identity-based exemption lets the **request** through. It does not make the **resource** exempt. That fits a scan
that has no caller, although I did not find this written down on Microsoft Learn.

It has a practical side. Your pipeline does something you approved, and your compliance percentage still goes down. In my
lab it was 50%: the classic exemption counted on the good side, the two approved accounts did not.

If you need a clean report, you can add a classic exemption on the finished resource. But that opens the resource for every
caller again, not only for the pipeline. I would rather leave it non-compliant and explain it. The resource really does
have public access.

The logs don't help much here. The activity log showed who made the allowed change, but not that an exemption was the
reason. If you need that for an audit, write it in the description of the exemption and in the pipeline run.

## Other people can change it, but only in one direction

Next, the developer worked on the storage account that the pipeline had created:

| What the developer did | Result |
|---|---|
| Added a tag with `az storage account update --tags` | **Denied** |
| Added a tag with `az tag update` | Allowed |
| Disabled public network access | Allowed |
| Enabled it again | **Denied** |

The first two rows look like a bug, but there is a reason. `az storage account update` sends some storage properties
together with the tag, and the policy checks the request. `az tag update` only touches the tags. When I sent a request with
nothing but tags to the storage API, it was allowed too.

So a colleague who only wants to add a cost center tag can get an error about public network access.

The last two rows are more serious. The developer can break the setup with one command and can't repair it. In my lab, the
pipeline had to run again to turn public access back on. That's fine while the pipeline is still exempt, which brings me to
the end date.

## When it expires, the pipeline stops

I set the exemption to expire at 15:20:00 UTC and let the pipeline deploy the same, unchanged template again and again:

| Time (UTC) | Result |
|---|---|
| 15:17:51 | Allowed |
| 15:19:27 | Allowed |
| 15:20:00 | *The exemption expires* |
| 15:20:30 | **Denied** |

There was no grace period. The storage account was still there and nobody had changed the template, but the deployment
failed.

{% include screenshot.html src="/assets/img/posts/azure-policy-identity-exemptions/denied-after-expiry.webp" alt="Failed GitHub Actions run after the expiry: RequestDisallowedByPolicy, with an empty policyExemptionIds list" caption="Same pipeline, same template, a few minutes after the exemption expired" %}

Two things in this error make it hard to understand:

- It does not mention the expired exemption. The `policyExemptionIds` list is empty, as if there had never been one.
- My own non-compliance message said: "Disable public network access, or deploy through the reviewed pipeline." The
  reviewed pipeline was the one that got it.

The expired exemption does not disappear. The object stays as a record, but it no longer has any effect. The compliance
state did not change either: the account was non-compliant before the expiry, and it was non-compliant after it. So don't
expect the compliance view to warn you.

What I would do:

- **Watch the end dates.** I wrote about this earlier:
  [Monitoring Azure Policy Exemption Expiry at Scale](https://www.linkedin.com/pulse/monitoring-azure-policy-exemption-expiry-scale-balazs-vizi-exhlf/).
- **Mention the exemption in the non-compliance message**, for example: "If you deploy through the pipeline, check whether
  its exemption has expired."
- **Decide on the resource before the date**, not only on the exemption. Either renew it, or change the template.

This Resource Graph query lists every identity-based exemption you can read, with the next one to expire at the top:

```kusto
policyresources
| where type =~ "microsoft.authorization/policyexemptions"
| mv-expand resourceSelector = properties.resourceSelectors
| mv-expand selector = resourceSelector.selectors
| where tostring(selector.kind) in~ ("userPrincipalId", "groupPrincipalId")
| project name,
          scope = tostring(split(tolower(id), "/providers/microsoft.authorization/policyexemptions/")[0]),
          principalKind = tostring(selector.kind),
          principalsIn = selector["in"],
          principalsNotIn = selector["notIn"],
          category = tostring(properties.exemptionCategory),
          expiresOn = todatetime(properties.expiresOn)
| order by expiresOn asc
```

## Groups: removing someone takes time

A group is easier to manage than a list of IDs, but the membership travels in the sign-in token. I saw this in both
directions:

- **Added to the group:** the developer was still denied with the old token. After a new sign-in, it worked.
- **Removed from the group:** with the token from before, the developer could still deploy public storage accounts **for at
  least 36 minutes**. A new token without the group was denied.

So removing someone from the group is not an emergency stop. If it's urgent, plan for the time until the token expires.

The same goes for break-glass accounts: test the exemption with a fresh sign-in before you need it.

## Who can create an exemption?

If the pipeline can write its own exemptions, the policy no longer protects you from the pipeline. I tried that as well:

| Role of the pipeline | Can it exempt itself? |
|---|---|
| Contributor | No |
| Contributor and Resource Policy Contributor | **Yes** |

It's tempting to give Resource Policy Contributor to a pipeline that also deploys policies. Use a separate identity for that.
The same is true for AI agents: an agent that runs with an exempt identity can also get past the policy.

If a team should manage exemptions but not the policy itself, a small custom role is enough:

```json
"actions": [
  "Microsoft.Authorization/policyExemptions/read",
  "Microsoft.Authorization/policyExemptions/write",
  "Microsoft.Authorization/policyExemptions/delete",
  "Microsoft.Authorization/policyAssignments/read",
  "Microsoft.Authorization/policyAssignments/exempt/action"
]
```

With this role, the platform engineer could create an exemption, but could not change the policy assignment. Keep in mind
that people with this role can also exempt themselves.

## Exemption or a condition in the policy?

There is another way to look at the caller: `requestContext().identity` inside the policy rule. According to Microsoft
Learn, such a policy is marked `NotApplicable` in compliance scans. I have not tested this one.

| | Identity-based exemption | `requestContext().identity` |
|---|---|---|
| Works with built-in policies | Yes | No, you need a custom policy |
| Built-in end date | Yes | No |
| Resource in the compliance view | Non-compliant (in my test) | `NotApplicable` (according to Learn) |

For a temporary exception to a built-in policy, I would use the exemption. For a permanent rule about who may do something,
the condition in the policy is the better place.

## Before you use it

1. Use the object ID, and test that the exemption really works.
2. Always set an end date, and get a warning before it.
3. Tell the people who read the compliance report why the resource is non-compliant.
4. Tell the team that turning the setting off is a one-way door for them.
5. Don't give the exempt identity a role that can write exemptions.

I tested this with one built-in policy, in one resource group, at the end of December 2026. The timings are what I measured,
not promises from Microsoft. The scripts are in the
[lab repo](https://github.com/balagev/azure-policy-identity-exemption-lab), so you can check it in your own subscription.

## Sources

- [Azure Policy exemption structure](https://learn.microsoft.com/azure/governance/policy/concepts/exemption-structure)
- [Get compliance data](https://learn.microsoft.com/azure/governance/policy/how-to/get-compliance-data)
- [Use requestContext().identity in Azure Policy](https://learn.microsoft.com/azure/governance/policy/how-to/using-request-context-identity)
