# Day 8.1: Notion AI

Revision notes on Notion AI, a companion to Day 8 (AI Tools 1). Written in simple words with real-world examples.

> **Source:** the course's companion page for Notion AI (https://notion-ai-mayank.netlify.app/). Plans, prices, version dates and credit rules below are **as stated on that page**. Notion changes these often, so check Notion's own site before you buy.

---

## 1. What is Notion AI? (in one minute)

**Notion** is an online workspace where teams keep notes, documents, task lists and small databases (think: a very organised digital office with pages, tables and boards).

**Notion AI** is an AI assistant that lives **inside** that workspace. Unlike a normal chatbot, it can read your pages, search your tools, write, fill in tables and even carry out multi-step jobs for you.

**Simple picture:** ChatGPT is a smart person you meet outside and must brief from scratch every time. Notion AI is a smart assistant who **already sits in your office, has read your files**, and can open them and edit them.

```mermaid
flowchart LR
    subgraph OUT["Standalone AI chat"]
        A1["You paste text"] --> A2["AI answers"]
    end
    subgraph IN["Notion AI"]
        B1["Your pages, databases,<br/>meeting notes, connected apps"] --> B2["AI reads, searches,<br/>writes and updates them"]
    end
```

**Why it matters:** you stop switching between five tools. The AI works where the work already lives.

---

## 2. The main features, one by one

| Feature | Layman explanation | Real-world example |
|---|---|---|
| **AI Blocks** | A helper inside any page. Draft, rewrite, summarise, change tone, pull out action items | You wrote a rough client email. Select it and ask for "shorter and more polite" |
| **Notion Agent** | A helper that does **multi-step jobs** across your pages and databases, not just one edit | "Read my 15 research notes and build a 30-day content calendar" |
| **AI Meeting Notes** | Records and transcribes a meeting **without a bot joining**, then writes the summary, decisions, owners and deadlines | After a team call you get an action list and a follow-up email draft |
| **Database Autofill / Database Agents** | Fills the blank columns of a table for you, and keeps it updated | A sales table with call notes: AI fills "priority", "next action" and "risk level" |
| **Enterprise Search** | One question searches Notion **plus** connected apps (Slack, Google Drive, GitHub, Jira, Teams, OneDrive, SharePoint, Salesforce, Box) and shows sources | "What was the Q1 budget decision?" and you get the answer with links to where it came from |
| **Research Mode** | Builds a structured report using the web, your workspace and connected tools | A founder asks for a competitor comparison report |
| **Custom Agents** | Team "bots" that run on a **schedule or a trigger**, on their own | When an article is marked "Published", an agent creates a tweet thread for it |
| **Multi-model choice** | You pick the AI model, or let Notion choose. Light models are fine for simple jobs | Use a light model to tidy notes, a stronger one for a research report |
| **Workers** | Hosted code (JavaScript or Python) for custom integrations and agent tools. For technical teams | A developer links an in-house system so agents can use it |

**Easy way to remember it:** Blocks edit, Agent does jobs, Meeting Notes listen, Autofill fills, Search finds, Research reports, Custom Agents repeat on their own.

---

## 3. How the Notion Agent works

```mermaid
flowchart TD
    U["You give a goal<br/>in plain words"] --> R["Agent reads the right pages<br/>and databases"]
    R --> P["Plans the steps"]
    P --> D["Does the work inside Notion<br/>creates, edits, fills in"]
    D --> V["You review the result"]
    V -- "good" --> OK["Use it"]
    V -- "needs changes" --> U
```

- Best for **multi-step tasks**, not tiny edits (use AI Blocks for those).
- The page says the agent can work for about **20 minutes** on a complex task.
- Everything it does is visible **inside Notion**, so you can see and fix it.

---

## 4. Real-world demos, step by step

### Demo 1: 30-day content calendar (the main demo)

**Situation:** a small bakery's social media person has 10 to 20 notes about customer questions, new products and trends.

