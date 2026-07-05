# agentic-workflow-setup

A Claude Code (and any AGENTS.md-compatible agent) skill for setting up a machine for parallel, agent-heavy software engineering: global memory file hygiene, a terminal layout that surfaces multiple concurrent agent sessions clearly, and a five-tool stack covering planning, review, worktree pooling, long-running autonomous work, and multi-agent orchestration.

## Attribution

This setup is based on **Kun Chen's** publicly documented workflow: ["L8 Principal's Agentic Engineering Workflow"](https://www.youtube.com/watch?v=iQyg-KypKAA) (find him at https://linktr.ee/kunchenguid). The five tools referenced in this skill — `lavish-axi`, `no-mistakes`, `gnhf`, `treehouse`, and `firstmate` — are **his own open-source projects** (all at `github.com/kunchenguid/*`), not vendored or reauthored here. This repo packages a setup checklist, links, and source-grounded video notes; it does not copy or redistribute anyone else's source code. Go star/support the originals if this is useful to you.

## What's in here

```
skills/agentic-workflow-setup/
  SKILL.md       # the actionable setup checklist an agent (or you) can follow
  reference.md   # full source-grounded write-up: what the video shows, on-screen
                 # evidence, confirmed repo links, chapter timestamps
```

## Install as a skill

```bash
npx skills add <your-github-user>/agentic-workflow-setup --skill agentic-workflow-setup -g
```

Or just copy `skills/agentic-workflow-setup/` into your agent's skills directory (e.g. `~/.claude/skills/`).

## Use it directly

Point any coding agent at `skills/agentic-workflow-setup/SKILL.md` and ask it to work through the checklist, or read it yourself and run the steps manually. Read every install script before piping it to `sh` — this repo documents what to install, it doesn't grant a blanket rubber stamp on any of it.

## License

The contents of this repository (the skill file, README, and reference notes) are MIT licensed — see `LICENSE`. This license covers this repo's own writing only; it has no bearing on the licensing of the third-party tools it links to (check each project's own repo for that).
