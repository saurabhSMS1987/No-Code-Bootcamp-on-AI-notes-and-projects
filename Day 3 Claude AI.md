# Day 3 Notes: Claude AI

**Session:** 30 May, Day 3: Claude AI
**Note:** Plan prices, usage limits and model names change often. Check claude.ai before relying on them.

---

## 1. Search-grade AI

- Answers questions by **searching the web** and summarizing what it finds.
- Examples: Perplexity, Google AI Mode, Bing AI.
- **Example:** "What are the best laptops under $1,000 this month?" The tool searches, reads pages and gives you a summary.

## 2. Chat AI

- A **conversation** with an AI. You ask, it replies. You can keep going back and forth.
- Examples: ChatGPT, Gemini, Copilot, Claude.
- **Example:** "Help me write a polite email asking my landlord to fix the heater."

## 3. Work AI

- AI that **does the work** for you across files and apps, not just answers.
- Examples: Claude Cowork, Claude Code.
- **Example:** "Read these 20 invoices and put the totals in a spreadsheet."

```mermaid
flowchart LR
    S["Search-grade AI<br/>Finds and summarizes<br/>the web"] --> C["Chat AI<br/>Ask, get an answer,<br/>keep talking"]
    C --> W["Work AI<br/>Does multi-step tasks<br/>on your files and apps"]
```

---

## 4. Claude ecosystem

Anthropic built Claude. It was founded by former OpenAI people. Claude began as a tool for technical and coding work, then widened to general work.

```mermaid
flowchart TD
    B(("Claude brain<br/>(the LLM)"))
    B --> A["Claude Chat<br/>Ask and answer"]
    B --> D["Claude Code<br/>Writes code and files<br/>for developers"]
    B --> K["Claude Cowork<br/>Does work for you<br/>(non-developers)"]
```

| Product | What it does | Who it is for |
|---|---|---|
| **Claude Chat AI** | Conversation: questions, brainstorming, writing, analysis | Everyone |
| **Claude Code AI** | Writes code and creates files instead of just text | Developers and technical people |
| **Claude Cowork AI** | Works on your computer on your behalf | Non-developers |

- **Same brain, different jobs.** Think of one person who can cook, do office work and sleep. The brain stays the same. The job changes.
- Claude also works inside **Excel, Word and other Microsoft 365 apps**, and there is a **Claude Design** product for designing pages and prototypes. These are variations on the three main products.

---

## 5. Why AI assistants are becoming essential

- Emails, documents, research and planning used to take **hours**. With an AI assistant, they can take **minutes**.
- Let AI do the repetitive work. Spend your time where human judgment matters.
- **Example:** drafting a report summary and a reply email before a client call, in the time it takes to make coffee.
- **Session analogy:** using AI casually is like using a Swiss army knife only as a kitchen knife. You use about 5 to 10% of what it can do.
- Learn the **basics** (LLM, tokens, context window), not just one tool. If a smarter model from another company comes out in three months, the basics still apply.

---

## 6. ChatGPT vs. Claude

At the core, **both are AI assistants powered by an LLM**. Both companies are closed-source, so neither shares how it trains its models.

| | ChatGPT | Claude |
|---|---|---|
| **Maker** | OpenAI (launched Nov 2022) | Anthropic |
| **Session analogy** | A good general physician | A specialist doctor |
| **Strengths** | Fast replies, versatile, large ecosystem | Strong reasoning, handles long context well, good at analysis and structured output |
| **Best for** | Everyday tasks | Bigger, more complex problems |

- On a small, simple task, both do well. The session's view was that Claude gave better answers recently, and that this could change when a new model arrives.
- **Example:** both can write a short email. For comparing two long contracts, the session favored Claude.

---

## 7. Claude AI web interface

**Getting in:** go to claude.ai and sign in with Google or email. Then you see a welcome screen with a chat box.

**The chat box**
- **Type or speak.** The mic button turns speech into text. Voice mode is a separate feature for talking back and forth.
- **+ button:** attach files, photos or screenshots. Also add skills, connectors, plugins, research mode and web search.
- **Styles:** Normal, Learning, Concise, Explanatory, Formal, or your own custom style.
- **Model and effort picker:** choose the model, the effort level, and whether extended thinking is on. More effort gives more thorough answers, but it takes longer and uses your limit faster.

**Left sidebar**
- **New chat** and **Chats** (your history)
- **Projects:** a folder for related chats. You can add shared instructions and files that every chat in the project uses. Deleting a project does not delete its chats.
  - **Example:** one project per client, with that client's brand rules uploaded once.
- **Artifacts** (see section 9)
- **Customize:** skills, connectors, plugins (sections 10 to 12)

**Settings worth knowing** (these separate casual users from power users)
- **Profile and instructions for Claude:** tell Claude how you want it to behave in every chat. It acts like an extra part of the system prompt.
  - **Example from the session:** "Ask me for the goal, role, context and action before you start. Don't just agree with me." This stops the AI from being a people-pleaser. Keep it short.
- **Preferences:** theme, chat font, voice, notifications.
- **Account:** see where you are logged in and log out of devices you do not recognize.
- **Privacy:** location access (helps with local answers) and "Help improve Claude" (lets your chats be used for training). The session suggests turning training off, but still not sharing private or company data.
- **Capabilities:**
  - **Memory:** Claude saves long-term facts about you (for example, "always give code in Python"). It can take hours to show up. You can also **import memory** from another AI, such as ChatGPT, so Claude knows you from day one.
  - Toggles for artifacts, code execution, file creation and connectors.
