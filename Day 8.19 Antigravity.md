# Day 8.19: Google Antigravity

Revision notes on Google Antigravity, a companion to Day 8 (AI Tools 1). Written in simple words with real-world examples.

> **Source:** the course's third-party training playbook on Antigravity (https://antigravity-ai-mayank.netlify.app/), not an official Google page. It cites an uploaded research note dated June 12, 2026. Plans and limits are **as stated on that page**. Verify them on Google's plan page before buying.

---

## 1. What is Antigravity? (in one minute)

**Antigravity is an agent-first development platform.** You hand software tasks to AI agents. The agents plan, edit code, use the terminal and a browser, check their own work, and **show evidence** for you to review. You stay in control through plans, permissions, tests and diffs.

**Simple picture:** a project manager's desk. You give a job to a capable junior developer, ask for a plan first, approve it, and then check their screenshots and test results before accepting the work.

**Teach it as safe delegation, not blind automation.** The key skills are: what to delegate, what evidence to demand, and when to stop the agent.

| Part | What it is | Who it's for |
|---|---|---|
| **Antigravity 2.0** | desktop command centre running several agents in parallel | developers and leads |
| **IDE** | AI code editor with an agent panel and artifacts | hands-on coders |
| **CLI** | terminal-first | backend, DevOps and infra |
| **SDK** | programmatic access for custom workflows | platform teams |
| **Enterprise link** | ties into Gemini Enterprise Agent Platform and Google Cloud for governance | organisations |

---

## 2. A new mental model

| Before | Antigravity |
|---|---|
| assistant in the editor | agent command centre. You design tasks, review and verify |
| one chat, one task | many agents and sub-agents in parallel |
| you verify by hand | agents produce **evidence** you review |
| pair programming | background and scheduled work |
| IDE-centric | project- and agent-centric, with permissions per project, folder, tool |

### The delegation ladder

```mermaid
flowchart TD
    A["1. Read-only understanding<br/>map code and risks, no edits"] --> B["2. Plan before edit<br/>plan + test strategy + approval checkpoint"]
    B --> C["3. Controlled implementation<br/>smallest safe changes"]
    C --> D["4. Evidence review<br/>diffs, tests, screenshots, limits"]
    D --> E["5. Automated operations<br/>scheduled tasks, Skills, MCP, SDK<br/>(only after governance is clear)"]
```

---

## 3. Main features

| Feature | Plain meaning |
|---|---|
| **Agent Manager** | start and coordinate agents across projects |
| **Projects** | limit work to chosen folders (for example, frontend and backend repos) |
| **Dynamic subagents** | split work into parallel research, build, test and docs jobs |
| **Browser integration** | check the UI, take screenshots, record flows |
| **Terminal access** | run tests, install packages, read logs, start servers, under permissions |
| **Skills and MCP** | package team workflows and connect docs, databases, issue trackers, cloud tools |

**Google touchpoints:** AI Studio (prototypes into local development), Android, Firebase (back end, login, hosting), Google Cloud, Gemini Enterprise Agent Platform.

---

## 4. Artifacts and trust

**Artifacts** are the proof an agent leaves.

| Artifact | Shows |
|---|---|
| Task list | how the job was broken down and what is open |
| Implementation plan | the approval point before edits |
| Code diff | exact changes |
| Screenshot | visual proof for the UI |
| Browser recording | a flow working |
| Walkthrough | summary, verification steps and limits |

**Rule:** never accept a final summary alone. Ask for at least **one hard artifact**: test output, a diff, a screenshot, a recording, or a command you can rerun.

**Review checklist:** Does the plan match the requirement? Are the changed files the expected ones? Were tests added? Are exact verification steps given? Are UI screenshots included? Are assumptions stated? Has a human reviewed the diff before merge or deploy?

---

## 5. Workflows

### A. Agentic bug fix

```mermaid
flowchart TD
    A["1. Give bug report:<br/>expected vs actual, constraints"] --> B["2. Agent reproduces and isolates"]
    B --> C["3. Agent writes a FAILING test first"]
    C --> D["4. Agent proposes plan, HUMAN approves"]
    D --> E["5. Agent fixes, tests, writes walkthrough<br/>HUMAN reviews diff and merges"]
```

