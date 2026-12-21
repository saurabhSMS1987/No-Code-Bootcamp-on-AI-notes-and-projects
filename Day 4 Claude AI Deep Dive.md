# Day 4 Notes: Claude AI Deep Dive

**Session:** 31 May, Day 4: Claude AI Deep Dive
**Note:** Limits, file sizes and plan details change often. Check claude.ai for current numbers.

---

## 1. Why prompting matters

- Behind Claude is a **brain** (the LLM). You give it input, it gives output. **Better input gives better output.**
- A web page like Wikipedia reads the same for everyone. An AI can explain the same idea differently depending on who you say you are.
- **Session demo:** "Explain photosynthesis as a 5-year-old" and "Explain photosynthesis as a research scientist" gave very different answers. The second one went into the chemical equations.
- Why it works: an LLM predicts the most probable next token. Adding a role or audience changes those probabilities. It does not just match keywords.
- **Normal user vs. experienced user:** a normal user types "write an email to my manager." An experienced user gives the AI what it needs and uses AI for real work.

---

## 2. What is prompt engineering

- **Prompt engineering** is how you word your input to the AI: the role, the instructions, the examples.
- It mattered most in 2023-24. Early AI was like a **child**: very literal, and it followed your exact words. People even got high-paying jobs just for writing prompts.
- It is still useful, but today's models are much smarter. The session's estimate: good prompting makes about a **20 to 30% difference**, not a complete change.

## 3. What is context engineering

- **Context engineering** means giving the AI the **whole situation**, not just a good sentence. In modern AI, the AI also gathers context itself:
  - It **asks you clarifying questions**.
  - It **searches the web**.
  - It reads your apps through **connectors** (Gmail, Calendar).
- **Example:** an email saying "tomorrow is a holiday" makes people ask why. Add "because of the IPL final" and it makes sense. More context gives a better answer.
- **Another example:** "write a sick-leave email" gives a generic email. Add "I live in Delhi, it is a heat wave, I work at X" and the email fits your case.

```mermaid
flowchart LR
    P["Prompt engineering<br/>How you word the request"] --> C["Context engineering<br/>Role + situation + web + apps<br/>+ AI asking you questions"]
    C --> O["Better, more relevant output"]
```

- **Not the same as the context window.** The context window is the AI's memory size in tokens. Context engineering is about giving the right information.

---

## 4. Missing or failure prompts

When a prompt is missing one of these, the AI guesses.

| Missing | What goes wrong | Example |
|---|---|---|
| **No role** | The AI answers like a neutral assistant. No depth or expertise. | "Analyze this stock" vs. "Analyze it as a trader at Goldman Sachs" |
| **No format** | You get the AI's default layout. Often too long or the wrong shape. | An essay when you wanted a subject line plus 3 short paragraphs |
| **Missing context** | The AI invents a plausible background, often wrong for you. | A generic email that ignores the late delivery and the absent VP |
| **No constraints** | Wrong tone, length or emphasis. You get the right idea, said the wrong way. | An email that over-apologizes and promises compensation |

- **Role example:** a generic human vs. a trained mathematician, or a junior vs. a senior developer at a big company. The persona changes tone and what the AI is willing to claim.

---

## 5. The RCTFC framework

```mermaid
flowchart LR
    R["R: Role<br/>Who is the AI being?"] --> C["C: Context<br/>What is the situation?"]
    C --> T["T: Task<br/>What exactly do you need?"]
    T --> F["F: Format<br/>How should it look?"]
    F --> K["C: Constraints<br/>What is non-negotiable?"]
```

| Letter | Meaning | What to write | Example (supplier email) |
|---|---|---|---|
| **R** | Role: who the AI is being | Expertise and seniority | "Act as a senior account manager with 10 years of B2B experience." |
| **C** | Context: the situation | Background, stakes, environment | "We met the supplier on Monday. Delivery is 3 weeks late. The VP of Operations was absent and can escalate." |
| **T** | Task: what you need | One clear deliverable. Do not mix tasks. | "Write a professional follow-up email to the supplier's procurement team." |
| **F** | Format: how it looks | Structure, length | "Subject line, 3 short paragraphs, professional sign-off, under 200 words." |
| **C** | Constraints: non-negotiables | Tone, limits, do-nots | "Acknowledge the delay without over-apologizing. Do not promise compensation. Keep a confident, partnership-first tone." |

