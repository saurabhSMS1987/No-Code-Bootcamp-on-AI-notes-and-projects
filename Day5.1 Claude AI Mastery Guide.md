# Day 5.1 Notes: Claude AI Mastery Guide (Reference Page)

**Source:** the course's companion web page, "Claude AI: Complete Mastery Guide (2026 Edition)".
**What this is:** a quick-revision summary of the whole Claude toolkit, from models to Cowork. It pairs with Days 3 to 5.

> **Note:** version numbers, plan limits and dates below are **as written on the page**. Claude's lineup and plan details change often, so check claude.ai for the current picture. The ideas (which tier for which job, how to prompt, which feature to pick) stay useful either way.

---

## The map of the page

```mermaid
flowchart LR
    A["Foundation<br/>Models + Prompting"] --> B["Core features<br/>Documents, Artifacts, Projects,<br/>Thinking, Memory"]
    B --> C["Ecosystem<br/>Cowork, Code,<br/>Skills + Connectors"]
    C --> D["Reference<br/>Decision table, Templates,<br/>Prompt library"]
```

---

## 1. Overview and models

- **Claude** is Anthropic's AI assistant, built to be helpful, honest and harmless.
- **Five layers of the ecosystem:** Chat, Projects, Artifacts, Cowork, Claude Code.