### B. Full-stack feature

| Stage | Human | Agent | Evidence |
|---|---|---|---|
| Requirement | defines the outcome | asks questions | requirement summary |
| Technical plan | approves the design | proposes the plan | plan and risk list |
| Build | supervises | edits, runs commands | diff and test output |
| Verify | reviews | uses browser and terminal | screenshots, recordings, logs |
| Document | approves | drafts README and changelog | walkthrough |

---

## 6. Prompts (RCTFC: Role, Context, Task, Format, Checks)

| Prompt | Key check |
|---|---|
| **Codebase research** (read-only): architecture note with structure, entry points, data flow, config, risks | no file changes. Separate facts from assumptions |
| **Bug reproduction and fix**: reproduce, find root cause, failing test, plan, approval, smallest fix | no secrets or deployment edits. Ask before installs or migrations |
| **Full-stack feature**: requirements through to walkthrough | smallest coherent change, no new dependencies without a reason, screenshots for UI |
| **Enterprise code review**: severity tiers, test gaps, security notes | read-only, no terminal unless approved |
| **Documentation automation**: onboarding README | only repo-supported steps, no invented commands, mark unknowns "needs human confirmation" |
| **Scheduled code health check** | no commits, no auto upgrades, no production access |

**Teaching line:** ask the agent to analyse, plan, name risks, **wait for approval**, make small changes and verify. Don't say "build everything."

---

## 7. Where to use it

| Use case | Fit |
|---|---|
| Full-stack features | high |
| Bug reproduction and fixing | high |
| Codebase research | **safe starter** |
| Test generation | high value |
| Documentation | good for teams |
| Frontend UI checks | good (screenshots) |
| Dependency updates | needs review |
| Enterprise code review | needs strict controls |

**Avoid for:** trivial edits, unmanaged production changes, repos without permission boundaries, sensitive work without review, anything nobody can inspect.

---

## 8. Governance

**Main risks:** agent overreach (editing too much, overconfident summaries) and excessive permissions (terminal, secrets, production systems, open-ended MCP tools).

| Environment | Setup |
|---|---|
| Personal prototype | moderate permissions, review plans and changes |
| Client project | strict boundaries, review artifacts |
| Enterprise repo | manual approval for terminal and files, controlled MCP, review gates |
| Production systems | no autonomous changes without explicit human approval |
| Regulated industry | disable risky tools unless security or compliance approves |

**Minimum checklist:** define accessible folders; separate prototype and production repos; use URL allow and block lists; limit MCP tools; require approval for installs, migrations, deletes and production commands; human diff review before merge; keep evidence for important changes.

**Privacy:** the page covers access control and secrets handling and defers data terms to enterprise agreements.

---

## 9. Plans (as on the page, verify live)

| Plan | What it gives |
|---|---|
| **Individuals, $0 per month** | agent models (including Gemini, Claude and GPT-OSS where available), unlimited tab completions and command requests, basic weekly rate limits |
| **Google AI Pro** | the above plus higher limits and a flexible AI credit pool |
| **Google AI Ultra** | the above plus higher access to the latest Gemini models, for daily professional use |
| **Organisation (Google Cloud)** | Antigravity and CLI via Gemini Enterprise Agent Platform, Google Cloud terms, consumption-based API pricing |

**Rollout ladder:** sandbox pilot on non-sensitive repos, then internal tooling for low-risk work, then engineering standards via Skills, then governed production-adjacent use with logs and approval gates.

---

## Key takeaways

1. **Antigravity = delegate coding work to agents and review their evidence.**
2. **Plan first, wait for approval, small changes, verify.**
3. Never trust a summary alone. Demand **a diff, test output, screenshot or recording.**
4. Start with a **read-only codebase research** task.
5. Keep **permissions tight**, and separate prototype from production.
6. The page says agent reliability is **not guaranteed**. A human reviews before merge or deploy.
