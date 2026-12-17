---
locale: en
translationKey: chatgpt-dot-guide
title: "What Is ChatGPT Dot? Plans, Cloud Execution & Credit Limits"
headline: "What is ChatGPT Dot, how does it run, and whose quota does it use?"
description: "Learn how ChatGPT Dot differs from standard chat, which plans qualify, how cloud tasks use Work/Codex quotas, and current GPT-6.3 credit rates."
summary: "ChatGPT Dot tracks ongoing responsibilities between chats and delegates execution to Work or Codex. Eligibility depends on your plan, region, and rollout, while usage billing separates chatting with your dot from the tasks it runs."
category: AI Tooling
pubDate: 2026-12-16
updatedDate: 2026-12-16
author: Mark
service: General
tags:
  - ChatGPT
  - ChatGPT Dot
  - Codex
  - ChatGPT Work
  - AI Agent
relatedTranslationKeys:
  - chatgpt-go-plus-pro-codex-api-guide
  - gpt-6-3-astra-gpt-6-2-sol-guide
draft: false
---

If you want ChatGPT to monitor an ongoing project, notice changes, and follow up without you re-prompting every time, **ChatGPT Dot** (written as **dots** or **your dot** in OpenAI docs) is built for that workflow.

One boundary matters before you turn it on: **chatting with your dot does not count against your ChatGPT usage limits, but any Work or Codex tasks it launches or manages still draw from those product quotas.** "Free chat" does not mean unlimited background execution, as explained in [OpenAI's Dot overview](https://learn.chatgpt.com/docs/dots).

Plan eligibility, features, and credit rates below were checked on **2026-12-16** and are **for reference only**; your account's usage dashboard and workspace terms govern actual limits.

## 1. How ChatGPT Dot differs from standard ChatGPT

Standard chat is a single Q&A session. Dot is a persistent agent layer—originally backed by GPT-6 Astra and now aligned with OpenAI's December 2026 flagship **GPT-6.3 Astra**—designed to hold ongoing responsibilities rather than answer one prompt at a time.

| Mode | Best handed to it |
| --- | --- |
| Standard ChatGPT chat | Answering questions, brainstorming, editing text |
| ChatGPT Work | One-off research, analysis, or document creation tasks |
| Codex | Writing, debugging, testing, and reviewing code |
| Dot | Tracking an ongoing responsibility, coordinating follow-up tasks, and pinging you when a decision is needed |

Per [OpenAI's product overview](https://learn.chatgpt.com/docs/dots), "summarize today's feedback" is a single task; "monitor launch feedback for two weeks, investigate blockers, and alert me when a decision is needed" is a Dot responsibility.

## 2. Which plans can use ChatGPT Dot

Based on [OpenAI's eligibility documentation](https://learn.chatgpt.com/docs/dots):

| Plan | Availability |
| --- | --- |
| Pro 100, Pro 200, Pro 500 | Rolling out to users 18+ outside the EEA, UK, and Switzerland |
| Business Premium | Global gradual rollout |
| Enterprise | Global gradual rollout; off by default until enabled by a workspace admin |

Free and Go are not included. Plus access is rolling out gradually across eligible accounts, so having Work or Codex on Plus does not guarantee immediate Dot visibility. Confirm whether the entry point appears in your account before upgrading solely for Dot.

## 3. How Dot works: memory, cloud computer, and permissions

### 3.1 Continuity and scheduled follow-ups

Once you assign a goal, source material, and rules, your dot can pause, wake up when needed, or spin up background sub-tasks. For strict time-based checks, explicitly specify the schedule, timezone, and notification conditions and have it confirm the saved schedule ([Tasks and memory](https://learn.chatgpt.com/docs/dots/tasks-and-memory)).

Continuity relies on conversation context, relevant ChatGPT memory, and the dot's own working notes. Changing general ChatGPT memory settings does not automatically erase notes the dot has already saved.

### 3.2 Cloud computer first, local machine only when linked

Your dot runs in its own cloud computer and browser, so research and file workflows continue even when your laptop is shut down. If a task requires local files or desktop apps, you must explicitly link your computer and keep it online with the ChatGPT app open ([Computers and apps](https://learn.chatgpt.com/docs/dots/computers-and-apps)).

Its cloud browser maintains an isolated login session rather than inheriting your personal browser cookies. It can also create or resume Work and Codex tasks, passing only the context needed for that task.

### 3.3 Explicit app permissions and approval gates

Connecting one app (such as Slack) does not grant access to email, local files, or other tools. Potentially impactful actions—such as sending external replies or modifying accounts—go through automated permission checks that determine whether your dot can proceed, must ask for approval, or requires you to take over. You can inspect every step in Activity ([Control your dot](https://learn.chatgpt.com/docs/dots/controls)).

## 4. How Dot affects Codex and ChatGPT usage quotas

### 4.1 Separate chatting from delegated tasks

| Activity | Quota bucket |
| --- | --- |
| Chatting with your dot | Excluded from ChatGPT usage limits |
| Work tasks started/managed by Dot | Counts toward Work usage limits |
| Codex tasks started/managed by Dot | Counts toward Codex usage limits |
| Dot's deeper background work | Uses included plan allowance; check your account dashboard |

Remember that **Work and Codex share one usage pool** ([official pricing and usage docs](https://learn.chatgpt.com/docs/pricing)). Even when your dot delegates a non-coding research job to Work, that spend still reduces the shared pool available for Codex.

### 4.2 Credit metering is token-based, not message-based

A short prompt like "fix this regression" can trigger file reads, tool calls, edits, and test runs. For credit-metered tasks billed at standard token rates:

```text
credits = uncached_input_tokens / 1,000,000 × input_rate
        + cached_input_tokens / 1,000,000 × cached_input_rate
        + output_tokens / 1,000,000 × output_rate
```

As of **2026-12-16**, following the 20% price drop on **GPT-6.3 Astra**, Standard credit rates sit at **200 credits / 1M input tokens** and **1,000 credits / 1M output tokens** (down from 250 / 1,250 on the initial GPT-6 Astra, with discounted cached input rates). A task using 10,000 uncached input tokens and 2,000 output tokens costs `0.01 × 200 + 0.002 × 1,000 = 4 credits` ([official credit rates](https://learn.chatgpt.com/docs/pricing)). Always check your account's usage dashboard for remaining allowance and reset times.

## 5. How to hand off your first task cleanly

Once enabled, create your dot from the latest ChatGPT mobile app, desktop app, or desktop browser (mobile web does not support creation; [Getting started](https://learn.chatgpt.com/docs/dots/getting-started)).

Start with one tightly scoped responsibility rather than your entire backlog:

> Over the next two weeks, track this launch checklist using the linked spec and feedback channel. Investigate issues that could delay release and summarize evidence, but only notify me if dates slip or a decision is needed. Before opening any Codex task that edits code, show me the scope for approval; draft external replies instead of sending them. Confirm the daily check time, timezone, and end date.

Review the first cycle in Activity and check your usage dashboard before widening permissions.

## References

- [OpenAI: Meet dots](https://learn.chatgpt.com/docs/dots)
- [OpenAI: Tasks and memory](https://learn.chatgpt.com/docs/dots/tasks-and-memory)
- [OpenAI: Computers and apps](https://learn.chatgpt.com/docs/dots/computers-and-apps)
- [OpenAI: Control your dot](https://learn.chatgpt.com/docs/dots/controls)
- [OpenAI: Get started with your dot](https://learn.chatgpt.com/docs/dots/getting-started)
- [OpenAI: ChatGPT Work and Codex pricing](https://learn.chatgpt.com/docs/pricing)
