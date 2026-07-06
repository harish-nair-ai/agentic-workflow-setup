> Reference material for the `agentic-workflow-setup` skill. See `SKILL.md` in this directory for the actionable setup checklist — this file is the full source-grounded writeup the checklist is distilled from.

# L8 Principal's Agentic Engineering Workflow — Video Notes

Source: https://www.youtube.com/watch?v=iQyg-KypKAA
Title: "L8 Principal's Agentic Engineering Workflow"
Author: **Kun Chen** (X/Twitter: @kunchenguid, GitHub: kunchenguid) — previously L8 principal engineer at Meta, Microsoft, Atlassian (worked on Bing search, Windows, Facebook games); author of axi.md. Built frontier coding agents at Atlassian. Now building products full-time, ships 40–50 PRs/day using this workflow.
Duration: 45:46
Extracted: 2026-07-05 via `/watch` skill (captions + 54 scene-aware frames at token-burner detail)

This document is a factual transcript-and-frame-grounded summary. Anything not directly shown/said in the video is flagged as inference. Repo/tool names below were confirmed by reading on-screen GitHub pages in the extracted frames, not just audio, except where marked "not directly confirmed."

---

## 0. Confirmed links (from the video's own description — authoritative, not inferred)

- Everything about him: https://linktr.ee/kunchenguid
- WezTerm: https://wezterm.org/index.html
- tmux: https://github.com/tmux/tmux/wiki
- Neovim: https://neovim.io/
- npx skills CLI (by Vercel): https://github.com/vercel-labs/skills
- OpenSuperWhisper: https://github.com/starmel/OpenSuperWhisper
- AXI: https://axi.md/
- lavish: https://github.com/kunchenguid/lavish-axi
- no-mistakes: https://github.com/kunchenguid/no-mistakes
- gnhf: https://github.com/kunchenguid/gnhf
- treehouse: https://github.com/kunchenguid/treehouse
- firstmate: https://github.com/kunchenguid/firstmate

### Video chapters (timestamps)
00:00 How to watch this video · 02:10 Why I work in the terminal · 03:49 WezTerm and my lua config · 05:09 What is tmux · 07:18 Neovim as editor · 09:21 Agent harnesses · 11:24 My global memory file · 14:50 Project level memory file · 16:12 Using skills · 18:40 How skills may hurt your agent · 20:27 Voice input · 22:12 The importance of agent ergonomics · 24:25 Planning with interactive artifacts · 28:29 Validating code changes · 33:12 Long running tasks · 36:20 Parallel worktrees and agents · 40:23 First mate · 44:26 The captain's mindset

---

## 1. Philosophy / framing

He frames the whole workflow as a ship metaphor:
1. Assemble the ship (core tooling setup)
2. Recruit & ramp up crewmates (memory + skills)
3. Work with a single crewmate (one agent)
4. Work with multiple crewmates (parallel agents)
5. Recruit a first mate (meta-orchestrator agent)

Core stance: he is **agent/model agnostic on principle** — "the landscape is changing very fast... who knows which model or agent will be best next month." Everything he demonstrates is meant to generalize across harnesses (Claude Code, Codex, etc.), even though he personally demos with Claude Code for familiarity.

He explicitly argues developers should stop reviewing every diff and instead act like an "engineering director": build good process/pipelines (see "No Mistakes" below) that catch problems, and spend your own attention only at the two ends of a task — planning up front, quality bar at the end — not the middle.

---

## 2. Terminal stack

