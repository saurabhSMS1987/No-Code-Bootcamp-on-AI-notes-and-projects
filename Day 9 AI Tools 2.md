# Day 9: AI Tools 2 (Research and Analysis Tools)

**21 June.** Revision notes on Perplexity, NotebookLM, Julius and AI note-takers, in simple words with real-world examples.

> **How to read these notes:** sections 1 to 9 follow the class outline. The "Extra" Perplexity section, "Also covered in class" and "Tool chooser" add useful material from the session that was not on the outline. Plans, limits and prices change often, so verify them live.

---

## The big picture

**Where we are in the course:** first we master the tools, then a bit of the tech behind AI, then automation, and finally agents and products. The tools from these classes become the building blocks you will reuse later (for example, a voice agent will use Vapi).

**The goal is confidence, not just flashy demos.** If a new tool appears tomorrow ("Perplexity 2"), you should be able to say: "It is probably a smarter brain, a bigger context window, or the same brain with new instructions and tools."

```mermaid
flowchart LR
    A["Master the tools<br/>(Days 8, 9, ...)"] --> B["A little tech around AI"]
    B --> C["Automation"]
    C --> D["Agents and products"]
```

---

## 1. AI research and analysis tools

Today's tools all help you **find, understand and analyse information**, but each is built for a different kind of material.

| Tool | Built for | Think of it as |
|---|---|---|
| **Perplexity** | answers from the **live internet**, with sources | a researcher who reads the web and shows you where each point came from |
| **NotebookLM** (Google) | answers from **your own documents** | a study partner who has read only your files |
| **Julius** | **numbers, spreadsheets and databases** | a data analyst you can talk to |
| **Note-takers** (Fathom, Otter, etc.) | **meetings** | an assistant who attends the call and writes the minutes |

```mermaid
flowchart TD
    Q{"What are you working with?"}
    Q -->|"The live internet, current facts"| P["Perplexity"]
    Q -->|"Your own documents, PDFs, notes"| N["NotebookLM"]
    Q -->|"Rows and columns of data"| J["Julius"]
    Q -->|"A meeting or call"| M["Fathom / Otter"]
```

---

## 2. What is a wrapper application?

**A wrapper is an app built on top of an existing AI brain.** The builder does not train a new model. They take a frontier model (GPT, Claude, Gemini) and add:

1. **Instructions** (how it should behave)
2. **Tools** (for example, web search)
3. **A nice interface**

This is exactly the **Custom GPT** idea from Day 8: you gave a GPT instructions to be a "problem solver", and it behaved that way. A wrapper is the same idea, built as a full product.

```mermaid
flowchart LR
    B["Frontier brain<br/>(GPT, Claude, Gemini)"] --> W["+ Instructions<br/>+ Tools (web search, etc.)<br/>+ Interface"]
    W --> A["Wrapper app<br/>e.g. Perplexity"]
```

**Real-world examples**

- **Perplexity** offers several brains (GPT, Gemini, Claude) inside its own app.
- **GitHub Copilot** is also a wrapper. It works on top of GPT and, in many companies, on Claude models as well.
- The wrapper pays the model companies for using their brains, which is why these businesses are linked.

**Why this matters to you:** you will build wrappers too. Pick a brain, add instructions and tools, and package it for one job.

---

## 3. How does Perplexity work?

**Perplexity was among the first AIs that searched the internet to find the best answer.** At the time, ChatGPT and Claude were not famous for it.

```mermaid
flowchart TD
    A["You ask a question"] --> B["Brain chosen<br/>(GPT / Claude / Gemini)<br/>plus Perplexity's secret instructions"]
    B --> C["Web search tool<br/>reads many pages and images"]
    C --> D["Answer with a source for each point"]
    D --> E["Follow-up questions suggested"]
```

**In simple terms:** `brain + instructions + web search = Perplexity`. You could rebuild the basic idea yourself as a Custom GPT with web search turned on.

**Key points**

