# Day 5.3 Notes: Claude Code Complete Reference Guide (Reference Page)

**Source:** the course's companion web page, "Claude Code: Complete Reference Guide 2026".
**What this is:** a revision summary of how Claude Code works and how to set it up. It builds on Day 5 and is a preview of the Claude Code session.

> **Note:** this is a **third-party guide**, not official documentation. Prices, plan limits, model names, dates and a few big claims are **as written on the page**, and some are unverified. Check Anthropic's docs before relying on them. Real-world values like API keys below are shown as placeholders.

---

## 1. What is Claude Code?

Same Claude brain, three tools:

| Tool | What it does | For |
|---|---|---|
| **Claude Chat** | Advises. Does not act. | Everyone |
| **Claude Code** | Acts in a terminal/IDE: reads and writes files, runs commands, connects to apps | Developers |
| **Claude Cowork** | Desktop app that works on your files and apps | Non-coders |

**Analogy:** Chat = head chef on a consulting call. **Code = sous chef working in the kitchen.** Cowork = front-of-house manager.

**Mindset shift:** from **prompting** ("write this function") to **delegating** ("build this feature end-to-end, with tests").

**Install:** `npm install -g @anthropic-ai/claude-code` (needs Node.js 18 or newer).

---

## 2. Pricing and plans (as on the page)

| Plan | Price | Key points |
|---|---|---|
| Free | $0 | Basic, limited messages, no sub-agents, no Cloud Routines |
| Pro | $20/mo | 5x Free usage, Sonnet and Haiku, skills and agents, 5 Cloud Routines a day, desktop scheduled tasks |
| Max | $100/mo | 5x Pro usage, Opus, Agent Teams, 15 Cloud Routines a day |
| API / Console | Per token | All models, full programmatic access |

**Advice:** start with Pro. Move to the API when you outgrow its limits.

| Model | Best for | Speed | Cost |
|---|---|---|---|
| Haiku | Sub-agents, routine tasks, logging | Fastest | $ |
| Sonnet | Daily coding, features, code reviews | Medium | $$ |
| Opus | Architecture, complex reasoning, Agent Teams | Slowest | $$$ |

---

## 3. Setup

```mermaid
flowchart LR
    A["Install Node.js 18+"] --> B["npm install -g<br/>@anthropic-ai/claude-code"]
    B --> C["Run claude<br/>sign in via browser"]
    C --> D["cd my-project && claude"]
    D --> E["Create CLAUDE.md"]
```

- **Check Node:** `node --version`.
- **Windows:** if `claude` is not found, add the npm global folder (`npm config get prefix`) to your PATH.
- **Sign in:** run `claude` and log in through the browser, or set the `ANTHROPIC_API_KEY` environment variable.

**CLAUDE.md = the project's brain.** It loads every session, so keep it **under about 500 tokens.**
Example (a Django task-management API) includes:
- What the project is (stack: Django, PostgreSQL, Redis, Celery)
- Standards (PEP 8, type hints, tests on endpoints, secrets from environment variables)
- Key commands (run dev server, run tests)

**The `.claude/` folder**

| Item | Purpose |
|---|---|
| `CLAUDE.md` | Project brain, loaded each session |
| `settings.json` | Permissions, hooks, environment variables |
| `settings.local.json` | Personal overrides (kept out of git) |
| `skills/` | Custom playbooks (each has a `SKILL.md`) |
| `agents/` | Sub-agent definitions |
| `hooks/` | Local scripts that run on events |
| `logs/` | Session logs |
| `agent-memory/` | Long-term notes for agents |

Also: `CLAUDE.local.md` for personal preferences and a `rules/` folder for big rule sets.

**Permission modes** (press **Shift+Tab** to switch)

| Mode | Behaviour |
|---|---|
| **Standard** | Asks before sensitive actions (safe default) |
| **Auto / Accept Edits** | Accepts file edits itself, still asks for shell and destructive actions |
| **Bypass** | No prompts. Use hooks as your safety net |

---

## 4. Context management

- **Context window = working memory,** like a whiteboard that fills up.
- **Warning signs (context rot):** Claude repeats questions, contradicts earlier decisions, slows down, or ignores your CLAUDE.md rules.

| Command | What it does |
|---|---|
| `/compact` | Summarizes and compresses the chat. Use when about **70% full** |
| `/compact [focus]` | Same, but keep what matters (e.g. "keep API-layer details, drop debugging") |
| `/clear` | Wipes context when a task is fully done |
| `/context` | Shows token usage |

**CHANGELOG trick:** have Claude read `CHANGELOG.md` at the start of a session and update it at the end. You get continuity without spending context.

```mermaid
flowchart TD
    A["Working in a session"] --> B{"Context 70%+ full or<br/>quality dropping?"}
    B -- Yes --> C["/compact focus on..."]
    B -- No --> A
    C --> A
    A --> D{"Task fully done?"}
    D -- Yes --> E["/clear"]
```

---

## 5. Skills

