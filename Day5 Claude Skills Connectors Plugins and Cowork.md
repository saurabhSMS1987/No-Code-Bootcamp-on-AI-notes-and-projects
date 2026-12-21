# Day 5 Notes: Skills, Connectors, Plugins and Claude Cowork

**Session:** 6 June, Day 5: Claude Cowork + Claude Code
**Note:** Features, plan access and limits change often. Check claude.ai for current details. Claude Code itself is taught in the next session.

---

## The big picture (read this first)

Three building blocks, one idea each:

| Block | In one line | Analogy from the session |
|---|---|---|
| **Skill** | Written instructions for how to do a task | The step-by-step instructions on the back of a Maggi noodles packet |
| **Connector** | A link to an app, with a set of allowed actions | A key to a house where one room is locked |
| **Plugin** | Skills + connectors bundled for one role | A ready-made employee for a role |

```mermaid
flowchart LR
    S["Skills<br/>(instructions)"] --> P["Plugin<br/>(a role, e.g. Developer, Sales)"]
    C["Connectors<br/>(apps and actions)"] --> P
    B(("Claude brain")) --> S
    B --> C
```

---

## 1. Skill Creator in Claude

- A **skill** is a saved set of **written instructions** (a `skill.md` file) that Claude follows for one kind of task. It can also hold examples, templates and reference files.
- **Why it exists:** without a skill, you may take 10 messages to get a good email. A skill gets you the right style in one go. The aim is the **best output**, not only saving tokens.
- **Skill Creator** is a skill that comes built into Claude. Its job is to **create other skills**. Claude is basically saying: "I have a skill to learn new skills."
- Skills can be anything: writing, SEO, data analysis, coding, content creation.
- Skills are a **Claude concept**. They are not the same as ChatGPT GPTs or Gemini Gems, and not a function call.

**How Claude uses skills**

```mermaid
flowchart TD
    A["You send a prompt"] --> B["Claude reads each skill's description"]
    B --> C{"Does a skill match?"}
    C -- Yes --> D["Claude loads that skill's full instructions"]
    C -- No --> E["Claude answers with its own brain"]
    D --> F["Output follows the skill"]
```

**Rules to remember**
- Claude matches by **description, not by name.** Two skills with similar descriptions can cause the wrong one to be picked.
- **Call a skill yourself:** type **/** in the chat and pick it.
- **Skip skills:** write "don't use any skill," or turn the skill off under **Manage skills**.
- You can **edit, download, upload, replace or delete** a skill.
- You can use multiple skills at once.
- Some skills are built into Claude and hidden from the skills list (for example the one used to create plugins).

---

## 2. Create a skill to draft pathology emails for clients

**Goal:** a pathology lab wants every client email to have the right tone and structure, without 10 rounds of fixes.

**What was done in the session**
1. Asked Claude for a plain client email. It wrote a decent one, but only for that one request.
2. Typed **/** and chose **skill-creator**.
3. Prompted: "Create a skill to draft pathology emails to my client. Based on the above. Also search the internet for best practices."
4. Claude researched patient communication in healthcare, then built the skill. It wrote a `skill.md` with the user task, instructions, structure and output rules. It also added a reference file with **7 email templates**.
5. Saved the skill.
6. In a **new chat**, asked: "Write an email to my client for Mayank Pathology Services." Claude read the saved skill by itself and wrote the email in that style.

```mermaid
flowchart LR
    A["/skill-creator"] --> B["Describe the skill<br/>+ ask it to research"]
    B --> C["Claude writes skill.md<br/>+ templates"]
    C --> D["Save the skill"]
    D --> E["New chat: ask for an email"]
    E --> F["Claude auto-uses the skill"]
```

- **Tip:** Sonnet is enough for creating skills.
- **Why a skill beats a saved chat:** many people keep one chat bookmarked for "good emails." A skill does that job in any chat, and you can share it.
- A skill's contents are just text. You could paste them into ChatGPT, but there they would not be saved and reusable.

---

## 3. Resources for skills

- **Claude's official skills** are published on GitHub.
- **Community libraries** list a very large number of skills. The session mentioned about 1.6 million, with about 17,000 for legal work alone.
- Look for skills in your field, such as brand building, slide decks, marketing and finance.
- Inside any skill you will find `skill.md` plus optional reference files. It is only instructions.
- The class resource page links to these and is updated as new features come out.

---

## 4. Download and add skills