- Every point in the answer is tied to a **source link**, so you can check where it came from.
- It also has its own in-house model (called **Sonar**) alongside the big brains.
- Its instructions and tools are **secret**, which is a big part of its value.
- **Searching with sources is no longer its main selling point**, because ChatGPT, Claude and others now search the web too. Its real strength now is the specialised features below.

**Why not just ask Claude directly?** Perplexity is tuned for research with the right instructions and tools already in place. It is like a person who did an MBA and then worked at a top consulting firm: same basic intelligence, but trained for one kind of work.

**Skills in Perplexity:** it has a `skill.md`-style feature much like Claude's. This shows that **a skill is just a prompt saved for reuse**, not magic.

---

## 4. Perplexity Finance

**A free finance dashboard inside Perplexity**, covering US and Indian markets. The instructor said it is the one that many people looking for "a finance dashboard" are actually searching for.

| Feature | What it does |
|---|---|
| **Live market view** | updated to the minute (shows "market closed" when closed) |
| **Watchlist** | add your own stocks (for example ITC, Reliance, or an IT stock) |
| **News with impact** | news linked to each stock, and why it matters (example: a price-hike report about Apple) |
| **Heat maps** | sector-wise view of what is up or down |
| **"Why did it move?"** | click a stock (for example HDFC Bank) to see the movement and the reason |
| **Ask anything** | "What will happen to Indian IT services stocks over the next 3 months?" gives a researched answer covering earnings visibility, global tech spending, AI disruption fears and valuations |
| **Earnings calendar** | earnings calls by date |
| **Prediction markets** | for example, "What will crude oil hit?" or Fed rate expectations |
| **Stock screener** | ask in plain words, such as "small caps likely to perform well over 3 months" |
| **Crypto** | crypto movement too |
| **Price alerts** | by percentage or target price, delivered in-app, on mobile or by email |

**Real-world example:** an analyst preparing a finance report would normally train ChatGPT or Claude with data. Here the context is already built in.

**Important:** it can discuss price movement, but **do not treat it as financial advice**.

---

## 5. Perplexity Computer

**Computer is Perplexity's app builder (paid plans).** You describe a product, it asks questions, then builds and publishes it.

```mermaid
flowchart TD
    A["Ask: 'Create a dashboard for mutual funds'"] --> B["Computer asks clarifying questions<br/>(features? fund category? format?)"]
    B --> C["You answer:<br/>fund comparison + SIP tracker,<br/>equity and debt, interactive web app"]
    C --> D["It reads its skills and builds the app"]
    D --> E["Start server, test, preview"]
    E --> F["Publish: live link"]
    F --> G["Edit by chat, or download the code as a zip"]
```

**What was built in class:** a mutual-fund dashboard called **FundIQ** with fund comparison, SIP plans (add a plan name, monthly SIP and category), and a five-year analysis.

**What to know**

- It is a **complete app with a database**, not just a single-page artifact.
- Think of it as hiring someone to build the app. Perplexity "spins up a computer" for that.
- **Editing is by chat.** Asking to "add a news column with the top 5 news" updated and republished the app by itself.
- **Publish** is one click. You can also **download the code** (a zip), run it elsewhere, or host it with another service such as Vercel.
- The idea is the same as vibe-coding with other app builders. The process is: **define what you want, and it is built.**

**Honest limits (said in class)**

- You can get an app **80 to 90% of the way**. The last stretch (scaling, security, payments) needs some technical experience or an experienced person. Payments especially should not be wired up by a non-coder.
- Fine for thousands of users, perhaps up to lakhs. A "billion-user" app needs real engineering.
- Live updating of data (a refresh button for news) needs an API and will not be free. This comes later in the course.
- Publishing an app and hosting a website are basically the same thing.
- You get fewer credits for Computer on the free plan.

---

## Extra: other things Perplexity does well (not on the outline)

