---
name: agentic-workflow-setup
description: Use when setting up a new machine for AI-agent-driven engineering work, auditing an existing Claude Code setup, or asked about global memory files, plugin/skill hygiene, terminal layout for parallel coding agents, git worktree pooling, bounded overnight autonomous runs, or multi-agent/multi-repo orchestration.
---

# Agentic Workflow Setup

Sets up a machine for parallel, agent-heavy engineering: Claude Code plugin hygiene, a global memory file, a parallel-agent-friendly terminal layout, and a five-tool stack (planning, review→PR pipeline, worktree pooling, bounded overnight runs, multi-agent orchestration). Based on Kun Chen's workflow (github.com/kunchenguid/*, video linked in `reference.md`) — this skill packages setup steps only, it doesn't vendor his code.

**Execute `checklist.md` (same directory) autonomously, step by step.** It marks the few steps that are genuine human-only decisions (STOP: OAuth logins, reviewing a script before piping it to `sh`, another agent's own onboarding conversation) — treat those as real stops, not something to route around. Everything else in the checklist, just do.

Read `reference.md` (same directory) only if you need the underlying evidence/reasoning for a step, or the user asks "why."
