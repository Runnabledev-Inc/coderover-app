# CodeRover

<!-- TODO: replace with logo or hero image -->
<p align="center"><img src="assets/logo.png" alt="CodeRover" width="128"></p>

<h3 align="center">A local-first coding agent and AI code reviewer, on your machine and on your model.</h3>

<p align="center">
  <a href="https://github.com/Runnabledev-Inc/coderover-app/releases/latest"><b>Download</b></a> ·
  <a href="https://coderover.dev/docs"><b>Documentation</b></a> ·
  <a href="CHANGELOG.md"><b>Changelog</b></a> ·
  <a href="https://github.com/Runnabledev-Inc/coderover-app/issues"><b>Report an issue</b></a>
</p>

<p align="center">
  <a href="https://github.com/Runnabledev-Inc/coderover-app/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Runnabledev-Inc/coderover-app?include_prereleases&cacheSeconds=300"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-blue">
  <a href="https://github.com/Runnabledev-Inc/coderover-app/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/Runnabledev-Inc/coderover-app/total"></a>
</p>

<p align="center">Free to download · Bring your own model · No CodeRover account required</p>

<p align="center"><img src="assets/demo.gif" alt="CodeRover agent exploring a project and explaining how it works" width="900"></p>

## Why CodeRover

Most coding agents lock you into an editor, a subscription, and a hosted backend. CodeRover is a native desktop app that works differently:

- **Local-first.** Your code, the agent's commands, and the repository index stay on your machine. The only thing that leaves is the prompt to the model you chose.
- **Bring your own model — any model.** Anthropic, OpenAI, Azure, any OpenAI-compatible endpoint, Ollama/LM Studio for fully local inference, or your existing GitHub Copilot subscription. Per-turn auto-routing picks the right model for the job.
- **A real code review pipeline, not a prompt.** Diff-anchored findings at three depths, a self-critique verification pass, call-graph context, false-positive suppression, and a draft-first GitHub PR review workflow.
- **Parallel agents on isolated worktrees.** Delegate one focused subtask, or fan out up to five independent agents on separate git worktrees and merge what you like.
- **An agent you control.** Read-only modes, per-command approvals, shell allow/deny rules, and checkpoints that let you rewind file changes.

## See it in action

<p align="center"><img src="assets/screenshot-agent.png" alt="Coding agent chat with a delegated sub-agent and the live repository diff" width="900"></p>

Describe a task, watch the agent work, inspect every command and edit.

CodeRover indexes your workspace with full-text search, a symbol graph, and KNN semantic search (with a bundled offline embedding model), so the agent navigates your codebase instead of guessing at it. It reads files and images, edits across files, runs your project's commands in persistent shells, and verifies edits against your toolchain — all streamed live, steerable, and cancellable at any point.

- **Chat modes**: **Agent** (full tools), **Ask** (read-only Q&A), **Plan** (investigate first, approve a plan before code), **Research** (web research with citations).
- **Git built in**: inspect status/diff/history, branch and commit, create PRs — remote-touching actions always ask first.
- **Checkpoints**: per-turn snapshots of every file change, reviewable as diffs and restorable.

## Code review that goes deeper than the diff

<p align="center"><img src="assets/screenshot-review.png" alt="AI code review findings with flagged code and a suggested fix" width="900"></p>

Point CodeRover at your working tree, a branch, two refs, or a GitHub pull request:

| Depth | What happens |
| --- | --- |
| **Lite** | Quick sanity check of changed lines with bounded surrounding context |
| **Medium** | Symbol context, a review walkthrough, and per-file summaries |
| **Full** | Caller/usage context for changed contracts plus a cross-file consistency pass |

Every finding is anchored to changed lines — off-diff noise is dropped. A second self-critique pass validates each candidate finding, deterministic dedup removes repeats, and previously dismissed issues are suppressed with local embeddings so you stop seeing the same false positives. Accept a finding and apply its suggested fix directly, then verify it against your toolchain.

<!-- TODO: screenshot — GitHub PR review inbox -->
<!-- <img src="assets/screenshot-pr-inbox.png" alt="GitHub PR review" width="900"> -->

On GitHub, sign in with device authorization, browse your PR inbox, and review a pull request in an isolated local checkout: draft inline comments on diff lines, edit the review summary, then submit as comment / approve / request changes. AI findings are drafted for you — nothing is posted automatically.

## Your models, your call

<p align="center"><img src="assets/screenshot-providers.png" alt="AI provider settings with GitHub Copilot models" width="720"></p>

| Provider | Notes |
| --- | --- |
| Anthropic | API key |
| OpenAI | API key, reasoning effort controls |
| Azure OpenAI / OpenAI-compatible | Any compatible endpoint |
| GitHub Copilot | Sign in with your existing subscription; model catalog sync and Fusion auto-routing |
| Ollama, LM Studio, vLLM, LocalAI | Fully local inference — nothing leaves your machine |

Multiple provider groups can be configured at once, and the auto router can pick a model per turn by cost and capability tier.

## Beyond the chat

- **MCP support** — connect any MCP server (stdio, SSE, HTTP) including remote OAuth providers; catalog browsing and per-tool trust controls.
- **Headless browser** — the agent can navigate pages, click, type, screenshot, and read the console; screenshots go back to the model.

<p align="center"><img src="assets/screenshot-mcp.png" alt="MCP server settings" width="900"></p>

## Make it yours

CodeRover reads the conventions your project already has, plus its own:

