# Day 5.2 Notes: Claude Cowork Complete Guide (Reference Page)

**Source:** the course's companion web page, "Claude Cowork: Complete Guide".
**What this is:** a practical revision guide to setting up and using Cowork. It builds on Day 5 (skills, connectors, plugins, Cowork basics).

> **Note:** prices, model names and feature limits below are **as written on the page**. They change often, so check claude.ai for current details. Features marked "research preview" may still change.

---

## 1. What is Cowork?

Same Claude brain, three different places to use it:

| | Claude Chat | Claude Cowork | Claude Code |
|---|---|---|---|
| Where | Web | Desktop app only | Terminal / IDE |
| Does | Advice and writing | Multi-step tasks on your files and apps | Builds software |
| For | Everyone | Non-developers and business users | Developers |

**Restaurant analogy**
- **Chat** = the head chef on a phone call: gives good advice but is not in your kitchen.
- **Cowork** = a sous chef who arrives early, reads the menu and has everything ready.
- **Code** = the engineer who wired the kitchen: great for building it, not for running it.

**Rule:** if the task is about **doing** something (read files, connect apps, save outputs, run on a schedule), use **Cowork**. If it is only **thinking and writing**, use **Chat**.

| Situation | Best tool |
|---|---|
| Choosing between two strategies | Chat |
| Drafting a blog post on AI trends | Chat |
| Analysing an uploaded PDF | Chat |
| Organising your downloads folder | Cowork |
| Morning brief from calendar and email | Cowork |
| Pulling last month's invoices into a dashboard | Cowork |
| Researching a company before a meeting | Cowork |
| Building a web app from scratch | Code |

```mermaid
flowchart TD
    A{"Is the task only<br/>thinking or writing?"} -- Yes --> B["Chat"]
    A -- No --> C{"Does it need a terminal<br/>and a codebase?"}
    C -- Yes --> D["Claude Code"]
    C -- No --> E["Cowork<br/>(files, apps, schedules)"]
```

**Mindset shift: brief it like a manager**
- **Chat style (vague):** "Can you help me sort out my emails?"
- **Cowork style (clear):** "Search Gmail for this week's unread emails, sort by urgency, save a summary to the sandbox, and flag anything that needs a reply today."
- Briefing model: **Outcome, Format, Deadline, Destination.**

---

## 2. Pricing and plans (as on the page)

| Plan | Cost | Cowork? |
|---|---|---|
| Free | $0 | No (Chat only) |
| Pro | $20/month | Yes: connectors, skills, plugins, scheduling, Computer Use preview |
| Max | $100 to $200/month | Everything in Pro, 5 to 20 times higher limits, bigger context |

- **Advice:** start on **Pro**. Upgrade only if you run 5+ scheduled tasks a day and keep hitting limits.

**Four token-saving rules**
1. **New window for each new topic.** Old chat stays in context and uses tokens.
2. **Keep sessions to 30 to 45 minutes.** Long ones decline in quality ("context rot").
3. **Use Sonnet for most tasks.** Use the top model only for hard reasoning or the huge context.
4. **Keep business context in a sandbox file,** not in global instructions.

---

## 3. Setup guide (3 steps)

```mermaid
flowchart LR
    A["1. Sandbox folder"] --> B["2. business-brain.md"] --> C["3. Global Instructions"]
```

**Step 1: Sandbox folder**
- Create a folder named `cowork-sandbox`. Connect it with **Work in Folder**.
- Allow **read and create/edit**. **Deny permanent deletion** until you trust it.

**Step 2: `business-brain.md`**
Four short sections:
1. About you and your work
2. Tools you use
3. Top 3 priorities
4. Output preferences

(Example on the page: a marketing manager at a B2B SaaS company listing role, clients, priorities, tools and writing style.)

**Step 3: Global Instructions** (under **150 words**, as **routing rules**, not a biography)
- **Communication style:** direct, no preamble.
- **Context routing:** work or strategy tasks go to `business-brain.md`; check the assets folder for visuals.
- **Output defaults:** Markdown, confirm before deleting files, show the plan before multi-file changes.

---

## 4. Connectors

Connectors let Claude read and act in your apps. **Eight to set up first:**

