---
locale: en
translationKey: google-ai-ultra-openclaw-setup-guide
title: "Connect Google AI Ultra to OpenClaw: Setup, Quotas & Rules"
headline: "How to connect Google AI Ultra to OpenClaw: OAuth setup, quotas, and ToS rules"
description: "Step-by-step guide to linking a personal Google AI Ultra plan to OpenClaw via OAuth during the Dec 2026–Jan 2027 pilot, plus quota and ToS rules."
summary: "Through January 9, 2027, personal Google AI Ultra subscribers can run Gemini 4 models inside OpenClaw via official OAuth using a separate monthly allowance. Here is the exact CLI setup, eligibility checklist, and compliance boundary."
category: AI Tooling
pubDate: 2026-12-16
updatedDate: 2026-12-16
author: Mark
service: OpenClaw
tags:
  - OpenClaw
  - Google AI Ultra
  - Gemini 4
  - OAuth
  - AI Coding Agent
relatedTranslationKeys:
  - openclaw-mac-codex-install-guide
  - google-ai-plan-guide
  - codex-claude-cursor-instructions-guide
topOffer:
  title: FamilyPro offers Google AI Pro plans
  subtitle: Google AI Pro options · Transparent pricing · Post-purchase support
  buttonText: View Google AI options
  buttonLink: https://familypro.io/en/products/gemini?invite=7Dfd94eb
draft: false
---

If you already run OpenClaw on macOS and subscribe to **Google AI Ultra**, you can now call Gemini 4 models inside OpenClaw without provisioning a separate paid API key. Between December 9, 2026 and January 9, 2027, Google is running a [30-day third-party coding agent pilot](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/) that officially includes OpenClaw alongside six other partner tools.

Details below were verified on **2026-12-16**. Because this is a time-limited pilot, eligibility and quota rules may change after January 9, 2027. If you have not installed OpenClaw yet, start with our [OpenClaw on macOS installation guide](/en/blog/openclaw-mac-codex-install-guide/).

## 1. Check eligibility and quota separation first

Confirm your account qualifies before authenticating:

| Requirement | Pilot rule (checked 2026-12-16) |
| --- | --- |
| Eligible plans | **Personal Google AI Ultra** only (individual subscribers or paying family plan managers on personal `@gmail.com` accounts) |
| Excluded plans | Google AI Plus, Google AI Pro, invited family group members, Workspace, Education, and Ultra for Business |
| Models included | Gemini 4 models (Carbon, Neon, Hydrogen) and Gemini 3.5 Flash-Lite |
| Quota bucket | Uses a **separate monthly pooled allowance** for third-party coding agents; **does not** consume Google Antigravity, Gemini app, or Google AI Studio core limits |
| Client version | Requires **OpenClaw `v2026.12.6+`** (updating to the latest release is recommended) |

For full US plan pricing and feature comparisons across Plus, Pro, and both Ultra tiers, see our [Google AI plans guide](/en/blog/google-ai-plan-guide/).

## 2. Connect Google AI Ultra via official OAuth

First check your local OpenClaw version and environment health:

```bash
openclaw --version
openclaw doctor
```

Once you are on `v2026.12.6+`, start the Google provider login from your terminal:

```bash
openclaw models auth login --provider google
```

Alternatively, use the dashboard path: **Models → Add a provider → Google → Sign in with Google (AI Ultra)**. In your system browser:

1. Select the personal `@gmail.com` account tied to your active **Google AI Ultra** subscription.
2. Verify that the OAuth consent screen explicitly displays **OpenClaw**'s official name and icon before clicking **Connect**.
3. Back in your terminal, verify that Google models are registered and reachable:

```bash
openclaw models status
openclaw models list --provider google
```

## 3. Two compliance and privacy rules not to cross

1. **Never reuse Antigravity tokens or unofficial proxies**: Only authenticate through OpenClaw's built-in `Sign in with Google (AI Ultra)` flow. Extracting Antigravity tokens, session cookies, or routing through unofficial proxy plugins violates Google's Terms of Service and risks account suspension.
2. **Treat the pilot as non-confidential**: Requests made under the pilot follow Google's unpaid/pilot API data terms, meaning prompts and code snippets may be logged to improve Google models. Keep proprietary client code, production secrets, and regulated repositories off the pilot lane.

## References

- [Google Blog: Try your Google AI Ultra plan in eligible coding agents](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)
- [OpenClaw Install Documentation](https://docs.openclaw.ai/install)
- [OpenClaw Models Documentation](https://docs.openclaw.ai/concepts/models)
- [Google One: Google AI Plans](https://one.google.com/about/google-ai-plans/?gl=US&hl=en)