- `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, path-scoped `*.instructions.md`
- Custom agents (`*.agent.md`), reusable slash commands (`*.prompt.md`), `SKILL.md` skill packages
- Lifecycle hooks (`hooks.json`), persistent per-project memory, `.coderover/environment.yaml` for setup and named run commands
- Built-in slash commands: `/help`, `/compact`, `/clear`, `/init`, `/memory`

## Get started

1. [Download the latest release](https://github.com/Runnabledev-Inc/coderover-app/releases/latest).
2. Add a provider in **Settings → AI Providers** — or sign in with GitHub Copilot.
3. Attach a project folder and describe a task, or switch to **Ask** mode and have it explain unfamiliar code.
4. Watch the tool activity, inspect the diff, and rewind with checkpoints if needed.

A good first task:

> Trace how this project handles errors. Identify one concrete improvement, implement it, run the relevant existing test, and show me the diff and command output.

Full walkthroughs live in the [documentation](https://coderover.dev/docs).

## Downloads

| Platform | Installer |
| --- | --- |
| Windows 10/11 (x64) | `CodeRover_<version>_x64-setup.exe` |
| macOS 11+ (Apple Silicon) | `CodeRover_<version>_aarch64.dmg` |
| Debian/Ubuntu (x64) | `CodeRover_<version>_amd64.deb` |

Intel Macs are not currently supported. Installers are ~700 MB (bundled runtime included). Windows and macOS update automatically; Linux updates via a fresh `.deb`.

<details>
<summary><b>Verify your download &amp; installer warnings</b></summary>

Releases may include `SHA256SUMS.txt`:

```powershell
Get-FileHash .\CodeRover_<version>_x64-setup.exe -Algorithm SHA256
```

```bash
shasum -a 256 CodeRover_<version>_aarch64.dmg
sha256sum CodeRover_<version>_amd64.deb
```

Windows may show a SmartScreen publisher warning; current macOS builds are unsigned, so Gatekeeper may require a first-launch override. A checksum verifies file integrity — download only from the official release page.

</details>

## Privacy and safety

- Application and command execution happen on your machine.
- A provider call sends prompts and relevant context (source, tool output, attachments, review diffs) to the model endpoint you selected. With a local model, nothing leaves your machine.
- GitHub sign-in uses OAuth device flow; tokens live in your OS credential store (DPAPI / Keychain / Secret Service), never in app storage.
- Local secrets are injected into process environments; tool output is best-effort redacted.
- Shell commands run with host-process authority inside configurable approval rules — read-only modes, per-command prompts, and allow/deny lists are available.
- AI findings can be wrong; review before acting. Approval controls are application-level safeguards, not OS isolation.

## About this repository

This repository is the public download, release, and feedback hub for the CodeRover desktop app — it does not contain the application source code. CodeRover is proprietary software; Runnable, Inc. reserves all rights.

- [Latest release](https://github.com/Runnabledev-Inc/coderover-app/releases/latest) · [Changelog](CHANGELOG.md) · [License](LICENSE) · [Security policy](SECURITY.md) · [coderover.dev](https://coderover.dev)
- Bugs and feature requests → [Issues](https://github.com/Runnabledev-Inc/coderover-app/issues)

If CodeRover is useful to you, a ⭐ helps others find it.

<details>
<summary><b>Full feature reference</b></summary>

### Coding agent

- **Repository intelligence**: full-text search, KNN semantic search with a bundled offline embedding model, symbol lookup/declarations/usages/signatures, import and call context, per-workspace Lucene index kept live as files change.
- **Build, edit, run**: read text and image attachments (PDF/DOCX/Excel/CSV extraction), multi-file edits, persistent shells and background commands, Python execution, `.coderover/environment.yaml` setup/run commands, post-edit compile/type-check verification (advisory, toolchain-dependent).
- **Git workflows**: status/diff/history/branches/commits/PR status, branch and commit creation, parallel work on worktrees, PR creation and comments via approval-gated tools, per-turn checkpoints and diff artifacts.
- **Parallel and delegated work**: `delegate_to_agent` for one bounded subtask, `spawn_parallel_agents` for up to five worktree-isolated tasks, built-in profiles (coder, tester, reviewer, analyst, refactorer, planner, communicator, data analyst), custom agents with prompts, tool allowlists, and model overrides.
- **Browser, web, integrations**: `web_search`/`web_fetch`, Playwright headless browser (navigate/screenshot/click/type/console), MCP client with OAuth and trust controls, Google/Microsoft connected accounts with approval-gated actions, JetBrains IDE integration.
- **Context and turn controls**: streaming tool activity, context-budget indicators and in-turn compaction, steering and queued follow-ups, cancellation and stalled-turn recovery, per-chat todos/plans/pinned notes, reference workspaces, independent-read scheduling and serialized mutations.
- **Approvals**: separate chat and approval modes, auto-deny or ask-first outside the workspace, shell allow/deny rules, always-ask for publishing and sensitive files, MCP trust controls, network approval for private/loopback targets.

### Code reviewer

- **Local review**: compare any two Git refs, review the working tree (staged + untracked), select specific files, stream progress, per-project review history.
- **Findings**: severity levels (critical/warning/info), categories (bug, security, performance, contract, cross-file), changed-line anchoring, self-critique pass, deterministic dedup, embedding-based suppression of dismissed issues, skipped-file reporting.
- **Fixes**: suggested patches and before/after replacements, one-click apply, toolchain verification, cancel anytime.
- **GitHub PR review**: device OAuth, repository/PR browsing, isolated per-user checkouts, inline comment drafts, editable summary, comment/approve/request-changes submission, head-freshness and stale-review checks.
- **Exclusions**: deleted files, binaries, lockfiles, whitespace-only edits, rename-only changes, generated/vendored output, minified bundles, very large files.

</details>