**Tips from the session**
- The order is **suggested, not required**.
- Use it for the **first prompt** of a chat. You do not need it for every follow-up.
- Without a clear task, the AI gives you something nearby, like a summary, list or plan, when you wanted an email.
- It helps most when working through the API later.
- You can also set standing instructions in Claude, so it asks for goal, role, context and action before it starts.
- You can ask Claude to write a good prompt for you. Prompting is not that hard.
- The session also shared a prompt library with ready-made templates.

---

## 6. Bad vs. good prompt (RCTFC)

**Bad prompt:** "Write a follow-up email about the delayed delivery."
- Result: a generic, polite, too-long email. It does not mention the VP. It opens with "I hope this email finds you well." You spend about 15 minutes fixing it.

**Good prompt (RCTFC):** the role, context, task, format and constraints above.
- Result: a precise, ready-to-send email with the right tone and length that addresses the real situation. You only check the names and dates (about 2 minutes).

**Live demo:** the same task was run both ways, side by side.
- The vague prompt needed many follow-ups ("also mention the VP was absent"), which added messages and **wasted tokens**.
- The structured prompt gave a clean email in one go.

---

## 7. Claude as your work partner

You can feed Claude real files, not just text.

| Input | Types | Tips |
|---|---|---|
| **Documents** | PDF, DOCX, text, HTML, EPUB, JSON | Best under about 100 pages. Up to 20 files per chat. |
| **Data files** | CSV, Excel | Export Excel to **CSV**. It uses fewer tokens. About 30 MB per file. |
| **Images** | JPEG, PNG, GIF, WebP | Charts, dashboards, whiteboards, mockups, photos. |

**Demo: summarize a 138-page company financial statement (Nestle).**
- Claude first asked clarifying questions: who is the summary for, and what knowledge level?
- It then read the file in steps and gave the summary as an interactive artifact.
- The session used the **Usage** meter to show cost: a text summary moved it only a little. Asking for an Excel file made it jump.

**CSV vs. XLSX (why file type matters)**
- A small CSV was about **12 bytes**. The same data as XLSX was about **5.7 KB**.
- Claude builds XLSX and PDF files by **writing Python code**, so the output is much longer and costs more tokens.
- XLSX is not bad. It keeps formatting and formulas. Use CSV when you do not need them.
- Input and output both affect token use. Excel, PowerPoint and PDF outputs use more.

**Long chats:** Claude may show "compacting conversation" to save context.

**What Claude cannot do (as taught)**
- It **cannot create images or videos natively.** Asked to draw a flying dog, it made an **SVG** (a code-based drawing). ChatGPT produced a real image directly.
- It **cannot name people in photos.** Shown an RCB cricket team photo, it described it but would not identify the players. This is a Claude rule, so every model follows it.

---

## 8. The agentic loop in Claude

When Claude works on a task, it does not just answer once. It loops:

```mermaid
flowchart LR
    A["Gather context<br/>Read files, ask you questions, search"] --> B["Take action<br/>Write, edit, build"]
    B --> C["Verify the result"]
    C --> A
    C -.-> D["You steer:<br/>add context or correct"]
    D --> A
```

- **What we saw:** with the 138-page PDF, Claude read the first 10 pages to understand the document. It then picked the pages with the numbers it needed, not every page. After that it wrote the summary.
- **Why it is useful:** it saves effort and tokens versus reading everything blindly.
- The same loop powers Claude Code and Cowork.

---

## 9. Claude artifacts

- An **artifact** is a **tool, page or file that works**, shown in its own panel. It is more than text in a chat.

| Chat response | Artifact |
|---|---|
| Text you read and close | A working tool, page or file |
| Lives only in the chat window | Opens in its own panel |
| You copy it elsewhere to use it | You can edit, download or publish it |
| For analysis, drafts, answers | Interactive, can be shared |

- **Demo 1:** a gym plan. Claude asked follow-up questions (days, equipment, time), then built a 5-day plan page. A slider was added to mark progress.
- **Demo 2:** a professional campaign brief webpage, then a "key risks" section, then a Kanban board tab. Each time Claude edited the existing file (for example "+34 lines, -1 line"), not rebuilt it.
- **Demo 3:** a small game, built in one go.
- Find them under **Artifacts** in the sidebar. Free users get them too.
- ChatGPT gave only a Markdown text block for the same request.

**Limits (as taught)**
- A simple HTML artifact is **static**. It has no database, so it cannot refresh live data or save user input.
- For live data, saved progress, logins or tracking students, you need a **full application** (covered in a later month).

---