| Feature | What it is | Example |
|---|---|---|
| **Perplexity Health** | connect Apple Health, Fitbit, Google Fit and others, and upload reports. It keeps a **separate health memory** | a vegetarian nutrition plan built from your goals, activity and cooking skill |
| **Academic mode** | searches real research-paper sources and shows citation counts | "What are the best papers in the AI field?" |
| **Patents** | connects to patent data without you setting it up | "Find a cluster of patents similar to Boston Dynamics" |
| **Connectors for experts** | for example a US case-law library and clinical or medical-journal sources | law and medical research |
| **Spaces** | like Projects in other tools | one space per topic |
| **Workflows** | ready-made flows | background removal, building a linked financial statement model |
| **Memory** | saves your interests and notes | |
| **Export** | download as Markdown or Word | |

**Why it feels better than a general chatbot here:** with ChatGPT or Claude you would have to tell it to use patent or paper databases and connect them yourself. In Perplexity this is built in, like going to a **specialist doctor** instead of a general one.

**Health data caution:** your health data goes to Perplexity and to the underlying AI model providers. The company says it uses **HIPAA-aligned safeguards** and has agreements with the model providers. Decide for yourself what you are comfortable sharing.

**Plugins:** none yet. A plugin is really just **skills plus connectors**.

---

## 6. NotebookLM (and everything it can do)

**NotebookLM is Google's tool for working with your own documents.** It is built on Gemini (you cannot choose a model). It is a standalone app, so it cannot be connected as a connector or skill in other tools.

**The problem it solves:** you have many documents (annual statements, policies, study material) and you do not want to read them all. Uploading them to ChatGPT or Claude gives you a text summary, which is not very enjoyable. NotebookLM gives you **many formats**.

**Add sources:** websites and links, Google Drive files, uploaded PDFs, or copied text. Behind the scenes it builds a RAG-style index so it answers from your files. (RAG is explained later in the course.)

```mermaid
flowchart LR
    S["Your documents<br/>PDF, links, Drive, text"] --> N["NotebookLM<br/>(Gemini)"]
    N --> C["Chat with your documents"]
    N --> R["Report / briefing doc"]
    N --> F["Flashcards"]
    N --> Q["Quiz + performance report"]
    N --> M["Mind map"]
    N --> SL["Slides"]
    N --> V["Video overview"]
    N --> A["Audio overview (podcast)"]
```

### The outputs, with what was shown in class

| Output | What happened in class |
|---|---|
| **Chat** | ask questions, answered from your files only (for example, "Which three types of leave...?") |
| **Report** | a briefing doc you can copy and paste |
| **Flashcards** | 50 flashcards created instantly, no prompt needed |
| **Quiz** | multiple-choice with explanations, plus a performance report |
| **Mind map** | topics such as leave policy and group performance. Click a node and it answers just that topic from your data |
| **Slides** | a full deck built from company data, with revise and slideshow modes. Download as PowerPoint or PDF |
| **Video overview** | a narrated video that also pulled images from the internet |
| **Audio overview** | a **two-host podcast** made from a "boring" PDF. You can **interrupt and ask questions live** ("Give me the top 5 takeaways, I have a meeting in 10 minutes") |
| **Languages** | audio can be made in other languages (for example Gujarati, Tamil, Konkani) |
| **Download and share** | audio and video are downloadable. You can share a notebook link so others can open the chat |

**Example used in class:** the annual report of a large food company (Nestle India). It turned into slides, a quiz and a podcast about a company's ten-year comeback. Another example used a company's public safety and policy PDFs from a training session.

**Good to know**

- You can switch off web search so the podcast uses **only your uploads**.
- It is free up to limits, which is fine for documents. It is not for uploading gigabytes of data.
- It is **not the best tool for reviewing code**. A brain is a brain, but this is made for documents.
- If your company uses Google, an enterprise version exists.
- **Sharing idea:** instead of sending a long document to your team, send a short video or podcast, or a chat link, and more people will actually go through it.

**Use cases:** exam study, annual reports, meeting transcripts, company policies, onboarding material.

---

## 7. Julius and what can be done in Julius