**Add a skill from a file**
1. Download the skill (for example a "slide deck builder").
2. Go to **Customize > Skills**.
3. Click the **+** button and choose **Add skill** or upload.
4. Done. It now shows when you type **/**.

**Write one yourself**
- In the same place, fill in **skill name, description and instructions**.
- **Example from the session:** a skill named "AI updates post" with the instruction "Do proper research on the web and write a LinkedIn post about the AI updates of the week."
- It worked, but the instructions were basic. Fix: choose **Edit with Claude**. Claude uses Skill Creator to improve it. You can also **Try in chat**, **Download**, **Replace** or **Delete**.

**Formats:** Claude prefers the `.skill` format. A plain `.md` file also works.

**Safety**
- **Check any skill from GitHub or a stranger before using it.** A bad skill could contain harmful instructions.
- Other AI tools do not all support skills. At the time of the session, ChatGPT and Gemini did not, and Perplexity did.

---

## 5. How to use the skill-creator skill in Claude

A quick recipe:

1. Start a chat. Type **/** and pick **skill-creator**.
2. Say **what the skill should do** and **who it is for**.
3. Add context: "Based on the above chat" or "Search the web for best practices."
4. Answer any follow-up questions.
5. Review the generated `skill.md`. Save it.
6. Test it in a new chat. If it is off, use **Edit with Claude** and repeat.

**Prompt template**
> Use skill-creator to build a skill that [does X] for [audience]. Research best practices online. Include a structure, output rules, and 3 to 5 example outputs.

- Make skill descriptions **specific and different from each other**, since Claude picks by description.
- Keep each skill to **one job**.

---

## 6. Connectors in Claude

**What:** a connector links Claude to an app (Google Calendar, Gmail, Slack, GitHub and more). Under **Customize > Connectors**.

**How it works**

```mermaid
flowchart LR
    U["You ask Claude"] --> C["Claude"]
    C --> K{"Connector on?<br/>Permission given?"}
    K -- Yes --> A["App's allowed actions<br/>(read, create, delete, send...)"]
    K -- No --> X["Claude cannot do it"]
```

- You **authorize** the app once. Then Claude can use the **tools (actions)** that app offers.
- Each connector has its own list of actions, split into **read-only** and **write** actions.
- Each action can be set to **needs approval** or **always allow**.
- The connector must be **switched on** in your chat. If it is off, Claude cannot see the app.

**Demo 1: Google Calendar**
- Connected the calendar and saw its list of actions (create, delete, respond to events).
- Asked: "Create a meeting for tomorrow at 3 PM to remind me to check how to create a Play Store app."
- Claude asked "Does the meeting sound good?", then created the event on the calendar.

**Demo 2: Gmail (the important lesson)**
- The default Gmail connector has **no "send email" action.** It can read and **create drafts** only.
- Asked to send an email, Claude created a **draft** instead and said it could not send. The draft appeared in Gmail.
- This limit comes from **Claude (Anthropic)**, not Google. You cannot edit a default connector to add it. A custom connector (MCP, taught later) is needed.
- **Lesson:** always read the tool list. Claude can only do what the connector allows. A good analogy is a house key where one room is locked.

**Other things to know**
- Anthropic builds the default connectors, not Google or Slack.
- Slack's connector can send messages. Databases (for example Postgres) can also be connected.
- Claude remembers the connection. Changing your Gmail password does not break it.
- No extra cost for connectors, but they **use tokens**.
- The default Gmail connector supports **one account**.
- Using a personal Claude with an office mailbox only works if your office allows it.
- If an app is **not listed**, you need an **MCP** (covered later). For now treat MCP as "a connector."
- With several connectors that do the same job (like three PPT tools), Claude either asks you or picks one. Treat it like an intern with three tools.
- ChatGPT, Copilot and GitHub Copilot also offer connectors.

**Skill vs. connector (for a PPT)**
- **Skill:** Claude creates the PPT using its instructions.
- **Connector:** Claude uses the PowerPoint app to create it.
- Connectors **cannot link to each other.** A **skill** can tie them together, for example "write this post, then create a calendar event."

---

## 7. Plugins in Claude

**Definition (from a student in class):** a plugin is a **group of skills linked to a group of connectors to perform a specific role.**

**Example: a developer plugin**
- Skills: coding, debugging, system design, front-end design.
- Connectors: GitHub, Slack, AWS.
- Instructions can tie them together: "when you debug, post to Slack," "when you design, host it on AWS."

```mermaid
flowchart TD
    subgraph Plugin["Plugin: Developer"]
        S1["Skill: Coding"]
        S2["Skill: Debugging"]
        S3["Skill: System design"]
        C1["Connector: GitHub"]
        C2["Connector: Slack"]
        C3["Connector: AWS"]
    end
    Plugin --> R["Acts like a developer"]
```

