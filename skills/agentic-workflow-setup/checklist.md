> Detailed steps for the `agentic-workflow-setup` skill. `SKILL.md` tells the agent when to load this file; this file tells it exactly what to do. Full background/evidence for any claim below is in `reference.md`.

# Setup checklist

Execute these autonomously, in order. Each step is safe to run without stopping **except** the ones marked **STOP** — those are genuine human-only decisions or actions (OAuth logins, piping a downloaded script to `sh`, answering another agent's onboarding conversation). Do not paper over a STOP by guessing what the user would want.

## 1. Claude Code plugin/skill hygiene

Read `~/.claude/settings.json` → `enabledPlugins`. For each enabled plugin, check whether it's something the user actually chose deliberately vs. something bundled/defaulted on. Known bad example to check for by name: `andrej-karpathy-skills` — not actually authored by Andrej Karpathy despite the name, benchmarked by the workflow's author to cost ~5% more tokens for worse output (reference.md §5). If found enabled, set it to `false` (don't delete the entry — reversible) and tell the user why. Don't extend this same judgment to plugins you have no specific evidence against; this is about one confirmed example, not "distrust everything."

## 2. Global memory file

Check for `~/.claude/AGENTS.md`. If absent, create it and symlink `~/.claude/CLAUDE.md -> AGENTS.md`. Seed it with only these two evidence-backed lines (reference.md §4) plus an empty section for the user to grow over time — do not invent additional "personal preferences" on the user's behalf:

```markdown
# Global agent memory

Keep this file short — it loads into every session's system prompt across every project.

## Technical decision-making

- Don't overweight "development cost" when reasoning about technical options — models estimate on human timescales even though the same agent, asked to just build it, often finishes in minutes; this biases toward cheap/low-quality options.
- When fixing a bug, reproduce it end-to-end first, as close to real user experience as possible, before writing a fix — unit tests alone often miss the actual broken behavior.

## Personal preferences

(empty — add as they come up)
```

If the file already exists, leave existing content alone; just confirm it's not silently missing this project's basics.

## 3. Terminal layout for parallel agents

Detect what terminal the user runs (ask if unclear, or check for `~/.config/cmux/cmux.json` vs an existing tmux config).

- **cmux** present: edit `~/.config/cmux/cmux.json` (JSONC — comments allowed, but no trailing commas before a `}`). Set (uncommenting the relevant blocks): `sidebar.showPullRequests/makePullRequestsClickable/showBranchDirectory/showPorts/watchGitStatus/showNotificationMessage/showProgress = true`, `notifications.paneFlash/dockBadge/unreadPaneRing/showInMenuBar = true`, `terminal.autoResumeAgentSessions = true` and `terminal.agentHibernation.enabled = false` (idle background agents must not get killed), `automation.claudeCodeIntegration = true`. Validate with:
  ```bash
  python3 -c "import json,re; c=open('$HOME/.config/cmux/cmux.json').read(); json.loads(re.sub(r'^\s*//.*$','',c,flags=re.M))"
  ```
- **tmux** (no cmux): confirm a config exists giving persistent detachable sessions, one pane per agent, one window per parallel task, and a status bar showing which sessions have pending output. Kun Chen doesn't publish his dotfile; there's no single canonical config to copy — just confirm these properties, don't fabricate a specific file to source.

## 4. Tool stack — install what matches the user's stated pain points

Ask (or infer from context) which of these pain points are live before installing all five — see reference.md's "pain point → tool" mapping if you need the reasoning:

| Tool | Install |
|---|---|
| `lavish` (planning feedback is a wall of text) | `npx --yes skills add kunchenguid/lavish-axi --skill lavish -g -y` — **the trailing `-y` is required**, not optional: without it the installer's "Installation method" prompt blocks forever with no TTY attached, and the skill silently never gets installed (verified in a clean non-interactive container) |
| `no-mistakes` (reviewing finished work is a bottleneck) | **STOP-then-run**: `curl -fsSL https://raw.githubusercontent.com/kunchenguid/no-mistakes/main/docs/install.sh -o /tmp/nm-install.sh`, read it, then `sh /tmp/nm-install.sh` |
| `treehouse` (worktree/parallel-session bookkeeping) | **STOP-then-run**: same pattern, script at `https://kunchenguid.github.io/treehouse/install.sh` |
| `gnhf` (bounded autonomous/overnight runs) | `npm install -g gnhf` (plain registry install, no STOP needed) |
| `firstmate` (orchestrating many parallel tasks/repos) | `git clone https://github.com/kunchenguid/firstmate` only. **STOP** before `cd firstmate && claude` — that launches an interactive onboarding conversation (which repos to manage, how strict to gate changes) that only the human running it can answer. Also **STOP** for `gh auth login` if `gh auth status` isn't already authenticated — that's a browser OAuth step. |

**STOP means:** download and read the script yourself first, then ask the user for a one-time go-ahead to execute it — a general "yes, install things" from earlier in the conversation does not automatically cover a specific curl-fetched URL if the harness's own safety layer re-prompts for it; respect that re-prompt rather than retrying around it.

Caveat to mention when installing `lavish`: automated scanners (skills.sh) may flag it "High Risk" — not because the skill file is malicious, but because it runs `npx -y lavish-axi ...` live on each invocation, and its `share` subcommand publishes to a public third-party site (ht-ml.app) by default unless `--password` is passed.

## 5. Verify

```bash
which no-mistakes treehouse gnhf
gnhf --version && treehouse --version && no-mistakes --version
ls ~/.agents/skills/lavish/SKILL.md 2>/dev/null || ls ~/.claude/skills/lavish/SKILL.md
```

Report what's installed vs. what's still pending a human step (gh auth, firstmate onboarding).
