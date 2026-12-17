---
locale: en
translationKey: grok-build-commands-beginner-guide
title: "Grok Build Commands Guide: Install, Plan Mode & First Code Edit"
headline: "Grok Build beginner guide: essential commands and your first code edit"
description: "Beginner-friendly Grok Build CLI and TUI guide: install, login, inspect project rules, use /plan, manage context and permissions safely."
summary: "Walk through one scoped code change with Grok Build—covering installation, authentication, project inspection, Plan mode, daily slash commands, permissions, and troubleshooting."
category: AI Dev Tools
pubDate: 2026-12-16
updatedDate: 2026-12-16
author: Mark
service: Grok
tags:
  - Grok Build
  - xAI
  - AI Coding Agent
  - CLI
  - Beginner Guide
relatedTranslationKeys:
  - grok-build-guide
  - grok-plan-guide
  - codex-claude-cursor-instructions-guide
  - codex-cursor-claude-code-local-dev-tools-guide
draft: false
---

Open a terminal inside your repository, run `grok`, and **Grok Build** launches directly against your codebase. Unlike copy-pasting snippets into a chat window, it can read your project, propose a plan, edit files, and run tests—within whatever permission boundaries you set.

The fastest way to learn Grok Build is not memorizing every command upfront. Pick one small, verifiable change—fixing an error message or adding a unit test—inspect your project rules, review a plan, verify the diff, and run tests. Commands like `/plan`, `/context`, and `/resume` make immediate sense once you use them in a real loop.

Commands and behavior below were checked against xAI documentation on **2026-10-15**. For subscription tiers, model pricing, and usage pools, see the [Grok Build overview guide](../grok-build-guide/).

## 1. How Grok Build runs in practice

Grok Build is a terminal-native coding agent with three entry modes:

- **Interactive TUI (`grok`)**: full-screen terminal interface for day-to-day coding collaboration.
- **Headless CLI (`grok -p "..."`)**: single-shot non-interactive execution for scripts and CI checks.
- **ACP agent (`grok agent stdio`)**: Agent Client Protocol mode for embedding Grok Build inside external tools.

Start with the interactive TUI. Run `grok models` in your shell to see which models your account can access, and switch models inside the TUI with `/model <name>`. If local options differ from this guide, treat `grok --help` and TUI `/help` as authoritative.

## 2. Install, authenticate, and inspect your repo

### 2.1 Installation and version check

macOS, Linux, and WSL:

```bash
curl -fsSL https://x.ai/cli/install.sh | bash
```

Windows PowerShell:

```powershell
irm https://x.ai/cli/install.ps1 | iex
```

Verify the binary and check for updates:

```bash
grok version
grok --help
grok update --check
```

### 2.2 Sign-in options

For interactive local use:

```bash
grok login
```

On SSH, containers, or headless servers without a browser:

```bash
grok login --device-auth
```

For scripts and CI pipelines, authenticate with an environment variable rather than committing keys to Git:

```bash
export XAI_API_KEY="xai-..."
grok -p "Explain this project"
```

### 2.3 Inspect before launching

Always `cd` into the target repository first:

```bash
cd path/to/your-project
grok inspect
grok
```

`grok inspect` prints every config file, `AGENTS.md`, Skill, Plugin, Hook, and MCP server discovered from your current working directory—catching wrong directories or missing rules before you spend tokens.

## 3. Three command styles at a glance

| Style | Where you run it | Examples | Purpose |
| --- | --- | --- | --- |
| CLI subcommands | Normal shell | `grok login`, `grok inspect`, `grok models` | Auth, inspection, model/session management |
| Startup flags | When launching `grok` | `grok -p "..."`, `grok --cwd app` | Control working directory, mode, and output |
| TUI slash commands | Inside Grok Build | `/plan`, `/context`, `/resume`, `/model` | Control the active interactive session |

## 4. Completing your first code change

### 4.1 Read first, edit second

Start with a read-only orientation prompt:

```text
Read AGENTS.md, README, and package.json. Summarize the project structure, test/build commands, and repo constraints. Do not edit any files yet.
```

Reference specific files directly with `@`:

```text
@src/components/Search.tsx Explain how search state resets without modifying any code.
```

### 4.2 Use Plan mode for multi-file or risky edits

```text
/plan Fix the issue where clearing the search input keeps stale results, and add a regression test
```

`/plan [description]` explores the repo and drafts an editable plan (reopen anytime with `/view-plan`). Note that Plan mode restricts edit tools, not necessarily shell commands—continue reviewing tool approval prompts carefully.

