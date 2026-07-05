---
name: agentic-workflow-setup
description: Use when setting up a new development machine for AI-agent-driven engineering work, replicating a known-good agentic coding environment, or asked about global Claude Code memory files, plugin/skill hygiene, terminal layout for running multiple coding agents in parallel (tmux/cmux), git worktree pooling, overnight autonomous agent runs, post-implementation validation pipelines, or multi-agent/multi-repo orchestration.
---

# Agentic Workflow Setup

## Overview

A checklist for setting up (or auditing) a machine for parallel, agent-heavy software engineering: global memory file hygiene, a terminal layout that surfaces multiple concurrent agent sessions clearly, and five focused open-source tools that cover planning, review, worktree pooling, long-running autonomous work, and multi-agent orchestration.

This setup is based on Kun Chen's ("L8 Principal's Agentic Engineering Workflow", https://www.youtube.com/watch?v=iQyg-KypKAA) publicly documented workflow. **All five tools below are Kun Chen's own open-source projects (github.com/kunchenguid), not authored by whoever runs this skill** — this skill packages setup steps and links, it does not vendor his code. See `reference.md` in this directory for the full source-grounded writeup (transcript-verified claims, on-screen evidence, chapter timestamps) this checklist is distilled from.

## When to use

- Setting up a new laptop/workstation for agent-driven development.
- Auditing an existing Claude Code setup for the specific pitfalls below (unverified skills silently enabled, no global memory file, default/unconfigured terminal for parallel agents).
- Asked to install or explain: lavish, no-mistakes, treehouse, gnhf, or firstmate.
- User pain points match: planning feedback is a wall of text, reviewing finished agent work is a bottleneck, juggling parallel agent sessions is confusing, or wanting bounded autonomous overnight runs.

## When NOT to use

- One-off use of a single tool below with no interest in the rest of the stack — just install that tool directly.
- User has no interest in adopting third-party tools that get shell/git access — stick to the memory-file and plugin-hygiene steps only, they carry no such risk.

## Setup checklist

Do these roughly in order; each is independent enough to stop after any step.

### 1. Claude Code plugin/skill hygiene (no risk, do first)