| Connector | Use |
|---|---|
| Gmail | Read, search, write emails |
| Google Calendar | Events and scheduling |
| Notion | Create and update pages |
| Google Drive | Search, read, save files |
| Fireflies | Meeting transcripts |
| Slack | Messages and channels |
| Canva | Design |
| Microsoft 365 | Word, Excel, PowerPoint, OneDrive, SharePoint in one |

**Five multi-connector ideas**
1. **Morning brief:** Gmail + Calendar + web news. Today's meetings, emails needing replies, top industry news.
2. **Meeting recap to Notion:** Fireflies + Notion. Decisions and action items per meeting.
3. **Email intelligence report:** Gmail + Notion. Summary of everything on one client or project.
4. **Website audit:** browser extension + web. Review a homepage's headline and call to action, give 5 improvements.
5. **Competitor brief:** web + Drive + Notion. Last 30 days of news, product and pricing changes.

**Tip:** too many connectors loaded at once slows tasks and burns tokens. Turn off ones a task does not need.

---

## 5. Skills system

A **skill** is a reusable set of instructions (see Day 5).

```mermaid
flowchart LR
    A["Prototype<br/>do it by hand"] --> B["Evaluate<br/>which version was best?"]
    B --> C["Codify<br/>write the skill file"]
    C --> D["Deploy<br/>test with a fresh prompt"]
```

- **Run the task at least 3 times** before turning it into a skill.
- Add quality standards to the skill file. Point to assets by **folder path**, not hardcoded links.
- Test with a **cold, fresh prompt**. Ship only if it matches your best manual result.

**Three starter skills**
- **Content Repurposing:** one long input (video, blog, transcript) into a LinkedIn post, a Twitter thread, an Instagram caption and an email teaser.
- **Document Extractor:** pulls fields (vendor, amount, due date, red flags) into a log and flags items due within 7 days.
- **Research Report:** an executive brief (up to 400 words) on a company, person or topic: what they do, news, key points, risks.

---

## 6. Plugins and marketplace

A plugin bundles **skills + connectors + context** for one role.

| Plugin | What it does |
|---|---|
| **Sales** (Pipeline Manager) | Tracks pipeline, researches prospects, updates CRM from emails and notes |
| **Marketing** (Content Engine) | Content calendar, campaign briefs, competitor monitoring, social posts |
| **HR** (People Ops) | Job descriptions, interview guides, onboarding packs, policy FAQs |
| **Finance** (Finance Suite) | Invoices, expense categories, monthly summaries, reconciliation help |
| **Legal** (Legal Assistant) | Contract clauses, compliance checklists, NDA review, templates |
| **Operations** (Ops Commander) | SOPs, workflow maps, process improvements, vendor evaluation |

**Build your own (4 steps, no coding)**
1. **Customize > Plugins > Create Plugin.**
2. Name it, describe its purpose, list the skills and connectors it needs.
3. Pick a **slash command** (for example `/morning-brief`) and define the form it shows.
4. Test **3 times** with different inputs, improve once, then publish to your personal library.

**Slash commands** can open a **form** instead of needing a perfect prompt. Example `/generate-report` asks for report type, date range, data sources, output format and recipient.

---

## 7. Automations (scheduled tasks)

Cowork can run tasks daily, weekly or monthly. **Run each once by hand before scheduling.**

| Task | When | What it does |
|---|---|---|
| Morning brief | Daily, 8:00 AM | Calendar, urgent vs. FYI emails, top 3 news items (under 2 minutes to read) |
| Weekly team brief | Mondays, 9:00 AM | Summarises Fireflies meetings, creates a Notion page, posts the link in Slack |
| Competitor watch | Fridays, 5:00 PM | Past week of competitor product, pricing, marketing and hiring news |
| Monthly expense summary | 1st of month | Gmail invoices and receipts into a CSV and an HTML dashboard |
| Daily content research | 7:00 PM | 3 trending topics with a summary and an angle each |

**Important:** scheduled tasks only run while the **app is open**. A missed run executes the next time the app opens.

---

## 8. New 2026 features (as on the page)