- A skill is a **reusable playbook** saved at `.claude/skills/<name>/SKILL.md`.
- **Format:** a header (name, description with clear trigger conditions, slash-command trigger, effort level low to max) plus a body with a goal and **numbered steps**. It can include a `scripts/` folder.
- **Example:** a `generate-report` skill that scans `/src`, writes a dated status report to `/reports/`, and confirms the result.
- **Use it:** type the slash command. Arguments pass in order, so `/generate-report src/api` sends `src/api` to the skill.
- **Everywhere:** put skills in `~/.claude/skills/` to use them in all projects.
- **Easy way:** the Skill Creator plugin writes a `SKILL.md` from a plain-English description.

| | Skill | Sub-agent |
|---|---|---|
| Runs | In the same session | As a separate instance |
| Context | Shares yours | Its own |
| Tools and model | Inherits | Scoped, can be a cheaper model |
| Best for | Repeatable workflows | Isolated specialist jobs |

---

## 6. Hooks (automatic guardrails)

A **hook** is a script that runs on an event, like a security guard at the door.

| Event | When it fires | Can block? | Typical use |
|---|---|---|---|
| **PreToolUse** | Before a tool runs | **Yes** | Security guards, validation |
| **PostToolUse** | After a tool succeeds | No | Auto-format, logging |
| **Notification** | Claude needs attention | No | Desktop or Slack ping |
| **Stop** | Claude finishes | No | "Done" alert, final log |
| **SessionStart** | Session opens | No | Setup, logging |
| **PermissionDenied** | Auto mode blocks something | Can suggest retry | Retry logic |

**Exit codes (very important)**

| Code | Meaning |
|---|---|
| **0** | Allow. The action goes ahead |
| **2** | **Block.** Action is cancelled (works even in bypass mode). PreToolUse only |
| **1** | Hook error, **non-blocking.** Claude carries on |

- **Config:** in `settings.json` under `hooks`. Each hook has a **matcher** (tool name like `Bash` or `Write|Edit`), a **command**, and optional timeout or async setting.
- **Example set:** block dangerous Bash commands, auto-format after Write/Edit, send a notification, log the session.
- **Shortcut:** the Hookify plugin builds hooks from plain English.

```mermaid
flowchart LR
    A["Claude wants to run a tool"] --> B["PreToolUse hook"]
    B -- "exit 0" --> C["Tool runs"]
    B -- "exit 2" --> D["Blocked"]
    C --> E["PostToolUse hook<br/>(format, log)"]
```

---

## 7. MCP connectors

- **MCP (Model Context Protocol)** is an open standard for connecting Claude Code to outside tools. The page compares it to **USB-C**.
- **Two kinds:** local servers (started with `npx` or `uvx`) and hosted servers (connect with a URL and key).
- **Must-have three:** **GitHub**, **Playwright** (browser automation), **Tavily** (web search).
- **Config file:** `.mcp.json` with a `mcpServers` list.

**Quick add commands** (replace placeholders with your own keys, and never commit real keys)
```
claude mcp add github --env GITHUB_PERSONAL_ACCESS_TOKEN=<your-token> -- npx -y @modelcontextprotocol/server-github
claude mcp add playwright -- npx -y @playwright/mcp
claude mcp add tavily --transport http --url "https://mcp.tavily.com/mcp/?apikey=<your-key>"
```

**Windows fix:** if you see "Connection closed," change `"command": "npx"` to `"command": "cmd"` and start the args with `"/c", "npx", "-y"`.

**Tips**
- After changing config, fully **exit and reopen** Claude Code (`/exit`).
- `/mcp` shows server status and handles sign-in.
- **Tool Search** (on by default per the page) loads only tool names at start, which cuts token overhead.

---

## 8. Sub-agents

- File: `.claude/agents/<name>.md`. Header fields: `name`, `description` (with clear triggers), `tools`, `disallowedTools`, `model`, `memory`, `color`. The body is the agent's instructions.
- **Examples**

| Agent | Model | Access | Job |
|---|---|---|---|
| `code-reviewer` | Haiku | Read-only | Security, performance, quality review |
| `repo-explorer` | Haiku | Read-only | Orients you in a codebase |
| `qa-tester` | Sonnet | Can write | Writes and runs tests |

- **Call one:** `@code-reviewer review auth.py`
- Use a **cheap model** for simple agents to save money.

---

## 9. Agent Teams (experimental)