```mermaid
flowchart LR
    A["Keep 10 to 20 research notes<br/>in a database"] --> B["Ask the Agent for a 30-day<br/>Instagram calendar"]
    B --> C["Agent creates a new database<br/>with captions, categories, status"]
    C --> D["Open it in Calendar and Board views"]
    D --> E["A person reviews before posting"]
```

**Prompt idea:** "Using the notes in my Research database, build a 30-day Instagram calendar as a new database. Columns: date, topic, caption, category, status. Do not invent facts. Mark sensitive posts as 'Needs human review'."

### Demo 2: Meeting notes to action plan

1. Start AI Meeting Notes before the call (no bot appears for others).
2. After the call, get: a short summary, decisions, an **action table** (task, owner, deadline), risks and blockers, and a follow-up email draft.
3. **Check the action items yourself** before assigning them to people.

### Demo 3: Ask a business question across all your tools

- Ask: "What was the Q1 budget decision?"
- You get a short answer **first**, then a table of sources (where it came from, date, what it proves, how sure it is, link).
- If two sources disagree, a good prompt tells the AI to **show the conflict** instead of picking silently.

### Demo 4: Custom Agent that repeats a job

- **Rule:** "When an article's status changes to Published, create a tweet-thread page."
- Writers only change the status. The agent does the rest every time.
- Keep an eye on **credits**: automatic agents use them each time they run.

### Demo 5: Voice to Kanban on mobile

- Speak: "Turn my Ideas page into a board, sorted by effort and impact."
- The Agent builds a Kanban board with ideas in the right columns.

---

## 5. Who uses it and how

| Role | Typical use |
|---|---|
| Content teams | calendars from research, social posts from articles, campaign databases |
| Product and operations | weekly update summaries, SOPs from messy notes, finding past decisions across apps |
| Managers | meeting notes, decisions and action items, team briefs |
| Students | notes organised by subject, structured reports, study dashboards |
| Founders | investor update drafts, simple dashboards, search across company knowledge |
| Technical teams | Workers integrations, syncing outside systems, reusable agent tools |

---

## 6. Writing good instructions: the RCTFC prompt

The page teaches one simple recipe: **Role, Context, Task, Format, Checks.**

| Letter | Meaning | Example (SOP writer) |
|---|---|---|
| R | Role | "You are an operations manager." |
| C | Context | "These are my rough notes on how we handle refunds." |
| T | Task | "Turn them into a standard procedure." |
| F | Format | "Use: purpose, scope, inputs, steps, decision points, roles, quality checklist, escalation." |
| C | Checks | "Do not invent steps. Label guesses 'Suggested addition'. List unclear points under 'Needs clarification'." |

**Ready-to-use prompt types from the page (described in my words)**

| Prompt | What it should do |
|---|---|
| Content Calendar Builder | build a 30-day plan as a new database, add calendar and board views, never invent facts, flag sensitive posts for review |
| Meeting Notes to Action Plan | five fixed sections, summary under 180 words, write "TBD" when owner or deadline is not stated |
| Enterprise Search Decision Finder | short answer plus source table with confidence, show conflicts, say "Not enough evidence" when it cannot verify |
| SOP Generator | standard SOP layout, label unsupported steps "Suggested addition", separate "Needs clarification" list, pre-publish checklist |
| Database Autofill Instruction | fill values only from the page, summaries under 40 words, write "Insufficient information" instead of guessing, flag low-confidence rows |

**The pattern:** every good prompt tells the AI **what not to do** (no guessing, no invented facts). That is what keeps the output trustworthy.

---

## 7. Plans and price (as on the page, verify live)

| Plan | Price on the page | Notion AI included? | Good for |
|---|---|---|---|
| Free | free | only a limited trial | learning basic AI writing |
| Plus | about $10 per seat per month, billed yearly | limited trial only | small teams that do not need full AI |
| Business | about $20 per seat per month, billed yearly | **full Notion AI** | teams who want agents, meeting notes, search, research. Best for live demos |
| Enterprise | custom price | yes | regulated or large companies |

