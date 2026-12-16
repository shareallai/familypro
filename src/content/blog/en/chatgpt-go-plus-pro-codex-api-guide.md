---
locale: en
translationKey: chatgpt-go-plus-pro-codex-api-guide
title: "ChatGPT Go vs Plus vs Pro: Codex and API Billing Explained"
headline: "ChatGPT Go, Plus and Pro: Codex limits, Pro API credits and billing explained"
description: "Compare ChatGPT Go, Plus and Pro tiers, GPT-6.3 Astra, 6.2 Sol, Luna, Codex limits and Pro monthly API credits. Checked Dec 16, 2026."
summary: "Match Go, Plus, or Pro to how you actually work across Chat, Work/Codex, and the OpenAI API—including Pro Ultrafast tiers, current GPT-6 models, and monthly Pro API credit rules."
category: AI Subscription Comparisons
pubDate: 2026-03-31
updatedDate: 2026-12-16
author: Mark
service: General
tags:
  - ChatGPT Go
  - ChatGPT Plus
  - ChatGPT Pro
  - Codex
  - OpenAI API
  - GPT-6.3 Astra
  - AI subscription
relatedTranslationKeys:
  - gpt-6-3-astra-gpt-6-2-sol-guide
  - google-ai-plan-guide
  - grok-plan-guide
  - codex-claude-cursor-instructions-guide
topOffer:
  title: familypro ChatGPT plans from USD 5.5
  subtitle: Better pricing · Faster activation · Post-purchase support
  buttonText: Get started on familypro
  buttonLink: https://familypro.io/en/products/chatgpt?invite=7Dfd94eb
draft: false
---

Choosing between ChatGPT Go, Plus, and Pro starts with where your work actually happens: everyday Chat, agentic coding and document work in Work/Codex, or building against the OpenAI API. Each path carries different model access, rate limits, and billing rules.

Plan tiers, model access, and API prices below were checked on **2026-12-16**. USD figures are **for reference only**; your checkout page, regional taxes, and invoice determine the final charge. Availability can still vary by client version, staged rollout, and workspace settings.

## 1. Go, Plus, and Pro: prices and how the three Pro tiers differ