**Rules**
- Skills and connectors should be **relevant to each other.** A calendar connector makes no sense in a developer plugin.
- **The skills are the real power.** Access to Gmail or Slack is common to everyone. What makes a good developer is skill.
- Connectors in a plugin are the **same connections** you already made. A plugin does not get its own separate Gmail.

**How to use plugins**
- Type **/** and scroll. Plugins show up as role-based skills, for example equity research, operations, engineering, legal, product management, marketing, finance.
- Browse plugins in **Customize > Plugins**. Ready-made ones include data, sales, customer support and marketing.
  - **Sales example:** prepare me for my next sales call, turn call notes into follow-ups, review my pipeline for next steps.
- **Create your own:** ask Claude, for example "Create a plugin named X with my email-writing skill and the Gmail connector." Claude uses a hidden plugin-creator skill and produces a **zip file** you can add.
- Plugins first worked only in Cowork. They now work in Claude Chat, and were also seen on the free plan.
- You can also get plugins from outside. They are only skills and connectors packaged together.
- If a plugin mixes unrelated skills and connectors, the result will be poor.

**Real-world impact (session's explanation)**
- Companies hire skilled people who use tools. If you give Claude a role's skills and tools, you get a cheaper copy of that employee.
- The session linked this idea to the market reaction when Cowork launched, when Indian IT stocks fell sharply. It is the session's view, not a verified figure.

**Quick recap**

| | What it is |
|---|---|
| Skill | Written instructions |
| Connector | App connection with allowed actions |
| Plugin | Skills + relevant connectors for a role |

---

## 8. What is Claude Cowork

**Simple idea:** Cowork is **Claude with access to your own computer.** It is not a separate product. It is the same Claude brain, running through the desktop app.

**Why the web version cannot do this:** Claude on the web cannot reach your machine. You must upload files to it.

**Key concept: the terminal**
- Everything you click on a computer (like creating a folder) runs a **command** in the background.
- The **terminal** is a text window where you type those commands directly. The session called it "the god of the OS," because it can do anything on your machine.
- Examples: `ls` lists files and `cat` shows what is inside a file. You do not need to learn the commands. You only need to understand that **a terminal can control the whole machine.**
- **So:** Claude + terminal access = **Cowork** (and Claude Code).

```mermaid
flowchart LR
    A["Claude brain<br/>(online)"] --> B["Claude desktop app<br/>on your computer"]
    B --> C["Terminal commands"]
    C --> D["Your files, folders,<br/>local apps"]
```

**Demo**
1. Selected a folder on the computer (a "co-work" folder with 4 files).
2. Claude ran `ls` and saw the same 4 files, with nothing uploaded.
3. Asked: "Run an analysis on the files in the folder and create a one-page PDF."
4. Claude used **Python** to read the files, wrote the PDF, and saved it inside the folder.
5. It also created a new folder when asked. When told to delete files, it did, which is the **warning**: Claude can delete real files.

**The big shift (session's line):** "Earlier, you went to AI. Now AI comes to you."

**What changes vs. Claude on the web**
- No need to upload files. Claude works in the folder you choose.
- **Extra local connectors** appear, such as file system access, PDF viewer, PowerPoint control, Apple Notes, controlling Chrome, and Windows control.
- Your **skills, connectors and plugins are the same**, in sync with the web account.
- It uses the same artifacts and the same tools.

**Things to remember**
- **Paid plan only.** Cowork is not on the free plan.
- It **still needs the internet.** The brain runs online. Files and results are sent to Claude.
- Your **computer must be on.** If the laptop is shut, Cowork cannot run.
- It **asks permission** for each folder. It cannot touch folders you have not shared.
- **Be careful:** with terminal access, mistakes can delete or change real files. Share only the folder it needs, and keep backups.
- **Tokens still apply.**
- Cowork was built using **Claude Code**. Claude Code is the developer version of the same idea, covered in the next session.
- Organizations can also adopt Cowork, which the session described as helpful for non-technical staff.

---

## Key takeaways

1. **Skills = written instructions.** They give consistent, high-quality output and are reusable.
2. **Skill Creator** builds skills for you. Test and refine with **Edit with Claude.**
3. Claude picks skills by **description.** Use **/** to call one and "don't use any skill" to skip.
4. **Check skills from the internet** before you use them.
5. **Connectors = apps + allowed actions.** Read the action list. The default Gmail connector can draft but not send.
6. **Skills tie connectors together.** Connectors do not link to each other.
7. **Plugins = skills + relevant connectors for a role.** The skills are the real value.
8. **Cowork = Claude brain + terminal access on your computer.** It is not a separate concept.
9. Cowork needs a **paid plan**, **internet**, and **careful folder permissions**.
