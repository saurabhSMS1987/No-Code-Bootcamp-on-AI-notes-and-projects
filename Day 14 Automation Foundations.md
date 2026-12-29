# Day 14: Automation Foundations (Automation, AI Automation and Agents)

*11 July. Revision notes in simple words, with real-world examples.*

---

## The big picture

Until now we **used** tools that others built. From today we start **building** our own. Before building, one idea has to be crystal clear: there are **three levels of automation**, and people mix them up all the time.

```mermaid
flowchart LR
    A["1. Simple automation<br/>fixed steps, no brain"] --> B["2. AI automation<br/>a brain is one step in the flow"]
    B --> C["3. Agentic automation<br/>an agent with a brain, memory and tools<br/>decides its own next step"]
```

| Level | One-line meaning | Everyday picture |
|---|---|---|
| **Automation** | Same input gives the same output, every time | A vending machine |
| **AI automation** | Same flow, but an AI writes or decides at one step | A form that gets a personalised reply |
| **Agentic automation** | The AI chooses which tools to use and when | An intern you give a laptop and tasks |

**Teaching rhythm:** about 15 to 20 minutes of teaching, then 5 minutes of doubts, so every concept lands before the next one.

---

## 1. Foundations and 2026 Landscape

- **Today's goal:** understand **automation, AI agents and agentic AI** in depth, because the landscape has changed a lot in the last 6 to 8 months.
- **Claude** (its chat app, **Claude Cowork** and **Claude Code**) has changed how people work and gets most of the attention now. **n8n** was the big hype about 6 months ago. Both matter, so we will learn the ideas with **n8n and Claude**, and use other tools when needed.
- **Why the concepts matter more than the tool:** the same ideas apply to every automation product. For example, **Power Automate** (common in Microsoft-based companies) has triggers, actions and recurrence too, and its "create" screen offers instant, scheduled and describe-to-design flows. Master the concepts once, and you can switch tools easily.
- **Why it is urgent:** a market slide shown cited about **$207 billion** of AI agent software spend in 2026 (up about 140%) and a Gartner estimate that about **15% of day-to-day work decisions** will be made autonomously by 2028. Treat the figures as indicative and verify them live.
- **A useful comparison:** not knowing Excel was fine in 1995 but not by 2010. The internet followed the same curve, but AI is moving **much faster**. Agentic AI is moving from "nice to know" to "expected to know".
- **Still coming:** RAG and MCP are taught inside the automation classes, with practicals.

---

## 2. What is automation?

> **Automation = using technology to carry out a predefined, repeatable sequence of steps, without a human doing them by hand each time.**

**Properties**
- It follows **fixed rules**: *if X happens, do Y*.
- It is **deterministic**: step A, then B, then C. The same input always gives the same output. Send "hi" and you always get "hello".
- There is **no judgment**. Simple `if` or `switch` conditions are allowed, but nothing is decided beyond them.
- It is great for **simple, repeatable, predictable** work, and it is still more important in daily business than most AI.

**Examples**
| Example | Why it is automation |
|---|---|
| Vending machine: press B4, get the same chips every time | fixed rule |
| Coffee machine: press Americano, get Americano | the same output for the same button |
| A 7 AM alarm | a clock trigger |
| A TV that opens when you press the button | it doesn't care about the weather |
| Signup OTP on a website | code sends and verifies it, no human in the back |
| "Thank you" message after a form | a trigger plus an action |

**Any piece of code you write is, in a way, an automation.**

### Demo in n8n (no brain at all)
1. Add a **manual trigger**, then a **Gmail "send" node** that emails yourself with the subject "Hello from my automation 1".
2. Click run: one email arrives.
3. Add a second identical node and run again: **two emails** arrive.
4. Nothing changes between runs. Whatever you set is exactly what you get (an OTP or a login code works the same way).

Tools like Claude also run many such fixed automations in the background.

---

## 3. Dual Apps

**Problem:** the instructor has **two Claude accounts**, a professional one and a personal one, and wanted both on the same Mac without logging out and in all the time.

**What "dual apps" means:** running **two separate copies (instances) of the same app on one device**. Phones offer this in many places. A Mac doesn't make it easy.

```mermaid
flowchart TD
    A["One Claude app on the Mac"] --> B["Normal start<br/>uses data folder 1<br/>professional account"]
    A --> C["Start from the terminal<br/>with a different data folder<br/>personal account"]
    B --> D["Both run side by side"]
    C --> D
```

**The idea:** the app keeps your login and data in a folder. If you start it **pointing at a different folder**, it behaves like a fresh install with its own account. One command in the terminal starts the second copy. Look up the exact command for your operating system and app (it is easier on Windows, and the same trick works for apps like VS Code).