- Several Claude Code instances **share a task list**, **message each other**, and work on **separate git branches** (worktrees).
- **Needs:** a git repo, a top-tier model, and the experimental setting switched on in `settings.json`.
- **Cost (page's figures):** about **7x** normal, versus about 1x for sub-agents.
- The page claims 16 agents built a compiler for about $20,000. That is the author's claim and **unverified.**
- Parallel agents can compound errors, so check results.

---

## 10. Plugins

- A plugin bundles **skills, agents, hooks and MCP servers.**
- **Folder rule:** only `plugin.json` goes inside `.claude-plugin/`. Put `skills/`, `agents/` and `hooks/` at the **plugin root.** Putting them inside is the most common reason a plugin breaks.

**Five recommended plugins** (from the official plugin marketplace, per the page)

| Plugin | Use |
|---|---|
| Context7 | Adds current library docs |
| Code Review | `/code-review` runs parallel review agents |
| Frontend Design | Helps with front-end work |
| Claude MD Management | Audits your CLAUDE.md |
| Hookify | Creates hooks from plain English |

- Install: `/plugin install <name>@claude-plugins-official`.
- **Safety:** review community plugins before installing.

---

## 11. Scheduling and loops

```mermaid
flowchart TD
    A["Run work without you"] --> B["/loop<br/>this session only"]
    A --> C["Desktop Scheduled Tasks<br/>survive restarts, computer on"]
    A --> D["Cloud Routines<br/>run on Anthropic servers, laptop can be off"]
    A --> E["Headless: claude -p<br/>for cron jobs"]
```

| Option | Details |
|---|---|
| `/loop` | Repeats a prompt on an interval or cron time inside the session. Examples: `/loop 5m <prompt>`, `/loop 0 9 * * 1-5 <prompt>`. Manage with `cron list` and `cron delete <job_id>` |
| Desktop Scheduled Tasks | Pro and up, Mac and Windows. Survive restarts. Missed runs catch up (7 days) |
| Cloud Routines | Pro and up. Run with your laptop off. Triggers: schedule, API call, GitHub event. Limits: Pro 5/day, Max 15/day |
| Headless | `claude -p "prompt"`, optionally limiting tools with `--allowedTools` |

**Cron example (Linux):** a weekday 9 AM job that runs a standup skill and writes a log. It must **load your API key first** (for example `source ~/.env`), because cron does not have it. Without that it fails silently.

---

## 12. New 2026 features (as on the page)

| Feature | What it does |
|---|---|
| **Auto Mode** | A safety checker approves safe actions and pauses risky ones |
| **Dispatch and Remote Control** | Start sessions from a phone or over HTTP |
| **Channels** | Messaging between instances or to Telegram / Slack |
| **Computer Use** | Controls the screen and apps. Needs permission. Avoid with sensitive data |
| **Cloud Routines** | Scheduled work on Anthropic's servers |
| **`/btw`** | Ask a side question in a fresh context without interrupting your main task (one answer only) |

---

## 13. Playbooks (real-world examples)

| Team | Example |
|---|---|
| **Marketing** | Monday loop drafts blog posts using web research. Weekday routine flags ad cost spikes over 15% to Slack. A read-only agent watches competitor pricing |
| **Finance** | Monthly routine writes a P&L narrative. A hook blocks unsafe database updates. A research skill pulls filings into a risk brief |
| **Operations** | Loop scans logs and opens an incident if errors pass 25 a minute. Nightly check against vendor SLA terms. Runbook updater |
| **HR** | Job-description skill. New-hire GitHub event creates onboarding files. Survey summaries with no personal data |
| **Engineering** | New pull request triggers the code-reviewer agent. Weekly check for coverage under 85%. Architecture review against CLAUDE.md rules |
| **Data** | Daily 5 AM ETL routine. A 15-minute loop flags values beyond 3 standard deviations. Monday executive dashboard narrative |

---

## 14. Quick reference

**Slash commands**
- Session: `/compact`, `/clear`, `/context`, `/resume`, `/btw`
- Tools: `/mcp`, `/agents`, `/hooks`, `/plugin`, `/reload-plugins`
- Scheduling: `/loop`, `cron list`, `cron delete`

**Handy starter prompts**
- **Orientation:** explain the architecture, stack and entry points, and the three things to understand first.
- **Where to begin:** read CLAUDE.md and the last 10 commits, then suggest what to tackle first.
- **Code review:** check a file for SQL injection, hardcoded secrets, N+1 queries and missing error handling, ranked by severity.
- **PR write-up:** write a pull request description from `git diff --staged`.

**Troubleshooting**

| Problem | Fix |
|---|---|
| MCP "Connection closed" on Windows | Wrap the command with `cmd /c` |
| MCP shows disconnected | Fully exit and reopen after config changes |
| Hook does not block | Use **exit 2**, not exit 1 |
| Skill missing from `/` menu | Check the path `.claude/skills/<name>/SKILL.md`, restart |
| Wrong agent picked | Rewrite its `description` with clear triggers |
| Quality dropping | Context is over 70%: `/compact "focus on..."` |
| `/loop` not firing | Resume the session and check `cron list` |
| Cron job fails silently | Load the API key before `claude -p` |
| Plugin broken | Move skills, agents, hooks to the plugin root |
| Agent Teams not working | Use a top-tier model and make sure the folder is a git repo with at least one commit |

---

## Key takeaways

1. **Delegate outcomes,** do not write one-off prompts.
2. **CLAUDE.md** holds lasting rules. **Hooks** enforce them. **Skills** package repeatable work.
3. **Keep context lean** with `/compact` and `/clear`.
4. **Exit code 2 blocks, exit code 1 does not.**
5. **Sub-agents** are specialists with their own context. Use cheap models for simple jobs.
6. **Scheduling** (loops, routines, headless) lets work run without you.
7. **Plugins and MCP** extend Claude with ready-made tools and apps.
8. **Verify prices, limits and big claims** against Anthropic's own docs.