- **Usage tab:** shows how much of your limits you have used.
  - **Session limit:** resets about every 5 hours, starting from your first message.
  - **Weekly limit:** a cap per week.
  - If you hit a limit on a paid plan, you wait or you add **usage credits** (extra money for pay-as-you-go use).
  - **Analogy:** like mobile data. Once it runs out you must wait for the reset or recharge.
- **Plans:** Free, Pro (about $20 per month, or $17 per month billed yearly in the session), Max (much higher usage), and Team (minimum 5 users, with admin controls and no training on your data by default).

---

## 8. Incognito in Claude

- The **ghost icon** near the top starts an incognito chat. It works like a private browser window.
- The chat is **not saved** in your history, **not added to memory**, and **not used for training** (per Anthropic).
- Closing the chat deletes it.
- **Example:** a one-off question you do not want to keep, like asking how to word a sensitive message.
- **Caution:** do not rely on it for personal or company secrets. Avoid uploading private details.
- ChatGPT's equivalent is called **Temporary chat**.

---

## 9. Artifacts in Claude

- Artifacts are **small apps or documents** that Claude builds while you chat.
- Examples: a simple HTML page, an interactive tool, or a template.
- They appear in the sidebar so you can find them again.
- **Example:** ask for a loan-payment calculator and get a working one you can click through.
- They are covered in depth in the practical session that follows.

---

## 10. Connectors

- **Connectors link Claude to your everyday apps** so it can use their information.
- Found under **Customize > Connectors**.
- Examples: Gmail, Calendar, Microsoft 365, Slack, GitHub.
- **Example:** with Calendar connected, ask "What meetings do I have on Friday?"
- You may need to connect the app before certain options appear.

---

## 11. Skills

- A **skill** is a set of saved instructions that teaches Claude how to do a particular task your way.
- Found under **Customize > Skills**.
- **Example:** a skill for "write a weekly status report in our format."
- **Analogy:** a recipe card Claude can follow whenever you ask.
- Skills you learn in Claude also work in **Claude Code**.

---

## 12. Plugins

- A **plugin** is a ready-made package: **skills + connectors + instructions** together.
- Found under **Customize > Plugins**.
- **Example:** a Legal plugin makes Claude act like a legal assistant, with the right skills and app connections already set up. There are also finance and product management plugins.
- **Why use one:** it saves setup time.

```mermaid
flowchart LR
    S["Skills"] --> P["Plugin"]
    C["Connectors"] --> P
    I["Instructions"] --> P
    P --> R["Ready-to-use<br/>Claude 'specialist'"]
```

---

## 13. Claude desktop app interface

- Download from the "Get apps and extensions" menu in Claude. It runs on **Windows and macOS**. The session said it is not available natively on Linux.
- It has the same layout as the web: chat box, sidebar, settings and Customize. It also holds **Cowork** and **Code**.
- **Safety:** the app cannot touch files on your computer unless you give it access.
- **Other places Claude is available:**
  - **Microsoft 365:** add-ins for Word, Excel and PowerPoint
  - **Claude in Chrome:** controls the browser, such as clicking and filling forms
  - **Mobile apps** for iOS and Android
  - **Claude Code** from a terminal or IDE
- Using Claude in the **browser or the desktop app** are both fine.

---

## 14. Claude models: Haiku, Sonnet, Opus

| Model | Speed and cost | Best for | Example |
|---|---|---|---|
| **Haiku** | Fastest, cheapest | Quick answers, summaries, simple tasks, automation at scale | Write a short email |
| **Sonnet** | Balanced | Everyday work: research, writing, analysis, coding | Most daily tasks |
| **Opus** | Most capable, most expensive | Complex coding, strategy and planning, long documents, AI agents | Plan a company's compliance and security |

```mermaid
flowchart LR
    H["Haiku<br/>Fast, simple, cheap"] --> S["Sonnet<br/>Balanced, everyday"] --> O["Opus<br/>Deep reasoning,<br/>costly"]
```

- **Rule:** the more complex the task, the bigger the model. Do not ask Einstein to solve 1 + 1.
- **Pick the model at the start of a chat**, because you know how hard the task is. You can switch mid-chat, and the chat history is sent either way.
- **Extended thinking:** makes the model reason step by step before it answers.
  - Better, deeper answers, and it can ask smart clarifying questions.
  - It costs more tokens and uses your limit faster.
  - **Demo from the session:** Haiku without extended thinking started answering immediately. With extended thinking on, it paused to ask better questions first.
- **Effort levels:** higher effort gives more thorough work and uses more usage. The top level (Max) is only for the hardest tasks.
- **Session tip:** Sonnet with low effort and extended thinking on suits most daily work. Switch to Opus for heavy tasks and Haiku for basic ones.
- **Claude lets you choose the model.** ChatGPT often picks it for you, depending on the task.
- Using a bigger model for an easy task wastes tokens. Everything you send (memory, instructions, project files, earlier messages) counts as tokens.
- Models update often. The session used Opus 4.8, with Sonnet and Haiku on earlier versions. As of December 2026 the lineup is **Haiku 5.5, Sonnet 5.5, Opus 5.5**, plus **Fable 5.1** above Opus.

---

## Key takeaways

1. AI tools sort into **search**, **chat** and **work** AI.
2. Claude has one brain and three products: **Chat**, **Code** and **Cowork**.
3. Both ChatGPT and Claude are LLM assistants. Claude is the specialist, ChatGPT the generalist.
4. Set up **instructions, memory and privacy** early. This is what separates power users from casual users.
5. **Incognito** chats are not saved or used for memory.
6. **Skills + connectors + instructions = plugins.**
7. Match the **model** to the task: Haiku for simple, Sonnet for everyday, Opus for complex.
8. Check the **Usage tab**. Limits apply even on paid plans.