**Julius is AI built for data analysis.** You upload a spreadsheet or connect a data source and ask questions in plain English.

### Why it works (the key idea)

```mermaid
flowchart TD
    A["Problem: AI is a brain,<br/>it cannot just 'look' at thousands of rows"] --> B["And sending 1 GB of data to an LLM<br/>is slow and very costly"]
    B --> C["Insight: the formula for an average<br/>does not depend on how many rows you have"]
    C --> D["So the AI writes CODE (Python/SQL)<br/>and runs it on a machine"]
    D --> E["Only the result comes back to you"]
```

**Layman example:** if you give a brain a page of 1,000 fares and ask "is the fare high?", it cannot say. But if it calculates "the average fare is 32", it can answer. Julius does that calculation by writing and running code.

- It does **not** open the whole dataset into the AI. It runs code on top of it, starting with exploration (the **EDA** step data scientists use: columns, types, values).
- Julius gives you a **sandbox machine** in the cloud (the demo showed a 2 GB machine). That is why it uses credits and is not free. Bigger datasets need a bigger machine (a higher plan listed 16 GB RAM, 7-day file storage and frontier models).
- Other AIs (ChatGPT, Claude) do the same at a basic level: they also write scripts. Julius is **specialised** for it.

### Demo: the Titanic dataset

Question: **"Why did sex affect survival?"**

- Julius wrote the code, showed it, and then explained: women and children were evacuated first, so women survived at much higher rates. Class also mattered. First-class women had about a 97% survival rate, second class about 92%, third class about 50%, and men's survival was much lower. So sex mattered, but together with passenger class and access to lifeboats.
- You can **copy the code** and use it elsewhere.

### What you can do in Julius

| Feature | What it means |
|---|---|
| **Upload files** | CSV (one sheet) or Excel `.xlsx` (many sheets) |
| **Ask questions** | analysis, charts, explanations |
| **See the code** | full Python it generated |
| **Notebooks** | step-by-step, like a Jupyter notebook, good for presenting |
| **Connectors** | Snowflake, BigQuery, databases, Google Sheets, Slack, Google Drive, SharePoint, ad platforms |
| **Agents** | build your own, for example a "Google Ads expert" or "email performance" agent. An agent is a **brain plus instructions, tools and memory** |
| **Reports and slides** | it built an HTML slide deck from a dataset |
| **Download** | results, code, files |

**Example:** a marketer connects their ads data and asks Julius, "Which campaigns waste money?" It writes and runs the analysis and gives charts.

### Julius vs Claude or ChatGPT

- For simple data, Claude does fine.
- For **bigger, connected datasets**, Julius found insights by itself, where Claude needed a lot of explaining. Julius has its own models tuned for analysis.
- **Rows and columns:** use Julius. **Text-heavy documents:** use NotebookLM, Perplexity or Claude.
- It needs internet. No open-source equivalent was known to the instructor.

### Data safety (important)

- If your data is confidential, **do not upload it blindly.** Check your company's rules.
- Julius lists compliance such as SOC 2 and HIPAA. If your client is fine with that, it can be possible. Each company decides.
- **A smart trick:** you can describe the **structure** of your data (column names and types) instead of uploading real client data.
- Ask ChatGPT or Claude: "I plan to use this tool for this kind of data. Is it safe?"
- To convince your company, show the time saved and offer an enterprise plan.
- **Databases like MongoDB:** no direct connector was found. Export to CSV or Google Sheets first. JSON keys become columns and values become rows.

---

## 8. Otter as a note-taker

**What note-takers do:** an AI "attends" your online meeting (Zoom, Teams, Google Meet), records it, works out **who spoke when**, and gives you a summary and action items.

**Otter** was named in class as one of the well-known meeting AI tools, alongside Fireflies, Fathom, Avoma and Gong. It was **not demoed**, so treat the points below as the general idea shared by this tool category. Check Otter's own site for its current features and plans.