The [official Work/Codex pricing page](https://learn.chatgpt.com/docs/pricing) lists the following personal plans. Recommendations on the right are starting points, not guaranteed task counts.

| Plan | Reference monthly price (USD) | Best fit |
| --- | --- | --- |
| Free | $0 | Light everyday use to test whether free limits are enough |
| Go | $8 | Tighter budgets needing higher chat limits than Free plus light Codex access |
| Plus | $20 | Everyday productivity across Work, Codex, and current GPT-6 flagship models |
| Pro 100 | $100 | Heavy agent workflows with higher shared weekly allowance (no 5-hour Work/Codex cap); no Ultrafast |
| Pro 200 | $200 | Larger weekly allowance plus Ultrafast on GPT-6.2 Sol (Work and Codex) |
| Pro 500 | $500 | Maximum weekly allowance plus Ultrafast across a broader set of flagship models |

The three Pro tiers differ by more than raw volume. **Pro 100 does not include Ultrafast**, and buying extra ChatGPT credits will not unlock it. **Pro 200** unlocks Ultrafast for GPT-6.2 Sol in Work and Codex, while **Pro 500** extends Ultrafast to additional models (including GPT-6.2 Sol, GPT-6.2 Astra, GPT-6 Astra, and GPT-6.1 Sol; GPT-6.3 Astra uses Fast mode rather than Ultrafast). Keep in mind that Ultrafast draws down weekly allowance at a higher multiplier—ranging from 3× to 8× depending on the model—so speed directly trades off against total volume.

If you only care about standard chat conversations, inspect the Chat model picker inside your account rather than assuming Work/Codex model access maps 1:1 to ordinary Chat.

## 2. Current model lineup: GPT-6.3 Astra, 6.2 Sol, 6.1 Terra and Luna

Following OpenAI's November–December 2026 releases, the [current model documentation](https://learn.chatgpt.com/docs/models) centers on four GPT-6 tiers rather than the older GPT-6.1 Sol or initial GPT-6 Astra baseline:

| Model | Suitable tasks | Practical starting point |
| --- | --- | --- |
| GPT-6.3 Astra | Heavy reasoning, large refactors, research, native audio/video, and long autonomous runs | Use when task difficulty or Persistent Mode justifies higher allowance spend |
| GPT-6.2 Sol | Everyday coding, bug fixes, documents, and routine multi-step agents | Default workhorse for Plus and Pro before escalating to Astra |
| GPT-6.1 Terra | Visual reasoning, dashboards, drawings, and structured UI/browser automation | Strong fit for vision-heavy API pipelines at half of Sol's token price |
| GPT-6 Luna | Summaries, extraction, classification, and focused edits | Start here for clear, repetitive, or budget-sensitive tasks |

On ChatGPT plans, Free and Go remain centered on **GPT-6 Luna**, whereas Plus, Pro, Business, and Enterprise unlock **GPT-6.3 Astra** and **GPT-6.2 Sol** across Work and Codex—with OpenAI granting Plus/Pro/Business roughly **3×** the GPT-6.3 Astra allowance compared with GPT-6.2 Astra. For a deeper look at benchmarks, native audio/video, and API routing across these four models, see our [GPT-6.3 Astra vs GPT-6.2 Sol guide](/en/blog/gpt-6-3-astra-gpt-6-2-sol-guide/).

## 3. Codex access and how shared usage limits work

Codex—OpenAI's coding agent that reads, edits, and runs code—is now listed across Free, Go, Plus, and Pro, though surfaces and models differ. Free and Go stay focused on GPT-6 Luna on eligible surfaces, while Plus and Pro open full access across web, desktop, CLI, and IDE extensions with GPT-6.2 Sol and GPT-6.3 Astra.

Work and Codex draw from the same shared allowance. Model tier, context size, reasoning effort (`low` through `max`), tool calls, and **Persistent Mode** on GPT-6.3 Astra (which can run autonomously for up to 24 hours) all affect consumption, so a single prompt is never a fixed unit of cost.

Use your account's Usage page to track remaining weekly allowance and reset timing. When Plus or Pro hits a cap, you can purchase ChatGPT credits to keep going—those credits stay inside ChatGPT/Work/Codex and remain separate from your OpenAI API platform balance.

## 4. Separate API billing, Pro monthly API credits and current rates

Calling models with an API key in your app, script, or backend still runs on OpenAI API billing. Codex authenticated with your ChatGPT account uses your subscription allowance; Codex authenticated with an API key bills your API account.

One major change since late 2026: eligible **ChatGPT Pro and Business subscribers** can now claim **monthly OpenAI API credits**:

- **Matching monthly grants on Pro**: Pro 100 receives `$100/month`, Pro 200 receives `$200/month`, and Pro 500 receives `$500/month` (Business pools paid seats up to `$500/workspace/month`). **Plus and Go do not include monthly API credit grants.**
- **Manual claim and eligibility**: Your paid subscription must be at least **7 days old**, the same email must own both the ChatGPT subscription and target API organization, and you must claim and link the grant from ChatGPT billing settings. The first grant is prorated for the remainder of that billing cycle.
- **Expiration and exclusions**: Unused monthly credits expire at the end of each billing cycle and do not roll over. They cover standard API endpoints (Responses, Agents, Realtime, Images, and more), **but exclude Codex via API keys** and do not expand your personal ChatGPT usage allowance.

Below are **Standard short-context API prices (up to 272K input tokens) checked on 2026-12-16**, in USD per million tokens, for reference only:

| API model ID | Input | Cached input | 30-min cache write | Output |
| --- | ---: | ---: | ---: | ---: |
| `gpt-6.3-astra` | $8.00 | $0.40 | $10.00 | $40.00 |
| `gpt-6.2-sol` | $2.00 | $0.10 | $2.50 | $10.00 |
| `gpt-6.1-terra` | $1.00 | $0.05 | $1.25 | $5.00 |
| `gpt-6-luna` | $0.10 | $0.01 | $0.125 | $0.50 |

At these rates, one million uncached input tokens plus 200,000 output tokens costs **$4** on `gpt-6.2-sol` and **$16** on `gpt-6.3-astra` before cache writes or tool charges. Exceeding 272K input tokens shifts the entire request to long-context pricing (2× input/cache, 1.5× output). Fast mode runs at 2× Standard, Batch at 50%, and Responses API background completion windows discount eligible jobs by 30% (2-hour) or 40% (8-hour). Budget with the [current API pricing page](https://developers.openai.com/api/docs/pricing) rather than this table alone.

## 5. Can a third-party app use your Plus or Pro allowance?

Yes, when the app supports it and your account qualifies. [Sign in with ChatGPT](https://learn.chatgpt.com/docs/sign-in-with-chatgpt) lets eligible Plus and Pro users authorize supported apps to draw from existing Work/Codex usage. **Signing in and granting plan usage are separate permissions**—seeing a ChatGPT login button does not mean your subscription pays for API calls.

This adds no extra quota, does not issue a general-purpose API key, and does not waive any separate fees the third-party app charges. If you are building your own integration, verify whether this flow is supported; standard integrations still require API-key billing.

## 6. Match the plan to how you actually work

Start with Free or Go if your usage is light. If you regularly rely on Work, Codex, GPT-6.2 Sol, and GPT-6.3 Astra, **Plus ($20/month)** remains the most practical personal starting point. Move to Pro 100, 200, or 500 only when weekly caps consistently block your work, when you genuinely need Ultrafast on Pro 200/500, or when steady monthly API spend lets you actually use the matching Pro API credit grant.

If you buy through a third-party provider, confirm the exact plan tier, account ownership, Codex availability, and whether API credit linking is possible. A lower headline price never guarantees official Pro perks or full model access.

## References

- [ChatGPT Work and Codex pricing](https://learn.chatgpt.com/docs/pricing)
- [Models and availability in Work and Codex](https://learn.chatgpt.com/docs/models)
- [GPT-6.3 Astra API model](https://developers.openai.com/api/docs/models/gpt-6.3-astra)
- [GPT-6.2 Sol API model](https://developers.openai.com/api/docs/models/gpt-6.2-sol)
- [GPT-6.1 Terra API model](https://developers.openai.com/api/docs/models/gpt-6.1-terra)
- [GPT-6 Luna API model](https://developers.openai.com/api/docs/models/gpt-6-luna)
- [OpenAI API pricing](https://developers.openai.com/api/docs/pricing)
- [Sign in with ChatGPT](https://learn.chatgpt.com/docs/sign-in-with-chatgpt)