| Feature | What it does | Limits |
|---|---|---|
| **Dispatch** | Send tasks from the Claude mobile app to your paired desktop | Desktop must be on with Cowork running |
| **Computer Use** (research preview) | Claude controls mouse, keyboard and browser | **Last resort** after connectors and the browser extension. Asks permission for each new action type. Pro/Max only. Not reliable on long multi-step tasks |
| **Live Artifacts** | Mini apps that sync with data and update when it changes | Can be shared as a link by deploying with Netlify |
| **Sub-Agents** | Several Claude instances work on parts of one task, then one combines the results | Ask for a **plan first** (folders, each agent's job, final format) |

```mermaid
flowchart TD
    T["Big task"] --> M["Master Claude<br/>makes a plan"]
    M --> A1["Sub-agent 1"]
    M --> A2["Sub-agent 2"]
    M --> A3["Sub-agent 3"]
    A1 --> S["Master combines results"]
    A2 --> S
    A3 --> S
```

---

## 9. Industry playbooks

| Field | Pipeline | Example task |
|---|---|---|
| **Marketing** | Research (web) > Create (content skill) > Visuals > Schedule (Notion) | Find trending topics, score viral potential, write a LinkedIn post, thread, Instagram caption and email teaser for the best one, update the Notion calendar |
| **Finance** | Extract (Gmail) > Organise (CSV) > Visualise (HTML) > Deploy (Netlify) | Pull the month's invoice emails, extract vendor, amount, date and category, save a CSV, build and deploy a dashboard, share the link |
| **Operations** | Transcript (Fireflies) > Extract > Document (Notion) > Notify (Slack) | Pull a meeting transcript, extract summary, decisions, owned actions, open questions, risks, make a Notion page, post actions to Slack |
| **HR** | Brief > Draft > Save | Generate a job description from role, team, skills, salary range and tone, using your business-brain file, saved to the hiring folder |

---

## 10. Quick reference

**Setup checklist**
- [ ] Download Claude Desktop
- [ ] Create the `cowork-sandbox` folder
- [ ] Write `business-brain.md` inside it
- [ ] Write global instructions (under 150 words)
- [ ] Connect your core connectors
- [ ] Turn on memory under Capabilities

**Safety practices**
- Never give root or full-computer access.
- Deny permanent deletion until you are confident.
- Review all output before sending or publishing.
- Test Computer Use on low-stakes tasks first.
- Keep a **task log** in the sandbox as an audit trail.

**6-part prompt template**

| # | Part | What to write |
|---|---|---|
| 1 | Context | Your role and project, plus the business-brain file |
| 2 | Task | One clear action (extract, create, analyse, summarise, build) |
| 3 | Input | Where the data is (file path, Gmail search, URL, pasted text) |
| 4 | Format | Output type (Markdown, CSV, HTML, bullets) and word limit |
| 5 | Destination | Where to save it, and show the result in chat |
| 6 | Review checkpoint | "Show me a plan before anything irreversible" |

Simple tasks need 2 or 3 parts. Unattended automations should use all 6.

**Troubleshooting**

| Problem | Likely cause | Fix |
|---|---|---|
| Runs very slowly | Too many connectors loaded | Disconnect ones you do not need |
| Different result each time | No skill file | Build a skill to lock the output |
| Runs out of tokens mid-task | Long session or too many connectors | New window, disconnect extras, switch to Sonnet |
| Connector stops working | Sign-in expired | Settings > Connectors > re-authorize |
| Quality drops mid-session | Context rot | New window, summarise context |
| Edited the wrong file | Wrong working folder | Confirm the sandbox is selected |
| Scheduled task did not run | App closed or computer asleep | Runs when the app next opens |
| Computer Use unreliable | Still a preview | Smaller steps, use a connector if there is one, add review checkpoints |

**Golden rule:** if the result is bad, find the **structural cause** (wrong tool, session too long, no skill) before re-running.

---

## Key takeaways

1. **Cowork acts, Chat talks.** Use Cowork when the job touches files, apps or schedules.
2. **Brief with Outcome, Format, Deadline, Destination.**
3. **Sandbox first:** one folder, no permanent deletion, review before sending.
4. **Keep context lean:** `business-brain.md` plus short global instructions.
5. **Prototype 3 times, then codify** the best version into a skill.
6. **Plugins and slash commands** package skills and connectors for a role.
7. **Schedules need the app open.** Test each task manually first.
8. **Most failures are structural, not random.** Fix the setup before retrying.