## 10. Web search vs. research mode

| | Web search | Research mode (deep research) |
|---|---|---|
| **What it does** | Looks up current information from the web | Plans, visits many sites, cross-checks, writes a full report |
| **Time** | Fast | Can take around 30 minutes |
| **Token use** | Moderate | Heavy |
| **Good for** | Quick current facts | Deep topics, long reports |

- **Web search off:** asked "What is Hermes?", Claude gave several meanings (Greek god, fashion brand, an AI model) and missed the newer Hermes Agent tool. It had no web access.
- **Web search on:** asked for the biggest AI updates of the last month. Claude asked clarifying questions (purpose, output style), searched about 8 sources, and grouped the results by company.
- **Research mode demo (Haiku):** Claude asked 3 more questions, then started a large multi-source search. Usage jumped from about 30% to 66%, so the session stopped it.
- **Tip:** for niche or restricted work (for example only your own 20 PDFs), upload the files and **turn web search off**.
- Deep research may not be available on the free plan.

---

## 11. The artifact workflow

```mermaid
flowchart LR
    A["1. Describe<br/>what you want"] --> B["2. Artifact appears<br/>in the side panel"]
    B --> C["3. Iterate<br/>ask for changes in chat"]
    C --> D["4. Publish and share<br/>link or file"]
    C --> C
```

- Every update saves a **version**, so you can go back.
- **Publish in Claude:** gives a link anyone with it can open. The session said Claude's publish link is always public, with no access control.
- **Download:** artifacts can be saved as an **HTML file**, which you can host yourself.
- Ask for changes in small steps. Claude edits the file and shows the lines changed.

---

## 12. How to use Netlify (make an artifact live)

Use this to give your HTML artifact a normal link for your team or clients.

1. In Claude, **download the artifact as an HTML file.** If you get a `.tsx` file, ask Claude: "Give me an HTML file."
2. Go to **netlify.app** and sign in (for example with Google).
3. **Drag and drop** the HTML file onto Netlify.
4. When asked, **rename the file to `index.html`**. Otherwise the page will not show.
5. Click **Deploy.** You get a live link.
6. Optional: open **Project configuration** and change the site name for a nicer link.

**Good to know**
- The basic plan was described as free, with no expiry on small HTML sites. Always save your HTML file too.
- A quick alternative is a drop-an-HTML-file site that needs no sign-in. Its links last about **1 hour** on the free option.
- **"Page not found" fix:** make sure the file is HTML (not TSX) and named `index.html`.
- **Safety:** a plain HTML page is static, so there is little to hack. But **anyone who has the link can open it.** Do not put private data in it.
- **Real-world use:** share a quick proof of concept (POC) or a campaign brief with a client as a link, not a long document.
- Python or Java apps are not hosted this way. They need a different setup, covered later.

---

## 13. The 6 types of artifacts Claude can build

| # | Type | What it is | Example |
|---|---|---|---|
| 1 | **HTML web apps** | A working web page | Gym plan page, campaign brief |
| 2 | **Charts and graphs** | Visual data views | Balance sheet charts from the financial statement |
| 3 | **React interactive dashboards** | Interactive screens with controls | A dashboard with sliders and tabs |
| 4 | **Markdown documentation** | Formatted written documents | Guides and notes |
| 5 | **Downloadable files** | Word, PDF, Excel files | The Excel summary and two-page PDF |
| 6 | **Mermaid diagrams** | Flowcharts and diagrams written as code | A process flowchart |

Other ideas the session showed: games, quizzes and surveys, productivity tools, templates.

---

## Key takeaways

1. **Better input gives better output.** Role and audience change the answer.
2. **Prompt engineering** is wording. **Context engineering** is giving the whole situation. Modern Claude also asks you questions and searches for context.
3. Prompts fail when the **role, format, context or constraints** are missing.
4. **RCTFC:** Role, Context, Task, Format, Constraints. Use it for the first prompt.
5. Feed Claude real files. Prefer **CSV over Excel** for data going in. Excel and PDF outputs cost more tokens.
6. Claude **cannot generate images** and **will not name people in photos**.
7. The **agentic loop** is gather context, act, verify, repeat.
8. **Artifacts** are working tools. Workflow: describe, preview, iterate, publish.
9. **Web search** is for quick facts. **Research mode** is slow and token-heavy.
10. **Netlify:** download HTML, drag and drop, rename to `index.html`, deploy.
11. Simple HTML artifacts are **static**. Live data and logins need a real app.
