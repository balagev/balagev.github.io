---
title: "Two apps, one model, no keys: what an AI gateway actually stops"
description: >-
  I put Azure API Management in front of one Azure OpenAI model and gave two apps separate token budgets. What the gateway stops,
  how to tell whose 429 you got, and what it doesn't protect.
date: 2027-01-07 09:00:00 +0100
categories: [AI Security, Azure]
tags: [azure api management, ai gateway, azure openai, managed identity, terraform, kql]
image:
  path: /assets/img/posts/apim-ai-gateway/cover-ai-gateway.webp
  alt: "Two apps, one model, no keys: the gateway stops app-a with 429 and lets app-b through to the model"
mermaid: true
---
Two apps use the same model. On Monday the bill is higher than expected, and one of the apps gets "too many requests". Which one used up the quota?

If both apps call the model directly with the same key, you can't really tell. And that key is now in two places.

So I put a gateway between them. Each app has its own token budget, and neither of them has a key to the model. The code is on GitHub: [azure-apim-ai-gateway-demo](https://github.com/balagev/azure-apim-ai-gateway-demo).

## What I built

```mermaid
flowchart LR
  A[app-a] -- own gateway key --> G[API Management]
  B[app-b] -- own gateway key --> G
  G -- managed identity --> M[Azure OpenAI model]
  G -. logs and token metrics .-> L[Log Analytics / Application Insights]
```

- The apps still have a key, but it's a gateway key. It can be revoked per app and it doesn't open the model.
- The gateway calls the model with its managed identity. Key access on the model is turned off.
- The logs live in a separate Terraform root, so I can destroy the expensive part and keep the evidence.

## The four lines that matter

```xml
<llm-token-limit counter-key="@(context.Subscription.Id)"
    tokens-per-minute="2000" token-quota="20000" token-quota-period="Daily"
    estimate-prompt-tokens="true" />
<authentication-managed-identity resource="https://cognitiveservices.azure.com" />
```

- `counter-key` decides who shares a budget. Here it's the API Management subscription, so one per app.
- Over the per-minute limit you get **429**. Over the daily quota you get **403** (from the docs, I didn't test this one). An IP filter can give you a 403 too, so check the source.
- `estimate-prompt-tokens="true"` can stop a prompt before it reaches the model.

The gateway also overwrites two things in the request: the maximum output length and the reasoning effort. An app can't ask for more than I allow.

> Reasoning models don't accept `max_tokens`. They need `max_completion_tokens`, and hidden reasoning tokens count towards it. My first version used the old field with a limit of 128, and I only noticed it when I checked the docs for a newer model.
{: .prompt-warning }

## What happened when I ran it

| Test | Result | Who answered |
|---|---|---|
| Normal, 20 requests, both apps | 14 × 200, **6 × 429** | the model |
| Wrong key | 401 | the gateway |
| Too many tokens, app-a, 20 requests | 3 × 200, 17 × 429 | the gateway |
| app-b, in the same minute | 3 × 200 | the model |
| Streaming | 200 | the model |

The budgets work. app-a was blocked from its fourth big request, and app-b didn't notice anything.

![Console table: three requests from app-a return 200, the next five return 429 from the token limit handler](/assets/img/posts/apim-ai-gateway/throttle-console.png){: width="522" height="190" }
_A shorter repeat of the token test, with 8 requests_

But look at the first row. I didn't expect any 429 there.

## Whose 429 is it?

In the normal test both apps were far below their 2,000 tokens per minute. They got 429 anyway, and it came from the model.

The reason is in the deployment. I gave it 10 units of capacity, which means 10,000 tokens per minute. It also means **10 requests per minute**, and small prompts hit that limit first. I only looked at the tokens.

![Deployment details in the Foundry portal: 10,000 tokens per minute, 10 requests per minute, model gpt-6-luna](/assets/img/posts/apim-ai-gateway/model-limits.png){: width="606" height="150" }
_Two limits on the same deployment. I had only noticed the first one_

The app sees the same number in both cases, but the fix is different: raise the app's budget, or give the model more capacity. So the policy adds a small header that says who answered, and Application Insights logs it:

```sql
AppRequests
| where TimeGenerated > ago(24h) and ResultCode == "429"
| extend Source = tostring(Properties["Response-x-demo-error-source"]),
         App = tostring(Properties["Subscription Name"])
| summarize Requests = count() by Source, App
```

Run it in the Log Analytics workspace. In the Logs view of Application Insights the same table is called `requests`, and you get "Failed to resolve table".

| Source | App | Requests |
|---|---|---|
| token-limit-process-request-handler | app-a | 18 |
| backend | app-a | 3 |
| backend | app-b | 3 |

The first one is the gateway's token limit, `backend` is the model. Without this header I would have blamed my own policy for all 24. (The 18 is one more than in the first table: a small request from app-a, seconds later, hit the same limit.)

![Log Analytics query result: 18 requests stopped by the token limit handler for app-a, 3 backend responses each for app-a and app-b](/assets/img/posts/apim-ai-gateway/429-source.png){: width="1750" height="512" }
_24 times 429, two different sources_

And who used the tokens? The gateway's metric says 2,495 for app-a and 658 for app-b. I compared it with the usage in the responses, and it was the same to the last token, streaming included.

![Column chart of total tokens per app: about 2,500 for app-a and about 650 for app-b](/assets/img/posts/apim-ai-gateway/tokens-by-app.png){: width="1712" height="682" }
_Total tokens per app, from the gateway metric_

## What it doesn't stop

- **It doesn't read the prompt.** This policy counts tokens. A credit card number is just a few more tokens. For that I used Purview DLP in [an earlier post](https://balagev.eu/posts/keeping-confidential-data-out-of-my-ai-app/).
- **It can be bypassed.** The model endpoint is still public in this demo. Anyone with the right Azure role can call it directly. (Being Owner of the subscription wasn't enough, I got a 401 because the data role was missing. But an Owner can assign that role.) Closing that needs network isolation, which I left out.
- **A token budget is not a spending cap.** Parallel requests can go over the limit for a while, and the limit works with estimates when the response is streamed.

## API Management or the new AI Gateway?

Microsoft now has a separate product called AI Gateway. The names are confusing, because API Management also has "AI gateway" features. The [comparison on Microsoft Learn](https://learn.microsoft.com/azure/ai-gateway/compare-api-management-service) says AI Gateway is the primary path for the latest AI features, and that existing AI workloads in API Management stay supported.

| You have... | I'd start with |
|---|---|
| API Management already, and your own policies | API Management |
| Only models and MCP tools to manage, starting fresh | AI Gateway |
| Business APIs and AI traffic | Both, side by side |

This is my reading of the docs. I haven't tested the new product yet.

## What didn't work the first time

I wrote the code in November, and it passed every local check. Then I deployed it in December.

**Every call returned 401.** The deployment was green, the keys were active, and the gateway still said "invalid subscription key". The key's scope ended in `/apis/chat;rev=1`. In Terraform, the ID of an API includes the revision, and I passed that ID to the subscription. With the scope set to `/apis/chat`, it worked right away.

```hcl
api_id = "${azurerm_api_management.demo.id}/apis/${azurerm_api_management_api.chat.name}"
```

**My token query counted everything several times.** The gateway sends the total and its parts as separate metrics. I added up everything with "token" in the name. Now I filter for `Total Tokens`.

**The state storage said 403 at first.** The role assignment needed a moment. Waiting was the fix.

`terraform validate` was happy with all of this. None of it shows up until you deploy.

## Sources

- [Limit LLM API token usage](https://learn.microsoft.com/azure/api-management/llm-token-limit-policy)
- [Emit token metrics](https://learn.microsoft.com/azure/api-management/llm-emit-token-metric-policy)
- [Authenticate to LLM APIs with managed identity](https://learn.microsoft.com/azure/api-management/api-management-authenticate-authorize-ai-apis)
- [ApiManagementGatewayLogs table](https://learn.microsoft.com/azure/azure-monitor/reference/tables/apimanagementgatewaylogs)
- [Reasoning models](https://learn.microsoft.com/azure/foundry/openai/how-to/reasoning)
- [AI Gateway and Azure API Management](https://learn.microsoft.com/azure/ai-gateway/compare-api-management-service)