**Extra details**
- Free: 7-day page history, up to 10 guests, 5 MB uploads.
- Business: private teamspaces, SAML single sign-on, detailed permissions, premium connections. Research Mode may have usage limits.
- Enterprise: user provisioning (SCIM), audit logs, data-loss-prevention connectors and **zero data retention** with the AI providers.
- Notion removed the separate per-seat AI add-on in December 2025. AI is now bundled into Business and Enterprise.
- Custom Agents use **credits**.

**Layman tip:** try the free plan to learn pages and databases first. You need Business to try the full agent features.

---

## 8. How Notion AI grew (as on the page)

| When | What changed |
|---|---|
| Sep 2025 (Notion 3.0) | rebuilt around AI agents that do work for you |
| Dec 2025 | AI add-on removed and bundled into Business and Enterprise |
| Jan 2026 (3.2) | bigger context window, faster autofill, better mobile, new models |
| Feb 2026 (3.3) | Custom Agents, smarter autofill using table relations, enterprise analytics, Dashboard view |
| Mar to Apr 2026 (3.4) | Agent Skills, voice input, connectors, Presentation Mode, image generation |
| May 2026 (3.5) | Workers, External Agents API, sync API, command-line tool, credit-based billing for Custom Agents |

**Heads-up:** videos and tutorials made before September 2025 may show the old, simpler AI. Use them only to learn database basics.

---

## 9. Is it right for you?

**Good fit**
- You already live in Notion or want one place for notes, docs and projects.
- You have lots of documents or meetings to summarise.
- You do content, operations, product, founder or student work.
- You want to replace a scatter of tools (for example Trello, Google Docs and wiki pages).

**Not a great fit**
- You only need a simple to-do app (Todoist, Things or Apple Reminders do that well).
- You need heavy project management such as Gantt charts, sprints and time tracking.
- You want private, local-only notes (Obsidian is built for that).
- You need large-scale relational data analysis (Airtable or Coda).
- You will not keep the workspace tidy.

**Also remember:** Notion does not replace Slack or email.

---

## 10. Limits and safety rules

```mermaid
flowchart TD
    O["AI output ready"] --> Q{"Is it any of these?"}
    Q -- "client-facing, legal, financial,<br/>medical or HR, external messages,<br/>large database changes" --> H["A human MUST review first"]
    Q -- "internal draft or notes" --> C["Quick check, then use"]
```

- **Messy in, messy out.** If your pages and column names are inconsistent, the agent's work will be too. Clean up first.
- **Big databases are slow** and may give incomplete results. Split them.
- **Learning curve:** basics take days. Databases, formulas, automations and agents take longer.
- **Credits:** watch how often Custom Agents run. Use lighter models for simple tasks.
- **Do not automate a process you have not defined.** Do not build Custom Agents before the process is clear.
- **Meeting action items can be wrong.** Verify them before assigning.
- **Privacy:** zero data retention with the AI providers is an Enterprise feature. For confidential or regulated data, use an approved plan and follow company policy.

---

## 11. Suggested learning path

```mermaid
flowchart LR
    A["1. Pages, databases, views"] --> B["2. AI Blocks"]
    B --> C["3. AI Meeting Notes"]
    C --> D["4. Database autofill"]
    D --> E["5. Notion Agent"]
    E --> F["6. Custom Agents"]
    F --> G["7. Workers (technical)"]
```

**Avoid at first:** building a whole system from a blank page, automating messy databases, and using AI output without review.

---

## Key takeaways

1. **Notion AI is an assistant inside your workspace.** It uses your own pages and apps as context, unlike a standalone chatbot.
2. Start small: **AI Blocks, Meeting Notes, autofill, then the Agent.**
3. Good prompts follow **Role, Context, Task, Format, Checks**, and always say what not to do.
4. **Full AI needs the Business plan or higher** (as per the page). Free and Plus give a trial only.
5. **Tidy first, automate later.** As the page puts it: the better the system, the better the agent.
6. **Always review** anything client-facing, legal, financial, medical, HR or bulk-changing.
7. Keep **Notion for knowledge and projects**, and **Slack or email for conversation**.