**Other ways to do the same thing**
- Log out and log in to the other account each time (slow).
- Use a **browser guest profile**, a different browser profile, or another browser for the second account.

**Useful fact:** Claude's desktop app now **combines Chat and Cowork** in one place, with a **Scheduled** section in the sidebar (used in section 6).

---

## 4. Trigger → Action → Output

Every automation has these three parts:

```mermaid
flowchart LR
    A["Trigger<br/>what starts it"] --> B["Action<br/>one or many steps"] --> C["Output<br/>the final result"]
```

**Example: a Google Form**
```mermaid
flowchart LR
    A["Person submits a Google Form<br/>(trigger)"] --> B["Row saved in Google Sheet<br/>(action)"]
    B --> C["Thank-you email sent<br/>(output)"]
```

- **Trigger:** pressing *Submit*. Other triggers: a button click, a schedule, a new email, a chat message.
- **Action:** one or **any number** of steps (save to a sheet, update a CRM, and so on). Google Forms and Google Sheets connect by default.
- **Output:** the final result (an email). Some automations don't have an output, they only collect or log the data.
- **Daily-life version:** wake up, brush teeth, get ready, go to office. Fixed steps in a fixed order.
- It always runs **left to right**, from the trigger to the end.

---

## 5. Trigger → Tool → AI call (LLM call) → Tool → Output

This is **AI automation**.

### Why we needed it
Take a doubt sheet where each person writes a name, email and doubt, and you must reply with a **personal answer**. Fixed rules can't write that, because the output is **fuzzy, not fixed**.

- **Before AI (pre-2022):** a **human brain** sat in the middle. The automation would stop, a person would read each row, write the reply, and send it.
- **Now:** an **artificial brain** (an LLM call) can take that seat. It is cheap and effective.

```mermaid
flowchart LR
    A["Form submitted<br/>(trigger)"] --> B["Save in Google Sheets<br/>(tool)"]
    B --> C["LLM call writes the reply<br/>(the brain)"]
    C --> D["Send the email<br/>(output)"]
```

**Two ways to picture it**
- **Simple automation:** fixed steps only.
- **AI automation:** the same flow, but **wherever a brain was needed, we use AI.**

**Keep in mind**
- The flow is **still linear and runs left to right**. The tools **always** run, in the same order. Only the AI step produces fuzzy text.
- You can still add `if` or `switch` conditions, and you can still keep a **human in the loop** to check the reply.
- A **tool** is any application: Gmail, Google Calendar, Sheets, a calculator, and so on. There can be any number of them.
- **The AI is only a brain.** It has no hands and no memory.
- Automation tools like **UiPath** can also use a brain. Automation can contain AI, and later, agents.

### Demo in n8n
1. A **Gmail node** reads a new email.
2. An **AI node** ("Message a model", using Claude Haiku) writes a reply from the email. n8n offered free Anthropic credits (about $5) to try it.
3. A **Gmail node** sends the reply. The reply is far better than any fixed text, which a simple automation could never give.
4. Next, add **Google Calendar** nodes ("get availability" or "get many events") **before** the AI node.
5. Pass their output into the AI prompt: *"Below is my availability. If I am free, suggest time slots this week between 2 and 4 PM."*
6. Run it. The email arrives with **real free slots** taken from the calendar.

### The limit
- The AI **cannot call a tool by itself.** It can't go back to your calendar, fetch more emails, or search the web. You decide which tools run, and **they always run**.
- Want a Google Sheet's data too? You must add that node and pass each data point.
- Even with a web search or Wikipedia tool, you would need to design the whole flow: ask the AI what to search, run the search, then send the results to **another AI call** to summarise.

---

## 6. Create a scheduled task

A scheduled task is an **automation whose trigger is the clock**, with a brain inside.

### In the Claude desktop app
1. Open **Scheduled** in the sidebar and create a **new task** (set it up manually).
2. Write the prompt, for example *"Summarize my calendar and tasks for the day."* (a daily briefing).
3. Pick the **frequency**: hourly, daily, weekdays, weekly, or manual.
4. Pick the **model** and the approval mode (ask first, default, or skip approvals).
5. Save. *Daily at 9 AM* means it runs **every day at 9 AM**.

```mermaid
flowchart LR
    A["Clock: every day at 9 AM<br/>(trigger)"] --> B["Claude runs the prompt<br/>(brain + connectors)"]
    B --> C["Reads Calendar and Gmail"]
    C --> D["Daily briefing<br/>(output)"]
```

