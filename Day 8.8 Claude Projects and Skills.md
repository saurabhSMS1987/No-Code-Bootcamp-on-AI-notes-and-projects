# Day 8.8: Claude Projects and Skills

Revision notes on Claude Projects and Skills, a companion to Day 8 (AI Tools 1). Written in simple words with real-world examples.

> **Source:** the course's companion page (https://claude-project-ai.netlify.app/). Plan limits and figures are **as stated on that page**, which says its plan details come from a research note and may be out of date. Check Claude's own pages before relying on them.

---

## 1. The big idea (one minute)

- **A Project holds context.** It is a "working room" where Claude already knows your client, files, rules and tone.
- **A Skill holds process.** It is a saved set of steps so Claude does a job the **same way every time**.
- Together they stop you re-explaining everything and make results more consistent.

```mermaid
flowchart LR
    P["PROJECT<br/>what Claude knows<br/>(instructions, files, history)"] --> R["Consistent, professional result"]
    S["SKILL<br/>how Claude does a job<br/>(repeatable workflow)"] --> R
```

| Use | When |
|---|---|
| **Project** | you want Claude to remember brand, files, audience and decisions for one piece of work |
| **Skill** | you want a process repeated identically each time |
| **Project + Skill** | the best set-up for professional work: context plus process |

**Real-world picture:** a Project is a client's folder on your desk. A Skill is the checklist you follow every time you prepare that client's monthly report.

---

## 2. Claude Projects (the context layer)

**What it is:** a persistent workspace that ties **instructions, knowledge files and conversations** to one area of work.

| Part | What it does |
|---|---|
| **Custom Instructions** | set role, audience, tone, rules and what to avoid once. Applied automatically |
| **Knowledge Base** | upload brand guides, PDFs, briefs, CSVs, Word files, or connect Google Drive |
| **Conversation history** | chats are grouped inside the Project, so context does not leak and decisions are easy to find |
| **RAG mode** | when files get too big, Claude fetches only the relevant pieces instead of loading everything |

**Good for:** ongoing client work, content teams that need a consistent brand voice, researchers who reuse documents, course design, team knowledge bases (Team and Enterprise), personal productivity.
**Not ideal for:** one-off tasks, jobs where Projects need to talk to each other, and free users with more than five active workstreams.

**Example:** a marketing freelancer makes one Project per client. Each has the client's brand guide and a two-line instruction ("friendly, no jargon, always end with a question"). Every chat inside it already sounds like that client.

---

## 3. Claude Skills (reusable workflows)

**What it is:** a small instruction package that teaches Claude to do **one job consistently**. Install once, use across Projects. It can trigger automatically or by a slash command.

- **Official pre-built Skills:** Enhanced Excel, Professional Word Document, PowerPoint Generation, PDF Creation.
- **Custom Skills:** built from a `SKILL.md` workflow file, usually zipped and uploaded under **Customize, then Skills**.
- **Auto-trigger:** Claude matches your task to a Skill's **description**, so a specific description triggers better. **The description is the trigger.**
- **Slash commands** force a Skill, for example `/humanizer` or `/fact-checker`.

| Skill | Type | Use |
|---|---|---|
| Enhanced Excel | official | spreadsheets, formulas, analysis |
| Professional Word Document | official | business documents, templates, reports |
| PowerPoint Generation | official | decks, training modules, executive summaries |
| PDF Creation | official | handouts, checklists, printable guides |
| Humanizer | community, needs review | makes stiff AI text sound warmer |
| Fact-checker | business quality | a review layer, **not** a replacement for checking sources |
| Skill Creator | builder | describe a workflow and Claude builds the Skill |
| Learnings.md pattern | concept | log corrections so quality improves over time |

**Warning:** many community Skills are poor quality and can fail silently. Prefer official or trusted ones, and review the output.

---

## 4. Set-up playbook

```mermaid
flowchart TD
    A["Open Settings before you start"] --> B["Turn ON 'Code execution and file creation'"]
    B --> C["Check Customize, then Skills shows your Skills"]
    C --> D["Start with a trusted official Skill"]
    D --> E["Keep human review for external, legal,<br/>financial, HR or strategic work"]
```

**Troubleshooting**

| Problem | Likely cause | Fix |
|---|---|---|
| Skills do not appear | Code Execution is off | turn it on under Settings, then Capabilities |
| Skill did nothing | vague description or wrong trigger | use a slash command or improve the description |
| Project "forgot" things | you chatted outside the Project | open the chat from inside the Project |
| Generic output | no Project instructions or files | add a short brand or context guide and rerun |

---

## 5. Demo ideas

| Demo | What to show | Best for |
|---|---|---|
| **Live Skill creation** (main wow) | describe a repeated workflow, Claude interviews you, drafts `SKILL.md`, tests and packages it | builders |
| **Project as full-time context** | upload a brand guide, add two lines of instructions, compare results inside and outside the Project | beginners |
| **Humanizer before and after** | robotic copy, then the Skill, side by side | non-technical staff |
| **Deep Research Skill** | a business question answered with parallel research and a recommendation | leaders |
| **Learnings.md** | corrections are stored so the Skill improves | advanced users |

---

## 6. Free vs paid (as on the page)

| Area | Free | Paid |
|---|---|---|
| Projects | up to 5 | unlimited on Pro, shared Projects on Team and Enterprise |
| Skills | works if Code Execution is on | adds sharing, provisioning, heavier use |
| Models | Sonnet (per the note) | adds Opus and more capacity |
| Usage | lower message limits | higher limits and priority |
| Privacy controls | limited | data-privacy opt-out controls |
| Advanced work | demos and light workflows | research, Claude Code, add-ins, teams |

**Message of the page:** free is enough to **learn**. Pay for **scale, privacy and throughput**.

---

## 7. Honest limits

- Free plan caps at **5 Projects** (archive old ones or upgrade).
- Message limits can interrupt long work. Workarounds: new chats inside a Project, off-peak use, and editing your last message instead of sending many corrections.
- Projects **do not share context** with each other. That protects privacy, but you must copy material across by hand.
- Skills need **specific descriptions** covering task, input, output and trigger.
- **Human review** before use for HR, finance, legal, compliance, client delivery, public marketing and strategy.

---

## 8. Prompts by department (RCTFC, used inside a Project)

| Department | Example task | Guardrails |
|---|---|---|
| HR | job description and interview scorecard | no discriminatory language, no invented benefits, flag for HR or legal review |
| Sales | prospect brief, outreach email, follow-up | no made-up facts or ROI claims, review before sending |
| Marketing | campaign brief, 10 content angles, claim-risk review | flag claims that need proof |
| Finance | variance analysis and management note | no invented numbers, separate facts from assumptions, no investment, tax or legal advice |
| Operations | SOP, process improvements, RACI snapshot | do not assume tool access or approval authority |

**Prompt bank on the page:** a Project Setup prompt (drafts custom instructions, up to 500 words), a Skill Idea Finder (scores repeatable tasks as Skill candidates), a Skill Description Writer (short, detailed and slash-command versions, ideally under 120 words), and a Project + Skill workflow prompt (splits what goes in instructions, files, the Skill and your routine).

---

## Key takeaways

1. **Project = memory and context. Skill = repeatable process.** Use both.
2. Turn on **Code execution and file creation** or Skills will not work.
3. A Skill's **description is its trigger**. Make it specific.
4. Start with **official Skills**. Be careful with community ones.
5. Make a **separate Project per client or workstream**.
6. Free is fine to learn. Paid gives more Projects, models, usage and privacy controls.
7. Humans stay responsible for final HR, finance, legal and client work.