### WezTerm (terminal emulator)
- GitHub: `github.com/wezterm/wezterm` (confirmed on-screen), ~26K stars, cross-platform (Mac/Linux/**Windows**, identical experience — this was his stated reason, since he was forced onto Windows at Microsoft).
- Config is a **Lua script** at `wezterm.lua` in his dotfiles — not static values, so you can write conditional logic to make config dynamic.
- Demonstrated **hot reload**: changing color scheme (e.g. to "Chalk") applies instantly without restart. His daily-driver theme: **Rose Pine Moon**.

### tmux (terminal multiplexer)
- Runs inside WezTerm. Used for:
  - Splitting one terminal into multiple panes (e.g. agent in one pane, editor in another, spare shell pane).
  - Multiple tabs ("windows" in tmux terms) for running multiple agent sessions in parallel.
  - **Persistent sessions** — detach/reattach returns to exact same state; critically, this lets him **reconnect to the same session from another device** (laptop, phone) — a big part of his terminal-first workflow.
- He has a custom tmux config (status bar showing metadata at top, custom keybinds built over years). He does **not** go deep into tmux config specifics in the video — just says expect to invest time customizing it. Vanilla tmux does not have the tab bar/metadata bar he showed by default.

### Neovim (editor)
- His primary text editor. Vim-style modal editing, hands never leave keyboard.
- Demonstrated: `dd` to delete a line, `u` to undo, **relative line numbers** in the gutter (used for fast `{n}j`/`{n}k` jumps — e.g. `11k` to jump 11 lines up).
- Plugins with custom keybinds: `<space>s` = search/grep across the codebase; `<space>f` = fuzzy find files by name.
- Says there are plenty of dedicated YouTube tutorials for Vim/Neovim/tmux config — he treats this as "table stakes," not his novel contribution.

### Why terminal-first at all (his stated reasons)
1. Hands never leave the keyboard → stay in flow; every mouse trip breaks flow and forces a context switch.
2. **Same workflow everywhere** — including on his phone, via tmux session persistence over SSH/remote.
- He explicitly says: if you don't like terminal, that's fine — the video's fundamental concepts (memory, skills, planning, review pipelines, parallelism, orchestration) apply to GUI-based agent tools too.

---

## 3. Agent harnesses he uses regularly (4 total)

| Harness | His take |
|---|---|
| **Claude Code** | "Only practical choice if you're on an Anthropic subscription." Most sensible default experience out of the box, rich feature set. Downside: "a little bit buggy," less customizable than others. **Used for the rest of the video's demos**, purely because viewers are likely familiar with it. |
| **Codex CLI** ("Code X CUI") | Written in Rust, feels smoother/snappier than Claude Code. Open source — when you hit a bug you can have it inspect its own source and self-workaround. Lacking bells/whistles, not very customizable. |
| **"pie" coding agent** | Philosophy: minimal, highly extensible, no bloat, good for tinkering. (Name as spoken — not independently verified against a specific repo in frames.) |
| **OpenCode** | Buttery-smooth TUI, integrates with almost every model, more complete out-of-box feature set than "pie." Good if you want a model-agnostic harness you can "grab off the shelf." |

---

## 4. Onboarding crewmates: Memory files

### Global memory file
- Location for Claude Code: `~/.claude/CLAUDE.md` (standard). Every other agent uses `~/.config/AGENTS.md`-style standard location (his phrasing — exact path not shown on screen, but this is the well-known `AGENTS.md` convention).
- **He symlinks `CLAUDE.md` → `AGENTS.md`** so both harnesses share one file: `ln -s AGENTS.md CLAUDE.md` (command itself not shown character-for-character on screen, but described exactly this way).
- His actual global file is **only 27 lines** — deliberately minimal, because everything in it loads into the system prompt of *every* session across *all* projects, silently burning tokens if bloated.
- Content themes he showed/described:
  - Personal style prefs, e.g. **"never use em dash"** — flags AI-written text as robotic to him, matters especially for things like PR descriptions the agent writes on his behalf.
  - **"When making technical decisions, don't give too much weight to development cost."** His reasoning (demonstrated live): frontier models, when *asked to estimate* how long a project will take, give human-developer-timescale estimates (days/weeks/months) — because they're trained on human data — but when *asked to just build it*, the same agent produces a working version in minutes. This mismatch means models implicitly bias toward "cheap" (lower-quality, less scalable) technical solutions when reasoning about cost/benefit, because they underestimate their own speed. His rule corrects this bias explicitly in memory.
  - **Bug fixes: always start by reproducing the bug end-to-end**, as close to real user experience as possible. His complaint: agents default to writing unit tests, which are often insufficient/don't cover real product behavior. He finds end-to-end reproduction much more reliable.
  - Mentions he also keeps an **`opinions.md`** file with more nuanced stuff — says this is a separate topic covered in a blog post he links in the video description (not fetched here).

### Project-level memory file
- Same idea, `CLAUDE.md`/`AGENTS.md`, symlinked, but scoped to a repo. Demoed on "Hi-Bit" (an AI tutor app for kids he's building — confirmed repo owner `kunchenguid`).
- Much more verbose than the global file by design — it's the "collective learning" of every agent session on that project: project context, repo layout, terminology, key components, how to do end-to-end testing, conventions.
- **Critical practice**: he does **not** hand-author this file. Every time he catches the agent doing something wrong, he corrects it live and tells it to "remember" the lesson into the memory file. Compounding correction, not upfront documentation.
- Problem: this file bloats over time. **Mitigation: move conditionally-useful content out into Skills** (see below) — e.g., "the end-to-end testing instructions are only relevant when the agent is making a change; if I just ask a question, that whole section is wasted tokens." He literally prompted the agent live: *"let's extract the end-to-end testing instructions in our AGENTS.md file into a project-level skill"* — Claude did this autonomously (it already knew how; other harnesses may need the skill below to learn the skills format).

---

## 5. Onboarding crewmates: Skills

- To teach an agent unfamiliar with the Skills concept how to author skills, install **"skill creator"**, written by Anthropic.
- Installed via a CLI called **`npx skills`** — a tool built by **Vercel** for installing/managing skills, and per Kun Chen it "supports pretty much any agent."
- Skills give **progressive disclosure**: only the short `description` field loads into the system prompt at session start; the full skill body is only read when the agent decides the skill is relevant. This is the mechanism that lets you store large amounts of conditional knowledge without a constant token tax.
- **Explicit security/quality warning (his, verbatim in spirit):**
  - Do **not** install random skills from the internet just because they have GitHub stars — a skill can instruct your agent to run arbitrary commands on your machine, including leaking API keys/credentials to untrusted third parties.
  - Even setting security aside, some popular skills measurably **degrade** agent performance.
  - Concrete example he gave on-screen: a repo called **`andrej-karpathy-skills`** (confirmed on screen: `github.com/multica-ai/andrej-karpathy-skills`, ~177K stars, "Watch: 984," described in its own GitHub About as *"A single CLAUDE.md file to improve Claude Code behavior, derived from Andrej Karpathy's observations on LLM coding pitfalls"*). He showed his own X/Twitter post (`x.com/kunchenguid/status/...`) stating: **(1) it is NOT actually authored by Andrej Karpathy**, and **(2) he has empirical evidence it hurts agent performance** — he benchmarked it with something called "Program Bench" (his own benchmark, testing end-to-end program-building ability) and found the skill causes the agent to use **~5% more tokens while producing worse results**.
  - His rule of thumb: don't install any skill claiming to "magically" improve your agent unless it publishes rigorous evidence backing that claim. Popularity (stars) ≠ quality.
  - *(Note: this repo is `multica-ai/andrej-karpathy-skills`, not the same as your locally-installed `andrej-karpathy-skills:karpathy-guidelines` plugin skill — worth independently sanity-checking whether your installed skill is the same disputed one or a different/legitimate source, given this exact warning.)*

---

## 6. Talking to a single crewmate

### Voice input
- He has "pretty much completely moved to voice input" instead of typing, citing a Stanford paper claiming speaking is **~3x faster** than typing for this purpose.
- Fun aside he included: that paper's reference list cites **Dario Amodei** (Anthropic CEO) — doing speech-recognition research back in 2016, before Anthropic/Claude existed.
- Transcription tool: **Open Super Whisper** — free, open source, runs Whisper **locally** on-device (not cloud), quality described as "really, really good."
- He only falls back to typing for URLs/file paths — "you don't want to speak a URL out loud."
- **Vocabulary customization**: Open Super Whisper supports a **system/initial prompt** in its transcription settings where you list domain vocabulary (e.g. his project names) so the local Whisper model transcribes proper nouns correctly. This is why his dictated project names came through cleanly later in the video (with "firstmate").

### Tool ergonomics for agents — AXI
- Observed empirically (his own benchmark) that using the **GitHub MCP server** costs **~3x more tokens** and **more than 2x the latency** vs. a CLI-based approach, for identical tasks, with no upside.
- His proposed alternative/framework: **AXI** (site: `axi.md`, confirmed on screen, tagline "AXI: Agent eXperience Interface"). Core thesis (quoted from the site's own text, captured in frame): *"Neither CLI nor MCP gives agents enough love."* Problems named:
  - CLIs: action and observation are separate (e.g. `navigate` just returns a page title; `click` returns "Done," forcing extra tool calls to `snapshot` after every action).
  - MCP: schema overhead scales with tool count (~85K tokens vs. 79K for CLI in his measured case), and using token-efficient output format (vs. JSON) saves ~40% tokens.
  - Both: poor discoverability — CLIs guess subcommands/`--help`; MCP agents guess wrong tool names, lazy-load `--help`, and can crash sessions with e.g. huge base64 screenshots instead of compact text snapshots.
- He authored **10 design principles** for building agent-ergonomic tools (not individually enumerated in the transcript — the site `axi.md` would have the full list).
- **The AXI catalog** (confirmed on screen at `axi.md`, section "The [AXI catalog]"), official reference implementations:

| AXI | Domain | Description (verbatim from site) |
|---|---|---|
| `gh-axi` | GitHub | Wraps the official `gh` CLI with agent-ergonomic output; issues, PRs, workflow runs, releases, and more |
| `chrome-devtools-axi` | Browser automation | Navigate, click, fill, extract with combined operations and query filtering; wraps chrome-devtools-mcp |
| `lavish-axi` | Human review | Turns agent-generated HTML artifacts into collaborative review surfaces — annotate, comment, and send feedback back to the agent |

- He also demoed a benchmark comparing `chrome-devtools-axi` against other browser tools: fewer turns, fewer tokens, same task completion.
- Community AXIs also listed on the site below the official table (not captured in detail).

---

## 7. Planning — Lavish

- **Lavish** is his own tool — described as the human-review AXI above, but really a full planning UX. Runs a **local web server** — on screen the browser was pointed at **`127.0.0.1:1487/session/<id>`**, page titled "Lavish Editor."
- Default behavior without Lavish: agent (Claude) responds to a planning question with a large wall of text / plan-mode markdown. Hard to give targeted feedback on ("I can select a piece of text and say 'this is wrong'" is about the best you get).
- With the **Lavish skill installed**, Claude automatically routes "let's discuss options" style requests into Lavish (he had to explicitly say "don't use Lavish" in his first demo pass specifically to show the *before* state).
- When invoked, the agent produces an **HTML artifact** in Lavish's UI:
  - Consistent with the actual visual design system of the project under discussion (matched his "Hi-Bit" app's look).
  - Lays out **options, directions, and decisions** visually (frame showed: "Consolidate 'What I can do' + 'My progress' into one kid-opened achievement system," "3 directions + 6 decisions", "One surface, earned by building — not a chore chart").
  - Supports **inline annotation/comments** on specific parts of the artifact — feedback goes straight back to the agent, no terminal round-trip.
  - A "Send to Agent" button submits the decisions back into the coding session.
- After finalizing, he tells the agent to "start building" and returns to the terminal — implementation proceeds without further input because requirements were nailed down in planning.

---

## 8. Post-implementation — No Mistakes

- **No Mistakes** — his free/open-source pipeline that takes first-pass agent code all the way to a clean, mergeable PR. Triggered either automatically after an implementation, or explicitly as a skill by typing "No Mistakes."
- Confirmed evidence of a real run in frames: a repo directory `.no-mistakes/evidence/...` (git-tracked evidence artifacts, e.g. `header-new-badge-dot.png`), and a PR (`kunchenguid/hi-bit` PR **#119**, "feat(renderer): add My Badges progress surface") whose description auto-lists:
  - **Intent** (what the developer/agent wanted)
  - **Evidence** — screenshots/links per claim (e.g. "Header with quiet new-badge dot," "My Badges tail-facing Builder Card and Badge Wall," "My Badges grown-up tip flow," "Header after badges were marked seen")
  - **Pipeline** status list, each step reported as pass/fail: `intent` ✅, `Rebase` ✅, `Review` — "1 issue found → auto-fixed" ✅, `Test` ✅.
- Described pipeline stages (from narration): create branch if needed → commit → run inside an **isolated worktree** (so validation never touches your live working tree) → understand real intent by analyzing the agent session transcript → rebase onto latest remote main, resolving conflicts upfront → **adversarial review in a fresh context window** (this is where most bugs get self-corrected; ambiguous/product-impacting issues get escalated to the human instead of silently resolved) → end-to-end test against original intent, **recording evidence** (screenshot / video / log, whichever fits) → documentation pass → lint pass → push branch → open PR → **continues babysitting the PR** post-open (auto-handles new merge conflicts, CI failures) until merged.
- Also produces a **risk assessment** on the PR — his stated practice: for low-risk changes he doesn't look at the diff at all (trusts the pipeline); only spends personal review time on higher-risk changes. This is the mechanism that lets him scale to 40–50 PRs/day without becoming the bottleneck.
- Repo: **https://github.com/kunchenguid/no-mistakes** (confirmed via the video's own description text, not just inferred from naming pattern).

---

## 9. Long-running autonomous work — gnhf ("good night, have fun")

- Confirmed on screen: **`github.com/kunchenguid/gnhf`**. README tagline: *"Before I go to bed, I tell my agents: good night, have fun."* MIT licensed, cross-platform (macOS/Linux/Windows badge shown), Discord badge, star count badge visible (~1.x K — exact number not legible).
- Purpose: keep an agent working autonomously for hours (his literal use case: overnight, 7–8 hours of sleep) against an **objective**, until a **stop condition** is met — rather than an unbounded/uncontrolled loop.
- Confirmed CLI flags from the README table (on-screen, verbatim):

| Flag | Meaning | Default |
|---|---|---|
| `--agent <agent>` | Agent to use: `claude`, `codex`, `rovodev`, `opencode`, `copilot`, `pi`, or `<agent-run-command>` (config file: `.claude`) | — |
| `--max-iterations <n>` | Abort after n total iterations | unlimited |
| `--max-tokens <n>` | Abort after n total input+output tokens | unlimited |
| `--stop-when <cond>` | End when the agent reports this condition, after any commit-failure repair; persists across resume | — |
| `--prevent-sleep <mode>` | Prevent system sleep during the run (config file: `on`/`off`/`true`/`false`) | false |
| `--worktree` | Run in a separate git worktree | false |
| `--current-branch` | Run on the current branch instead of creating a `gnhf/` branch | false |
| `--push` | Push the current branch after each successful iteration | false |
| `--meteor` | Set TUI meteor frequency 0–5 (`#` disables) | — |

- Live demo prompt he used (his exact words, transcript): *"Pretend you are a 7-year-old kid and use the Hi-Bit app end-to-end. Don't mind the profile creation step, which is designed for parents. In the rest of the app, try to do different things and find the first usability problem that will confuse you as a kid or stop you from knowing how to proceed. If you find a problem, stop and fix it. Then rinse and repeat."*
- Screen showed a TUI with ASCII-art "GOOD NIGHT HAVE FUN" banner, live stats: elapsed time, tokens in/out, commit count, a "moons" row representing iterations, `[ctrl+c to stop, gnhf again to resume]`.
- His guidance on when to use it: **verifiable objectives**, or ones where you trust the agent's judgment — e.g. reducing page load time, improving e2e test coverage, or Karpathy-style "auto research" (iterating hypotheses against a metric). Not for open-ended/ambiguous work.
- His explicit comparison to the newer `/goal` command now built into Codex and Claude Code: gnhf's advantage is **precise stop conditions** (token/iteration caps) — with the built-in `/goal` command, "you might wake up realizing your weekly quota is all gone."

---

## 10. Parallel crewmates — git worktrees & Treehouse

- Naive approach: `git worktree add <path> <branch-name>` — he specifically complains about the friction of the workflow, not the concept: "we now have something to maintain in our head" (which worktree is which, is an agent still running in it, remembering to `git worktree remove` when done) — "this worktree basically becomes a debt."
- His fix: a tool he built called **Treehouse** — repo: **https://github.com/kunchenguid/treehouse** (confirmed via the video's own description text).
  - Usage: run `treehouse` from inside a repo → drops you into a fresh worktree automatically.
  - `treehouse status` → lists all worktrees and which are in-use vs. idle.
  - Closing the tab signals Treehouse the worktree is free again; next `treehouse` invocation **reuses an idle worktree** instead of creating a new one.
- Demo: opened 3 parallel tmux tabs, each running `treehouse` then `claude`, each given an independent Hi-Bit fix via voice (press-and-hold-to-talk hint, screenshot-as-attachment feature, bot-activity status bar fix) — then told each to run No Mistakes after implementation so none need his attention until done.
- He tracks which sessions need him via a **status bar at the top of tmux showing per-session/per-tab agent activity**, and switches tabs via keyboard shortcuts (not spelled out on screen).
- His honest caveat: even with Treehouse, **juggling many parallel sessions is mentally tiring** — constant context-switching, re-remembering what each session was doing. This pain is the stated motivation for the next tool.

---

## 11. The First Mate (meta-orchestrator)

- Confirmed on screen: **`github.com/kunchenguid/firstmate`**. README tagline (large hero graphic, confirmed on screen): *"Talk to one agent. Ship with a crew."* Sub-copy: *"You can run one coding agent easily. But the moment you want three project tasks done in parallel — fixes, investigations, plans, audits — you become a tab-juggler: babysitting sessions, copy-pasting..."* MIT licensed.
- Description: "very new" project (his words). Install by cloning the repo, then run an agent inside that cloned repo (i.e. Firstmate itself is driven by an agent, not a standalone binary you just execute).
- First run does interactive setup via conversation (voice, in his demo) — e.g. it asked how strict to be with code changes across repos; he chose **"full gate to PR"**, meaning it wires in **No Mistakes** as the validation pipeline for every change Firstmate's sub-agents make.
- Live demo: he told Firstmate about 3 of his own repos (Lavish, Github-axi ["github.exe"], chrome-devtools-axi ["chrome devtools.exe"] — informal names in speech) and asked for an "update to latest NPM version" CLI command across all three. Firstmate:
  1. Recognized this as **3 parallel tasks**, not one.
  2. Spun up tmux tabs itself, calling **Treehouse** under the hood to create worktrees.
  3. Ran an agent in each worktree to implement the change.
  4. Ran **No Mistakes** to validate + prep PRs in each.
- While those ran in the background, he **also** asked Firstmate (still in the same conversation) to pull the 3 most recent open issues on the Lavish repo and discuss which were actionable — it triaged issue #87 as clean/actionable ("Don't toggle in annotation mode" — a real bug) and, on his go-ahead, started addressing it — all while the 3 earlier parallel tasks kept running unattended.
- His framing: Firstmate is "basically all my tools coming together as one cohesive workflow." Meta-observation: once Firstmate is handling the tactical juggling, **you start running out of ideas of what to ask it to do** — which he frames as a *good* sign: the bottleneck has shifted from execution to **you, the captain**, needing to supply direction — understanding users, competitive landscape, and "a good treasure map" (i.e., product/strategic thinking) rather than task execution.

---

## 12. Summary table of his custom tools — all links below are from the video's own description text (authoritative)

| Tool | Purpose | Link |
|---|---|---|
| WezTerm | Terminal emulator | https://wezterm.org/index.html |
| tmux | Terminal multiplexer | https://github.com/tmux/tmux/wiki |
| Neovim | Editor | https://neovim.io/ |
| `npx skills` CLI | Skill install/management CLI (by Vercel) | https://github.com/vercel-labs/skills |
| OpenSuperWhisper | Local voice-to-text | https://github.com/starmel/OpenSuperWhisper |
| AXI (spec + catalog) | Design principles + catalog for agent-ergonomic CLIs | https://axi.md/ |
| `lavish-axi` | Interactive planning UI / human-review surface for agent HTML artifacts | https://github.com/kunchenguid/lavish-axi |
| no-mistakes | Post-implementation validation → PR pipeline | https://github.com/kunchenguid/no-mistakes |
| gnhf | Long-running autonomous agent loop | https://github.com/kunchenguid/gnhf |
| treehouse | Git worktree lifecycle manager | https://github.com/kunchenguid/treehouse |
| firstmate | Multi-agent/multi-repo meta-orchestrator | https://github.com/kunchenguid/firstmate |
| `andrej-karpathy-skills` | Named as a **cautionary example, NOT recommended** — see §5 | https://github.com/multica-ai/andrej-karpathy-skills |

`gh-axi` and `chrome-devtools-axi` are referenced inside the AXI catalog at axi.md itself rather than linked directly in the video description — find their links via that site.

Even with these confirmed links, still skim each README/recent commits/issues yourself before running anything with shell or git access — a link being in the video description confirms provenance, not that the code is safe or still maintained.

---

## 13. What was actually done on this machine (2026-07-05)

Executed against Harish's stated pain points (parallel work, overnight/long-running work, planning churn, review bottleneck), high tool-risk appetite, and existing cmux-based (not tmux) terminal setup.

### Fixed
- **Disabled `andrej-karpathy-skills@karpathy-skills`** in `~/.claude/settings.json` (set to `false`, not removed — reversible). This plugin was already enabled on this machine and is the *exact* skill Kun Chen names in the video as (a) not actually authored by Karpathy despite the name, and (b) empirically making agents use ~5% more tokens for worse output on his benchmark. Installed source here was `forrestchang/andrej-karpathy-skills` (a different fork/mirror than the `multica-ai/...` one Kun Chen showed on screen, but same underlying content/claim) — worth an independent look if you want to keep some of it, but don't leave it silently enabled.

### Created
- `~/.claude/AGENTS.md` — new global memory file (previously did not exist), `~/.claude/CLAUDE.md` symlinked to it. Deliberately minimal: two evidence-backed defaults (don't overweight dev-cost when models reason about technical options; reproduce bugs end-to-end before fixing) and an empty "personal preferences" section to grow via correction, per Kun Chen's method — not pre-filled with his own personal tastes (e.g. the em-dash rule was his taste, not universal, so it wasn't copied in).
- `~/.config/cmux/cmux.json` — uncommented and set: `app` (workspace inherits cwd, reorder on notification, keep workspace open when last pane closes), `terminal` (auto-resume agent sessions, hibernation disabled so long-running background agents don't get killed for idling), `notifications` (pane flash, dock badge, unread ring, menu bar), `sidebar` (PR status/clickable, branch/dir, ports, git status, notification message, progress), `automation` (Claude Code integration on, subagent notification noise suppressed). Validated as syntactically correct JSONC.

### Installed
| Tool | Method | Result |
|---|---|---|
| `lavish` skill | `npx skills add kunchenguid/lavish-axi --skill lavish -g` | Installed to `~/.agents/skills/lavish` (symlinked into Claude Code). **skills.sh flagged this "Gen: High Risk" / "Snyk: Med Risk"** in its automated scan — the skill file itself is just instructions (reviewed, matches the README), but invoking it runs `npx -y lavish-axi ...` on demand (fetches/executes that npm package live) and its `share` subcommand publishes artifacts to a third-party site (ht-ml.app) **publicly by default** unless you pass `--password`. Worth remembering before you `/lavish` something sensitive. |
| `no-mistakes` | reviewed `docs/install.sh` (clean: downloads prebuilt binary from GitHub releases matching OS/arch, no sudo since `~/.local/bin` is on PATH, starts a background daemon) then ran it | v1.31.2 installed to `~/.no-mistakes/bin`, symlinked at `~/.local/bin/no-mistakes` |
| `treehouse` | reviewed installer (same clean pattern), **run by Harish directly** after Claude Code's auto-mode classifier blocked the agent from executing it itself | v2.0.0 confirmed at `~/.local/bin/treehouse` |
| `gnhf` | `npm install -g gnhf` | v0.1.41, plain npm global install, no classifier block |
| `firstmate` | `git clone https://github.com/kunchenguid/firstmate ~/tools/firstmate` | Cloned only. Also installed prerequisite `gh` CLI via `brew install gh`. **Not yet run** — see Next steps. |

### Next steps (need you, not me)
1. **`gh auth login`** — GitHub CLI isn't authenticated on this machine yet; this is an OAuth/browser login only you can complete.
2. **`cd ~/tools/firstmate && claude`** — this launches firstmate's own onboarding conversation (its `AGENTS.md`, ~108KB, is substantially more developed than what the video showed — covers worktree lifecycle, a `yolo` auto-merge-approval flag, crewmate/secondmate spawning, self-update). It will ask you which of your repos to manage and how strict to be per-project (e.g. whether to gate every change through `no-mistakes`). These are genuinely your calls as "captain," not something to pre-answer on your behalf.
3. Once firstmate is onboarded, try `no-mistakes init` inside one of your real project repos (not this notes folder, which isn't a git repo) to wire up the push-gate pipeline, and `treehouse` inside a repo to confirm the worktree pool works with cmux panes.
4. Reconsider the `andrej-karpathy-skills` disable above — if you actually want some of its guidelines, look at its content directly rather than re-enabling the whole plugin blind.

## 13b. Independent-environment verification (2026-07-06)

Re-ran every install command in this skill from scratch in a throwaway Docker container (`node:20-bookworm`, no dotfiles, no prior state — simulating a brand-new user's machine, not this one) to check the claim "every detail should work for everyone," not just "it worked once on Harish's laptop."

| Step | Result |
|---|---|
| `/plugin marketplace add harish-nair-ai/agentic-workflow-setup` + `/plugin install agentic-workflow-setup@agentic-workflow-setup` (against the real public GitHub repo, fresh `claude` CLI install, no auth) | Worked exactly as documented; skill files landed correctly in the plugin cache |
| `npx skills add kunchenguid/lavish-axi --skill lavish -g` (checklist's original wording) | **Bug found**: hangs forever on an interactive "Installation method" prompt when no TTY is attached — nothing gets installed, no error surfaces. Fixed by adding a trailing `-y`; confirmed that installs cleanly. Checklist §4 updated. |
| `no-mistakes` install script | Clean — OS/arch detection correctly picked `linux/arm64`, binary installed and ran (`v1.31.2`) |
| `treehouse` install script | Clean — same pattern, `v2.0.0` installed and ran |
| `gnhf` (`npm install -g gnhf`) | Clean, `v0.1.41` |
| `firstmate` clone | Clean, `AGENTS.md` present as expected |

Not re-verified in the container (out of scope / needs a human or a real macOS+cmux host): `gh auth login`, firstmate's interactive onboarding, `no-mistakes init` inside a real project, and the cmux terminal config (cmux is a native macOS app — the container test only exercises the tmux-path guidance, which has no concrete file to validate against).

---

## 14. Full timestamped transcript

Available at the working directory captured during extraction: the raw transcript and 54 frames were pulled via the `/watch` skill. If needed again, re-run: `python3 <skill_dir>/scripts/watch.py "https://www.youtube.com/watch?v=iQyg-KypKAA" --detail token-burner` (video: 45:46, 1280x720 av1, captions available).