**What to notice**
- The **trigger is fixed** (the time). Because Claude is inside, the run can also **decide**, such as whether to search the web, check the calendar, or draft a reply.
- It needs **connectors** (Google Calendar, Gmail) to reach your data. Without them, it can only work with what it has.
- Other prompt ideas: *"Summarize and draft replies to my emails"*, *"Check my calendar and email, and draft a reply to the user."*
- A **schedule trigger** also exists in n8n, next to the manual button and form triggers.

---

## 7. What is Agentic Automation?

### First, what is an agent?
An **AI agent** has:
1. **A brain** (an LLM),
2. **Memory** (it remembers the conversation), and
3. **Tools** (real applications it can use to take action),

and it **decides its own next step** based on what it finds, instead of following one fixed path.

**Think of an agent as an intern.** You give the intern a laptop (tools), a memory and a brain, and assign work. You **always review** what they produce.

**Spam example**
- *Automation:* "if the email has these keywords, move to spam". It misses context.
- *Agent:* reads the message, understands "this is not spam, I just like your videos", and decides better in real time.

### Where the tools sit
```mermaid
flowchart TD
    T["Trigger<br/>(a chat message)"] --> AG
    subgraph AG["AI Agent"]
        direction TB
        B["Brain (LLM)"]
        M["Memory"]
        B <--> M
    end
    AG <--> E["Email tool"]
    AG <--> C["Calendar tool"]
    AG <--> W["Wikipedia / web search tool"]
    AG --> O["Output<br/>(a reply, an email, a calendar event)"]
```

In AI automation, tools sit **outside** the brain and always run. In agentic automation, the tools are **part of the agent** and are **called on demand**.

### Demo in n8n: "a mini Claude"
Set up a **chat trigger** and an **AI Agent node** with:
- a **brain** (Claude Haiku),
- **memory** (simple memory of the last 5 to 10 messages, which is a small context window),
- **tools:** Google Calendar (get many events), Gmail (send message), Wikipedia.

| You say | What the agent does |
|---|---|
| "Get all my events for the next week" | calls **only the calendar tool** and lists the events |
| "Now send an email to [address] saying I need help with these meetings" | uses its **memory** (no need to call the calendar again), then uses the Gmail tool |
| "Get information about a person and email me the details" | calls **Wikipedia**, then the brain again, then **Gmail** |

- The log shows the brain being called more than once, with the tool used each time.
- **You didn't tell it which tool to use.** It decided.

### The agentic loop
```mermaid
flowchart TD
    A["You send a message"] --> B["Brain thinks"]
    B --> C{"Need a tool?"}
    C -->|"yes"| D["Call the tool"]
    D --> E["Read the result"]
    E --> B
    C -->|"no"| F["Give the final answer"]
```

Claude's own documentation describes the same loop: Claude evaluates, calls a tool, reads the result, and repeats until no more tool calls are needed. **Claude's chat itself is an agent.** Ask "summarize the FIFA results" and your message is the **trigger**. It searches the web with its tool, then replies (the **output**). It also has memory and connectors (Google Calendar, Gmail, n8n) through **MCP**.

### Human in the loop
**Agentic AI** means agents that **plan, take many steps, use tools, and check their own results, without a human approving each micro-step**. They **pause only when a real human approval is needed**.

Ways to add that pause:
- Write it into the agent's **system message**, such as "if anything about X is on my calendar, don't act."
- Use an approval step. In n8n: a **Gmail "send and wait for response"** node emails you **Approve / Disapprove** buttons, and the workflow **waits** until you click.
- The best place is **right after the AI writes its output and before it is sent.**

**Agent vs agentic AI:** an **AI agent** is the thing (brain, memory, tools). **Agentic AI** is using such agents to do work. A good picture is giving an assistant a **company phone, calendar and credit card** and letting them handle tasks.

---

## 8. Automation vs AI Agent

### Quick rule
- **Fixed rule → automation.**
- **Judgment → AI agent.**
- **Multi-step autonomy → agentic AI.**

All three are **automation**; they differ in how much freedom the brain has.

### Comparison

| | **Automation** | **AI agent** |
|---|---|---|
| Logic | rule-based | data-driven |
| Process | predefined | adapts based on what it finds (adaptive learning) |
| Task style | sequential | complex reasoning, keeps working in a loop |
| Decisions | limited | autonomous action |
| Changes | a person must edit the flow | can change course on its own |

### AI automation vs agentic automation

| | **AI automation** | **Agentic automation** |
|---|---|---|
| The brain | a step you call | the core of the agent |
| Tools | **you** choose which tools run, and they always run | **the agent** chooses, only when needed |
| Memory | none | yes |
| Repeat calls | cannot go back | can call tools again and again |
| Who does the heavy lifting | **you** design the flow | the agent plans |
| Good for | fixed, predictable flows needing smart text | open-ended tasks with changing needs |