Check four things before approving a plan: target files, preserved interfaces, exact test/build commands, and rollback/scoping strategy if tests fail.

### 4.3 Verify the diff before accepting

```text
Execute the approved plan. Do not touch unrelated files. Run the relevant tests and report results plus any remaining risks.
```

Finish with a read-only diff review:

```text
Inspect the current git diff for unrelated edits, debug logs, secrets, or generated artifacts. Report findings only; do not edit files.
```

## 5. Daily commands worth keeping handy

### 5.1 Session management

| Command | When to use |
| --- | --- |
| `/new` | Start a fresh, unrelated task |
| `/resume` | Resume a previous session |
| `/sessions` | Switch, rename, or close active sessions |
| `/rename <title>` | Give the current session a memorable name |
| `/fork` | Branch an alternative exploration path |
| `/rewind` | Step back to an earlier turn |
| `/export` | Export the transcript to a file or clipboard |

### 5.2 Context and models

| Command | When to use |
| --- | --- |
| `/context` | Inspect current context window usage |
| `/compact [notes]` | Compress history while preserving explicit constraints |
| `/model <name>` | Switch models inside the TUI |
| `grok models` | List available models from your shell |

Use `/compact` when continuing the same long task; use `/new` when switching topics.

### 5.3 Extensions and diagnostics

| Command | Purpose |
| --- | --- |
| `/skills` | Open the Skills tab |
| `/plugins` | Open the Plugins tab |
| `/mcps` | Open the MCP servers tab |
| `/hooks` | Open the Hooks tab |
| `grok mcp doctor [name]` | Diagnose MCP server connection failures from the shell |

## 6. Key concepts as your usage grows

### 6.1 Plan mode vs permission modes

Plan mode controls *whether a plan is drafted first*; permission modes control *whether tool calls require approval*:

- **Ask** (default): prompts for approval on actions not explicitly allowed.
- **Auto**: auto-approves low-risk tools while still asking on high-risk actions.
- **Always-approve** (`grok --always-approve`): skips routine prompts (deny rules and hooks can still block). Avoid enabling this casually in untrusted repositories.

Permissions and sandboxing are separate layers—use explicit `--allow` and `--deny` rules (`deny` wins on conflict) instead of blanket approvals.

### 6.2 Config scopes, AGENTS.md, and extensions

User preferences belong in `~/.grok/config.toml`; repo-level MCP, plugin, and permission rules belong in `.grok/config.toml`. Keep durable repo rules (build commands, forbidden paths, style standards) in version-controlled `AGENTS.md` rather than relying on cross-session Memory.

### 6.3 Read-only headless automation first

Before letting scripts edit files, start with read-only headless commands and `--no-auto-update` for predictable CI output:

```bash
grok --no-auto-update \
  -p "Review the current diff and return only actionable findings" \
  --output-format json
```

For longer verifiable objectives, Grok Build also supports `/goal <objective>`, saved workflows (`/create-workflow`, `/workflow <name>`, `/workflows`), periodic checks (`/loop`), and background task tracking (`/tasks`).

## 7. Quick troubleshooting checklist

- **`grok` not found**: open a fresh shell and verify the installer's target directory is in `PATH`.
- **No browser in remote shell**: use `grok login --device-auth`, or `XAI_API_KEY` for unattended scripts.
- **Project rules ignored**: `cd` into the repository root and run `grok inspect` to verify which `AGENTS.md` and `.grok/config.toml` loaded.
- **Command or model mismatch**: check `grok version`, `grok update --check`, `grok --help`, and `/help`.
- **Repetitive or drifting replies**: check `/context`, then run `/compact` (same task) or `/new` (new task).

## References

- [Grok Build: Overview and quickstart](https://docs.x.ai/build/overview)
- [Grok Build CLI Reference](https://docs.x.ai/build/cli/reference)
- [Modes and Commands](https://docs.x.ai/build/modes-and-commands)
- [Plan Mode](https://docs.x.ai/build/features/plan-mode)
- [Permissions](https://docs.x.ai/build/features/permissions)
- [Headless & Scripting](https://docs.x.ai/build/cli/headless-scripting)
- [Settings and config scopes](https://docs.x.ai/build/settings)
- [Skills, Plugins and Marketplaces](https://docs.x.ai/build/features/skills-plugins-marketplaces)
- [MCP Servers](https://docs.x.ai/build/features/mcp-servers)
- [xAI API and Fast pricing](https://docs.x.ai/developers/pricing)