| What it typically gives you | Example |
|---|---|
| Live or recorded transcript | the full call in text |
| Summary | a one-page recap |
| Action items | "Priya to send the proposal by Friday" |
| Search | find what was said about pricing, across many calls |

**How it works (idea from class):** the tool listens to the audio, figures out the voices and who is talking, turns speech into text, then uses an AI to write the summary.

**Tip from class:** to compare tools, ask ChatGPT, "What are the best AI meeting-notes tools, and which are free?" There are hundreds of such tools.

---

## 9. Fathom as a note-taker

**Fathom is the note-taker the instructor uses.** It joins your call (Zoom, Teams, Meet), records it, understands who is speaking and when, and writes a good summary.

```mermaid
flowchart LR
    A["Fathom joins the call"] --> B["Records audio"]
    B --> C["Detects speakers<br/>and when they talk"]
    C --> D["Transcript"]
    D --> E["Summary and action items"]
```

**Example:** a sales manager has 6 calls a day. Instead of typing notes, Fathom's summaries go straight into the follow-up emails.

**Good to know**

- In a corporate setup it may **not be allowed**. A bot joining an office meeting may be blocked.
- Inside a company, the built-in options are **Microsoft Teams transcripts and records** (Microsoft), and **Gemini** in Google's office tools.
- Always tell people they are being recorded.

---

## Also covered in class (not on the outline)

### Local-first note-taking
- Many companies do not want meeting data to leave their machines. The only way data **never leaves your device** is to use a **local LLM** (see Day 8).
- A Mac app shown in class transcribed meetings locally, with no account and no upload, and let you pin a note to the exact timestamp while the call is on. **Granola** was named as a well-liked paid tool in this category.
- **Business idea:** apps that run **locally on cheap models** have a strong selling point, because many companies are very careful about where their data goes.

### Keep learning even if your office blocks AI
If your workplace does not allow AI tools, you can still learn them and use them for your own work. Startups often have fewer limits. Where AI is allowed, also ask your company to consider a **local AI** option.

### Quick Q&A concepts
- **Do I need to pay for NotebookLM?** The free version is enough to start. Google AI plans extend the limits.
- **Can Perplexity run my published app outside Perplexity?** Yes, by downloading the code.
- **Perplexity with a Claude model: whose tokens are used?** Perplexity's, not your Claude account.
- **If you can afford only one subscription:** the instructor's pick was Claude, but each tool has different strengths.

---

## Tool chooser (quick revision)

| I want to... | Use | Why |
|---|---|---|
| Find current facts with sources | **Perplexity** | live search plus citations |
| Track stocks, ask why they moved | **Perplexity Finance** | built-in market data |
| Build a quick app from a description | **Perplexity Computer** or other app builders | prompt to live app |
| Understand my own PDFs, make a podcast or quiz | **NotebookLM** | answers only from my files |
| Analyse a spreadsheet or database | **Julius** | writes and runs code, tuned for data |
| Get minutes of my online meetings | **Fathom / Otter** | joins, transcribes, summarises |
| Keep meeting data fully private | a **local** note-taker with a local model | nothing leaves the device |

---

## Key takeaways

1. **A wrapper = a frontier brain + instructions + tools + interface.** Perplexity and GitHub Copilot are wrappers.
2. **Perplexity = web search with sources.** Today its real power is in Finance, Health, Academic, Patents and Computer.
3. **Always check the sources** it gives. And do not treat the finance features as financial advice.
4. **Perplexity Computer** can build and publish a working app, but the last 10 to 20% (scale, security, payments) needs experience.
5. **NotebookLM** turns your documents into chat, flashcards, quizzes, mind maps, slides, video and a podcast. It stays within your files.
6. **Julius works by writing code.** It runs analysis on a machine instead of feeding data into the AI, which is cheaper and more accurate. Share data **structure** when the data is sensitive.
7. **Note-takers** (Fathom, Otter and others) join calls, transcribe and summarise. Check your company's rules first.
8. **Data safety comes first.** The only way data never leaves your machine is local AI.