```mermaid
flowchart TD
    A["New task"] --> B{"Are the steps always the same?"}
    B -->|"yes, no judgment needed"| C["Simple automation"]
    B -->|"yes, but one step needs smart text"| D["AI automation"]
    B -->|"no, the path depends on what it finds"| E["Agentic automation"]
```

**Email example**
- *Automation:* always replies "Thanks for reaching out." You may add conditions: sponsorship leads get "I'll get back to you", doubts get "I'll reply after the weekend".
- *AI automation:* a brain writes a good, personalised reply from the email.
- *Agent:* writes the reply **and** searches the web, checks your calendar, and sends the email if needed.

**Important points**
- **Don't use agents everywhere.** If a fixed flow does the job, keep it. Agents cost more and can be less predictable.
- **Brain only, no tool calling → AI automation. Brain + memory + tools → agentic automation.**
- **If the AI forgets everything, it is AI automation.** If it remembers, it is an agent.
- Always treat the agent like an intern: **review the work.**

---

## More to know

### How to design an automation
1. **Write down how you would do it manually** with pen and paper. Forget AI at first.
2. **Mark where a brain is needed**, and where only fixed steps are needed.
3. Use an **agent** where human-like judgment is required.
4. **Standardise templates** (for example, an HTML or PDF template for a daily report), and put the instructions into a Claude **skill** or the agent's prompt.
- For a team repeating the same report daily, hosting the workflow on n8n is usually better than buying many Claude subscriptions. The automation also runs **without your laptop being open**.

### Triggers and tools you will meet in n8n
- **Triggers:** manual button, schedule, form submission, chat message, and the **Gmail trigger** (checks for new mail about every minute).
- **Tools** have inputs, such as calendar ID, start time, end time and time zone. The agent fills them in from your sentence.
- **Files:** a PDF or an email attachment is a **binary file**. Use an **Extract from file** node to turn it into text the AI can read (an **HTTP request** node can fetch a file too). You open a file and read it, and the node does the same.

### Where to run n8n
- On **your own laptop**, on a **cloud subscription** (a short free trial first), or on a **server** such as a VPS (the instructor runs it on a Hostinger machine).
- The AI model usage itself is usually small, in the range of a few dollars a year for light use (a rough estimate).

### It is all code underneath
- n8n is a visual way of wiring code. An agent in n8n uses **LangChain** underneath.
- Gemini was asked for the same Gmail, calendar and Wikipedia agent in Python. It produced a workflow with the same parts: an LLM, simple memory, and Gmail, Calendar and Wikipedia tools. If you can code, you can do the same, and for a non-coder the drag-and-drop view is easier to understand.

### A tool having an API is not enough
- Software like AutoCAD has an API, but **having an API doesn't mean it has the API you need.** Claude can generate script files (such as LSP files), but you may need to load them into the software yourself.
- Check what the API can actually do before planning around it.

### In companies that block outside tools
- **Same concepts, different tools:** if your company only allows Microsoft tools, use **Power Automate**.
- If the company doesn't allow data to leave, start with internal-only use cases (Excel and the Microsoft world), or ask your manager for approval. Automating your emails needs access to your emails, like an intern who needs a login.

---

## Quick reference

| Question | Answer |
|---|---|
| Does it always do exactly the same steps? | **Simple automation** |
| Is a brain used at one fixed step? | **AI automation** |
| Does it pick its own tools and loop? | **Agentic automation / AI agent** |
| What starts every automation? | A **trigger** |
| What can the AI not do in AI automation? | Call tools or go back by itself |
| What does an agent have? | **Brain + memory + tools** |
| How to keep control over an agent? | **Human in the loop**, plus clear system instructions |

---

## Key takeaways

1. **Automation is fixed and deterministic.** Trigger → action → output, left to right.
2. **AI automation puts a brain into one step** where a human used to sit. The flow stays linear, and the tools always run.
3. **An agent = brain + memory + tools**, and it decides which tool to call, when, and how many times (the **agentic loop**).
4. **A scheduled task** is an automation triggered by the clock, with Claude or an agent doing the thinking.
5. **Treat the agent like an intern:** give it the right tools, clear instructions, and review its work (human in the loop).
6. **Don't use agents everywhere.** Pick the lightest level that does the job.
7. **The concepts work in every tool:** n8n, Claude, Power Automate and others.
8. **Next:** the n8n interface, nodes and triggers in depth, then RAG, MCP and bigger workflows.
