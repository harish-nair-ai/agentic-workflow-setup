# agentic-workflow-setup

A Claude Code (and any AGENTS.md-compatible agent) skill for setting up a machine for parallel, agent-heavy software engineering: global memory file hygiene, a terminal layout that surfaces multiple concurrent agent sessions clearly, and a five-tool stack covering planning, review, worktree pooling, long-running autonomous work, and multi-agent orchestration.

## Attribution

This setup is based on **Kun Chen's** publicly documented workflow: ["L8 Principal's Agentic Engineering Workflow"](https://www.youtube.com/watch?v=iQyg-KypKAA) (find him at https://linktr.ee/kunchenguid). The five tools referenced in this skill — `lavish-axi`, `no-mistakes`, `gnhf`, `treehouse`, and `firstmate` — are **his own open-source projects** (all at `github.com/kunchenguid/*`), not vendored or reauthored here. This repo packages a setup checklist, links, and source-grounded video notes; it does not copy or redistribute anyone else's source code. Go star/support the originals if this is useful to you.

## What's in here

```
.claude-plugin/
  marketplace.json   # lets Claude Code add this repo as a plugin marketplace
  plugin.json        # plugin manifest (name, version, author, license)
skills/agentic-workflow-setup/
  SKILL.md       # lean entry point (~180 words) - only this loads by default
  checklist.md   # the actual step-by-step an agent executes autonomously
  reference.md   # full source-grounded write-up: what the video shows, on-screen
                 # evidence, confirmed repo links, chapter timestamps
```

Split this way on purpose: skill descriptions and bodies load into context whenever they're relevant, so `SKILL.md` stays a minimal pointer and the heavy detail (`checklist.md`, `reference.md`) only loads when an agent actually acts on it — same progressive-disclosure principle the source video itself describes.

## Install

**Option A — native Claude Code plugin marketplace** (recommended, no third-party CLI):

```
/plugin marketplace add harish-nair-ai/agentic-workflow-setup
/plugin install agentic-workflow-setup@agentic-workflow-setup
```

Validated with `claude plugin validate .` (Claude Code v2.1.201+).

**Option B — Vercel's `skills` CLI:**

```bash
npx skills add harish-nair-ai/agentic-workflow-setup --skill agentic-workflow-setup -g
```

**Option C — copy manually:** copy `skills/agentic-workflow-setup/` into your agent's skills directory (e.g. `~/.claude/skills/`).

## Use it directly

Point any coding agent at `skills/agentic-workflow-setup/SKILL.md` — it's written to be followed autonomously, and explicitly marks the few steps that are genuine human-only decisions (OAuth logins, reviewing a script before piping it to `sh`, another agent's own onboarding conversation). Or read `checklist.md` yourself and run the steps manually.

## License

The contents of this repository (the skill file, README, and reference notes) are MIT licensed — see `LICENSE`. This license covers this repo's own writing only; it has no bearing on the licensing of the third-party tools it links to (check each project's own repo for that).