**Three model tiers (the page's versions: Haiku 4.5, Sonnet 4.6, Opus 4.8)**

| Tier | Strength | Good for |
|---|---|---|
| **Haiku** | Speed | Quick email replies, simple summaries, bulk content, first drafts |
| **Sonnet** | Balanced (recommended) | Document analysis, strategy work, research synthesis, complex writing |
| **Opus** | Most capable | Deep research reports, complex code and agents, multi-step analysis |

**Rule of thumb:** start with **Sonnet** for about 80% of tasks. Move to **Opus** for deep reasoning. Use **Haiku** when speed matters more than depth.

```mermaid
flowchart TD
    Q{"What does the task need?"} -->|"Quick, simple, bulk"| H["Haiku"]
    Q -->|"Everyday work, analysis, writing"| S["Sonnet (default)"]
    Q -->|"Hard, multi-step, high stakes"| O["Opus"]
```

**Plans at a glance (as listed on the page)**

| Feature | Free | Pro | Team | Enterprise |
|---|---|---|---|---|
| Models | Haiku, Sonnet | All | All | All |
| Chat context | 200K tokens | 200K | 200K | 500K |
| Projects | No | Yes | Yes | Yes |
| Chat memory | Yes | Yes | Yes | Yes |
| Extended thinking | No | Yes | Yes | Yes |
| Artifacts | Yes | Yes | Yes | Yes |
| Cowork | No | Yes | Yes | Yes |
| Skills and connectors | Limited | 200+ | 200+ | Custom |

**Industry uses (real-world examples)**
- **HR:** job descriptions, onboarding docs, survey theme analysis.
- **Sales:** personalized outreach, prospect research, proposals, win/loss analysis.
- **Marketing:** blog, social and ad copy, campaign briefs, SEO, email sequences.
- **Finance:** summarizing earnings calls, investor memos, budget variance explanations.

---

## 2. Prompting with RCTF

**RCTF = Role, Context, Task, Format.**
(In class we used **RCTFC**, which adds **Constraints**. The page folds "what to avoid" into Format and negative prompting.)

| Letter | What to include |
|---|---|
| **R**ole | Job title or expert type, years of experience, domain |
| **C**ontext | Company, audience, current situation, limits (budget, time, tone) |
| **T**ask | Action verb, the exact deliverable, key requirements, what makes it different from a generic answer |
| **F**ormat | Structure, length, tone, must-include and must-exclude items |

**Weak vs. strong (HR example)**
- **Weak:** "Write a job description for a data analyst." Result: generic.
- **Strong:** Role = HR Business Partner. Context = 200-person SaaS company in Singapore hiring its first senior data analyst, culture of autonomy. Task = avoid jargon, make the culture section feel real. Format = named sections, 500 words max.

**Other strong examples:** sales cold email to a CFO (with a 15-minute call ask), a 30-day LinkedIn calendar as a table, a plain-English board note on a Q3 revenue miss, a vendor onboarding SOP with a checklist.

**Iteration commands (after the first draft)**

| Command | Example |
|---|---|
| **Refine** | "More direct, 30% shorter" |
| **Expand** | "Add a risk mitigation section" |
| **Constrain** | "Rewrite for a non-technical audience" |
| **Redirect** | "Focus on cost savings, not features" |
| **Regenerate** | "Give me 3 versions of the opening paragraph" |

```mermaid
flowchart LR
    P["RCTF prompt"] --> D["First draft"]
    D --> I{"Good enough?"}
    I -- No --> R["Refine / Expand /<br/>Constrain / Redirect / Regenerate"]
    R --> D
    I -- Yes --> F["Final"]
```

**Two power techniques**
- **Ask-Me-First:** tell Claude to ask you the **5 most important questions** before writing anything, and wait for your answers.
- **Negative prompting:** say what to avoid, such as filler openers ("Certainly!"), generic advice, or bullet-heavy output when you want prose.

**Watch out**
- Claude tends to **match your prompt's length.** Longer prompts bring more thorough answers.
- Do not **over-constrain.** Too many rules leave no room for good ideas.

---

## 3. Documents, research and images

- Claude reads **PDFs, Word files, spreadsheets, CSVs and images**.
- Context window: **200K tokens (about 150,000 words)**.
- **Research Mode** combines web search with your uploaded files (a Pro feature on the page).

**Ready examples**

| Input | Ask Claude to |
|---|---|
| 50 CVs | Rank a shortlist (experience, strengths, gaps, next action) against must-haves |
| Survey CSV (200 staff) | Top 3 strengths, top 3 concerns, patterns by department, 3 urgent actions |
| Competitor brochure | Their 3 strongest claims with counters, gaps, battle-card points |
| Sales call transcript | Pain points, budget, stakeholders, objections, then a follow-up email |
| Industry report | Top 5 insights, urgency drivers, 3 citable stats with page numbers |
| Competitor annual report | 3-year revenue and margin trends, priorities, disclosed risks |
| Process doc + whiteboard photo | Map the flow, cut or automate steps, redesign a 14-day cycle to under 7 days |

**Power move:** screenshot a competitor's pricing page and ask what strategy it reveals.

---

## 4. Artifacts

- **Types:** Markdown documents, HTML pages/tools, React components, Mermaid diagrams, SVG graphics, code files.
- **Examples to build:**
  - HR: interactive onboarding checklist with a progress bar.
  - Sales: deal scorecard with red/amber/green status.
  - Marketing: campaign ROI calculator.
  - Finance: budget-vs-actual dashboard with a monthly/quarterly toggle.
  - Ops: purchase-order approval flowchart with swimlanes.
- Artifacts open in a **side panel** and can be improved step by step. Treat it like a **design review**.
- **Limit:** artifacts in claude.ai cannot call outside APIs. Export your data and paste it into the chat first.

---

## 5. Projects

A project has three parts:

```mermaid
flowchart LR
    K["Knowledge base<br/>(uploaded files)"] --> P["Project"]
    S["System prompt<br/>(standing instructions)"] --> P
    H["Shared chat history"] --> P
```

**Setup in 4 steps**
1. Create a project with a clear name.
2. Write the **project instructions** (role, context, behavior).
3. Upload your most-used files.
4. Start chats. The prompt and files load automatically.

**A good system prompt has:** a role statement, company and team context, tools and key metrics, a list of uploaded knowledge, output rules, and clear "Do NOT" rules.

**Limit:** uploaded files count against the 200K context window, so keep them short and prioritized. The **system prompt is the most important setup step.**

---

## 6. Thinking and reasoning

| | Extended Thinking | Adaptive Reasoning |
|---|---|---|
| Who decides | **You** switch it on | **Claude** decides if and how much to think |
| Shows | A visible reasoning trace | Summaries of its thinking |
| Page says | Older approach, on Sonnet | Newer approach, on the top-tier models, with effort levels (standard, high, xhigh, max) |

- **Use it for:** trade-offs with many factors, high-stakes decisions, multi-layer problems, combining many inputs.
- **Skip it for:** simple, one-answer tasks.
- **Tip:** begin with "Think carefully before answering," or ask for step-by-step reasoning.

---

## 7. Memory

- **Chat memory:** Claude builds short summaries of past chats. View, edit or delete them under **Settings > Capabilities > Memory**.
- **File-system memory:** for agentic tools (Claude Code, Cowork). Claude writes facts to a `/memory` folder at the end of a session and reads them next time.
- **Seed it on purpose:** tell Claude your role, preferences and priorities.
- **Memory vs. Projects:** memory = who you are and how you like things. Projects = specific work and files.
- **Privacy:** turn memory off or delete single items. **Incognito mode** switches it off for that session.

---

## 8. Claude Cowork

- A **desktop app** (Mac and Windows) that works with your files, folders and apps. It needs a **paid plan**.
- **Does:** organizes files, works on spreadsheets and documents, runs multi-step jobs (for example, CVs into a tracker), does browser research and form-filling.
- **Real-world examples:**
  - Weekly recruitment report: applications folder to tracker.
  - Month-end finance: six department budget files to one summary.
- **Setup:** install the app, enable Computer Use in settings, begin with simple tasks.
- **Cautions:** treat it like a capable **junior employee** and review its changes before accepting. Do not give it access to banking or payment systems without careful review.

---

## 9. Claude Code

- A **terminal-based coding assistant**. It reads a codebase, writes and runs code, debugs, runs tests and handles Git.
- **Where:** command line, VS Code, JetBrains, Slack.
- **Install (as on the page):** `npm install -g @anthropic-ai/claude-code`. Needs Node.js 18 or newer. Works on Mac, Windows (via WSL) and Linux.
- **Dynamic Workflows (per the page):** parallel sub-agents that can work on a big task for days.
- **For non-developers:** your dev team can use it to build dashboards, reporting tools, Slack bots and internal AI tools.
- (Taught in detail in the next session.)

---

## 10. Skills, connectors and MCP

- **MCP (Model Context Protocol)** links Claude to outside tools: email, calendar, CRM, project tools, file storage, chat, and your own systems. The page says 200+.
- **Setup:** **Settings > Integrations** (or the plug icon in a chat), search for the tool, authorize it. Disconnect any time.
- **Example cross-tool prompts**
  - **Pre-meeting brief:** pull Drive documents, Gmail threads and calendar events into one brief.
  - **Follow-up check:** find overdue follow-ups and draft emails for your approval before sending.
- (Recap of Day 5: skills = instructions, connectors = apps, plugins = both together for a role.)

---

## Which feature should I use? (decision table)

```mermaid
flowchart TD
    A["What do you need?"] --> B{"Type of need"}
    B -->|"One-off quick task"| C["Regular chat"]
    B -->|"Recurring work, shared context"| D["Projects"]
    B -->|"Build a tool, dashboard, doc"| E["Artifacts"]
    B -->|"Big strategic decision"| F["Thinking / Extended Thinking"]
    B -->|"Analyze a document"| G["Upload to chat or project"]
    B -->|"Automate desktop tasks"| H["Cowork"]
    B -->|"Use existing apps"| I["Connectors (MCP)"]
    B -->|"Custom internal tools"| J["Claude Code via dev team"]
    B -->|"Keep preferences across chats"| K["Memory"]
```

---

## Key takeaways

1. **Models:** Haiku for speed, Sonnet for daily work, Opus for hard or high-stakes tasks.
2. **Prompting:** use RCTF, say what to avoid, then iterate. Longer prompts get fuller answers.
3. **Documents:** PDFs, Word, CSVs and images work. The context window is about 150K words.
4. **Artifacts:** build and refine live, like a design review.
5. **Projects:** the system prompt matters most.
6. **Thinking:** use it for multi-factor decisions, skip it for simple ones.
7. **Memory:** seed it on purpose. Review or delete entries as needed.
8. **Cowork and Code:** start small and check the work before you finalize it.