Check `~/.claude/settings.json` → `enabledPlugins`. Any plugin claiming to improve agent behavior "for free" deserves scrutiny before trusting it — popularity (GitHub stars) is not evidence of quality. Concrete known example: `andrej-karpathy-skills` is not actually authored by Andrej Karpathy despite the name, and was benchmarked (by Kun Chen, "Program Bench") to cost ~5% more tokens while producing *worse* output. If present and enabled, disable it (`"andrej-karpathy-skills@...": false`, don't blind-trust it back on without reading its actual content) — see `reference.md` §5 for the full story.

### 2. Global memory file

Create `~/.claude/AGENTS.md` if it doesn't exist, symlink `~/.claude/CLAUDE.md` → `AGENTS.md` (so both Claude Code and other AGENTS.md-reading harnesses share one file). Keep it short — it loads into every session's system prompt across every project. Grow it by correction (tell the agent to remember a fix when it does something wrong), not by pre-writing a wishlist. Two universally-useful starter entries (both evidence-backed, see `reference.md` §4):

- Don't overweight "development cost" in technical decisions — models estimate on human timescales even though the same agent, asked to just build it, is often done in minutes; this biases toward cheap/low-quality options.
- Reproduce bugs end-to-end before fixing, not just via unit tests, which often miss the actual broken behavior.

### 3. Terminal layout for parallel agents

If the user has **cmux** (github.com/manaflow-ai/cmux — native macOS terminal purpose-built for parallel coding agents): configure `~/.config/cmux/cmux.json` (JSONC) with `sidebar` (branch/PR/ports/git-status visible per tab), `notifications` (pane flash + unread ring + dock badge, so you know which session needs you), `terminal.autoResumeAgentSessions: true` + `agentHibernation.enabled: false` (don't let idle background agents get killed), `automation.claudeCodeIntegration: true`. Full worked example in `reference.md` §"What was actually done."

If the user has **tmux** instead: persistent detachable sessions, one pane per agent, one tab/window per parallel task, custom status bar showing which sessions have pending output — see `reference.md` §2 for what Kun Chen's config does, though he doesn't publish the dotfile itself.

### 4. The tool stack (each addresses one pain point)

| Pain point | Tool | Install | Notes |
|---|---|---|---|
| Planning comes back as a wall of text | `lavish` | `npx skills add kunchenguid/lavish-axi --skill lavish -g` | Opens an interactive HTML artifact in-browser for annotated feedback instead of prose. **Caveat:** installs may get flagged "High Risk" by automated scanners (skills.sh) — the skill itself is just instructions, but it runs `npx -y lavish-axi ...` live on each use, and its `share` subcommand publishes to a public third-party site (ht-ml.app) by default unless `--password` is passed. |
| Reviewing finished agent work is a bottleneck | `no-mistakes` | `curl -fsSL https://raw.githubusercontent.com/kunchenguid/no-mistakes/main/docs/install.sh \| sh` then `no-mistakes init` in a project | Local git proxy: `git push no-mistakes <branch>` runs an isolated-worktree AI review + test + lint + docs pass before opening a PR, and keeps babysitting it until merged. Read the install script before piping to `sh` — it's a standard "download prebuilt binary from GitHub releases" pattern, no sudo needed if `~/.local/bin` is on PATH. |
| Juggling parallel agent sessions / worktree bookkeeping | `treehouse` | `curl -fsSL https://kunchenguid.github.io/treehouse/install.sh \| sh` | Reusable pool of git worktrees — `treehouse` (or `treehouse get`) hands you a clean isolated worktree, `treehouse status` shows the pool, `treehouse return` frees it for reuse. No tmux dependency. |
| Want bounded autonomous/overnight runs | `gnhf` | `npm install -g gnhf` | `gnhf "objective" --max-iterations N --max-tokens N` — commits incrementally, supports `--worktree` for running several concurrently, supports Claude/Codex/Copilot/Pi/RovoDev/OpenCode as the underlying agent. |
| Managing many parallel tasks across multiple repos | `firstmate` | `gh auth login` (if needed) → `git clone https://github.com/kunchenguid/firstmate` → `cd firstmate && claude` | A meta-agent: talk to one "first mate," it spawns/supervises crewmate agents (each its own worktree) across your repos. Its first run is an **interactive onboarding conversation** (which repos to manage, how strict to gate changes) — this is a genuine judgment call for the human running it; don't pre-answer it on their behalf. Supports tmux, cmux, zellij, herdr as session backends. Integrates with `treehouse` and `no-mistakes` automatically; not required to pre-install those separately. |

Install curl-piped scripts only after reading them — this is a real code-execution step, not a rubber stamp. All four confirmed links above come from the video's own description text (not inferred from a naming pattern); still verify current README/recent activity yourself before trusting an install script found by an agent rather than a human.

### 5. Verify

```bash
which no-mistakes treehouse gnhf   # each should resolve
gnhf --version && treehouse --version && no-mistakes --version
ls ~/.agents/skills/lavish/SKILL.md  # or ~/.claude/skills/lavish/SKILL.md
python3 -c "import json,re; c=open('$HOME/.config/cmux/cmux.json').read(); json.loads(re.sub(r'^\s*//.*$','',c,flags=re.M))"  # validates JSONC
```

## Common mistakes

- Enabling a "skills marketplace" plugin because of star count without reading what it actually tells the agent to do.
- Piping an installer straight from `curl | sh` without reading the script first — even when the tool/author is legitimate, verify the specific script contents each time.
- Pre-answering `firstmate`'s onboarding conversation (which repos, how strict) instead of letting the actual user make those calls.
- Treating a "confirmed GitHub link" as a safety guarantee — it confirms provenance (this is really the tool the video described), not that the current code is safe or maintained.
