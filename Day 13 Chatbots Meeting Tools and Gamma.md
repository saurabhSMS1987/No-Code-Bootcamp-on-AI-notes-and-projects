# Day 13: Chatbots, Meeting Note-Takers and Gamma

*5 July. Revision notes in simple words, with real-world examples.*

---

## The big picture

Today was about **how ready-made AI apps work inside**: chatbots (Voiceflow, Botpress), meeting note-takers (Meetily and others) and presentation makers (Gamma). The idea was that once you know the parts, you can **explain, choose and even build** such tools, not just click through them.

Every app today is the same recipe:

```mermaid
flowchart LR
    A["Input<br/>(message, audio, document)"] --> B["Brain<br/>(an AI model)"]
    C["Instructions<br/>(how to behave)"] --> B
    D["Knowledge<br/>(your documents)"] --> B
    E["Tools<br/>(sheets, web search, calendar)"] --> B
    B --> F["Output<br/>(reply, summary, slides)"]
```

**Where the course stands now:** tools (assistants, research, images, video, voice) are done. **From next weekend: automation** (n8n, Claude, plus MCP and RAG, shown practically), and after that building products (vibe coding).

---

## 1. Voiceflow

**What it is:** a platform where you create a **chatbot or voice agent** without code. It hosts the bot for you, keeps the chat history and logs, and gives you a ready **embed code** for your website.

### What a chatbot really is
- A chatbot has two parts: the **front end** (where the user types and reads messages) and the **back end** (whatever produces the reply).
- Earlier the back end was a **human** (customer support chats on food-delivery apps a few years ago) or **fixed rules**. Now it is an **AI brain** with a prompt, and it is hard for users to tell the difference.
- ChatGPT itself is a chatbot. WhatsApp and SMS are chat channels too.
- Voiceflow is a **wrapper around a brain such as OpenAI's**. It adds hosting, logs, a knowledge base and a widget around it.

### Building a bot (as demonstrated)
```mermaid
flowchart TD
    A["Create a project<br/>(example: customer support bot)"] --> B["Ask ChatGPT to polish the system prompt"]
    B --> C["Paste it into the agent<br/>(global prompt + instructions)"]
    C --> D["Pick the brain<br/>(cheap model such as GPT-5 Mini)"]
    D --> E["Test in the preview window<br/>and check the logs"]
    E --> F["Add a knowledge base"]
    F --> G["Publish and copy the embed code"]
```

- **Example used:** a support bot for *TrackFlow*, a made-up project-management SaaS company. It was told who it is, its goal, its core principles and when to escalate.
- Tip: you don't write the prompt by hand. **Tell ChatGPT or Claude what you want and paste its answer** into the bot.
- This is just like **hiring and training a new support person**, except the trainee is an AI.

### Cost
- **Bigger brain = more expensive, smaller brain = cheaper.** Switching to **GPT-5 Mini** brought the model cost to about **$0.001 per message**.
- Voiceflow also charges a **hosting** fee (about **$0.006 per message** was shown). Together that is under one cent per message.
- This is an estimate. **Tokens are the real currency** behind it.
- You get about **$1 of free credits** to play with. Companies pay OpenAI for each message, so they pass the cost on. If you host the bot yourself later, you avoid the hosting fee.
- **Logs** show each step: agent started, agent sent a message, AI result, last chunk received.
- **Transcripts** of all chats and their costs stay inside the Voiceflow platform.
- **Voice mode** also exists (a voice chat was demoed in the widget), but voice is more expensive.

---

## 2. Global Prompt and Instructions in Voiceflow

Voiceflow asks for two text boxes. Both are prompts, but they have different jobs:

| | **Global prompt** | **Instructions** |
|---|---|---|
| Answers | *Who are you and how do you behave?* | *How should you do this particular job?* |
| Holds | company name, goal, core principles, escalation policy | how to talk, the first message, step-by-step rules |
| Think of it as | the company rule book you give every new hire | the job description for this one role |

**Example (support bot):**
- **Global prompt:** "You are the AI support team for TrackFlow, a B2B project management tool. Be helpful, never invent features, escalate billing disputes to a human."
- **Instructions:** "Greet the user, ask for the issue, ask which workspace and which area is affected, then suggest a fix."

**Why it matters:** a clear prompt gives clear behavior. Both boxes can differ for each company. In the voice demo, the agent really did ask for the workspace name and the affected area, because the instructions said so.

---

## 3. Knowledge Base in Voiceflow

**Idea:** a chatbot only knows what the model knows. A **knowledge base** gives it **your own documents** to answer from, like handing a new receptionist the company manual.

**What you can add:** a web page, a sitemap, a document, a table, or plain text. In the demo a PDF about self-hosting a remote-access product was uploaded.

**Options shown when importing**

| Option | What it does |
|---|---|
| **Smart chunking** | splits the document into logical sections by topic |
| **FAQ optimization** | creates sample questions that each section could answer |
| **Remove HTML and noise** | cleans web pages (useful for websites) |
| **Add topic headers and summarize** | tidies each chunk |

- The instructor picked **smart chunking + FAQ optimization**. (Chunking is explained properly in RAG, later.)
- **Folder** is only a category label, such as company, office or HR.
- **Test:** ask the bot a question from the document. It answers from the file. If your question is vague, it asks a follow-up first.
- **Real uses:** an HR bot with HR policies, a support bot with FAQs.
- **Cost:** uploading and processing documents costs a little, depending on the provider.
- You can't see the chunks, because it is a finished product.
- Under the hood, this is **RAG** (explained in the automation classes).

---

## 4. Embed a video on a website in Lovable

This small demo taught the **most important idea of the day: embedding.**

**Embed** means placing something that lives elsewhere inside your page. Your site only holds a **space**; the thing in the space is served by its own owner.

```mermaid
flowchart TD
    A["Your Lovable website"] --> B["A placeholder (embed code)"]
    B --> C["YouTube plays the video"]
    B --> D["Voiceflow runs the chatbot"]
```

### Steps (video)
1. On YouTube, open the video, click **Share**, then **Embed**, and copy the code.
2. In Lovable, write the prompt: *"Add this video after the hero section"* and paste the code.
3. The video appears on your site.

### Steps (chatbot)
1. In Voiceflow, **publish**, open **Widget** and copy the code.
2. In Lovable, prompt: *"Remove the Vapi widget and add this Voiceflow chatbot"* and paste the code.
3. Style it in Voiceflow (colors, name, welcome text, popover or inline). **Publish again** after any change so the website picks it up.

### What to understand
- **Lovable is not playing the video and not running the bot.** It only gives them a place to sit.
- Every message goes **to Voiceflow's servers**, and the reply comes back. It is like WhatsApp, which runs through Meta's servers: if they are down, it stops.
- So if YouTube or Voiceflow is down, the video or chatbot stops on your site, even though the website itself is fine.
- Voiceflow and YouTube are **not connected to each other**. They are two separate guests on the same page.
- The same embed code works on any website or app you host, not only Lovable. For a site like WordPress, look for the official plugin or integration.
- You **cannot put it in an email**, because email is not a live web page.
- A real "build your own chatbot with Claude" setup would need your own hosting.

---

## 5. Botpress

**What it is:** another chatbot platform, built the same way. Since the basics are already clear, it is easy to follow. It has a free tier (about **100 conversations a month**).

### Creating a bot
1. Create a new bot in **Botpress Studio** (the code-based Agent Development Kit was skipped).
2. **Instructions:** paste the same TrackFlow instructions. Save.
3. **Knowledge:** upload a PDF (any number of documents is fine if supported).
4. **Test** it in the chat window.

### What happens inside (the "Inspect" view)
```mermaid
flowchart TD
    A["User asks a question"] --> B["Agent reads its instructions"]
    B --> C{"Needs a document?"}
    C -->|"yes"| D["Tool call:<br/>search the knowledge base"]
    D --> E["Relevant text sent to the AI model"]
    C -->|"no"| E
    E --> F["Answer sent back to the user"]
```

- **Reading a document is itself a tool.** The agent first decides it needs the document, calls the tool, then answers.

### The anatomy of an agent
| Part | Role |
|---|---|
| **Brain (model)** | default was GPT-4o; you can pick a cheaper "mini" model in the agent settings |
| **Instructions** | how to behave |
| **Memory** | remembers earlier messages in the chat |
| **Knowledge** | documents it can look into |
| **Tools** | actions it can take |

### Tools
- Tools are *"anything you want your agent to do"*: web search, browse, Notion, Google Sheets, calendar, any API call.
- **Example:** asked about yesterday's FIFA results, the bot with **web search** switched on found real results. **Without the tool it cannot know**, because a model alone doesn't know today's news (same as ChatGPT with web search off).
- Web search uses **many tokens**, so add it only if the use case needs fresh information.
- **Memory** let it understand a follow-up like "yesterday's results" after the earlier question about FIFA.
- It is like giving an intern a laptop: **it can only do what its tools allow.**
- **Publish** gives you an embed link, a chat bubble option, and a live web chat page. Chat history is stored by the platform.

---

## 6. Slack integration on Botpress

Because the bot only needs "a message in, a reply out", it doesn't matter where the message comes from. Botpress offers **communication channels**: Slack, Messenger, WhatsApp, Instagram, Telegram and Viber.

```mermaid
flowchart LR
    A["Person types in Slack"] --> B["Slack"]
    B --> C["Botpress server<br/>(brain, instructions, knowledge)"]
    C --> B
    B --> D["Reply appears in Slack"]
```

### Steps
1. In Botpress, open **Communication channels, then Slack, then Install integration.**
2. Sign in with **OAuth** (the usual "Allow" screen) and pick the workspace.
3. In Slack, find the bot and message it, for example, *"Tell me about the self-hosting solution."*
4. The question goes to Botpress, and the reply comes back in the Slack chat.

**Tip:** if the install complains that the integration already exists, remove it from **both Slack and Botpress** and install it again fresh. You don't hit this on a first install.

**Other channels**
- **WhatsApp:** needs a **business account** and takes longer. **Don't use your main number.**
- **Telegram:** easier. You paste a **bot token** (a key). It will be shown later in n8n.
- The company use is simple: the same bot answers customers on the website, on Slack for staff, and so on.

### Connecting Google Sheets as a tool
- In **Integrations** you can connect Google Sheets by OAuth. **Look at what access you are granting.** It is like giving a login to your sheet, so the demo used a spare account.
- The integration offers actions like add sheet, append values, find rows, get row, set value, and update rows.
- **Tell the bot in its instructions what it has access to** (for example, the demo sheet's name). Better context gives better answers.
- **Honest limits:** tool setups often need extra configuration (sheet names, inputs and so on). A badly set up tool can lead the bot to guess. The demo's sheet and calendar results were uneven, so tool-heavy bots are done properly in **n8n** next.
- **Keeping data private between users:** (for example, a ticket-booking bot must show only the user's own booking.) Handle this with **clear instructions and giving only the tools it truly needs**.

---

## 7. Meetily

**Meetily** is an **open-source, privacy-first AI meeting note-taker** that works on your own computer. The instructor showed it to explain how such apps are built, not to teach the clicks.

### The core logic of any meeting summarizer
Think about what the AI needs to give you meeting notes. Just **one thing: a transcript.** Once you have the text, any AI can summarize it, answer questions and list actions.

```mermaid
flowchart LR
    A["Meeting audio"] --> B["Transcriber<br/>(speech to text)"]
    B --> C["Transcript"]
    C --> D["AI model"]
    D --> E["Summary, action items,<br/>answers to questions"]
```

### Two ways apps get the audio
| Style | How it works | Examples |
|---|---|---|
| **A bot joins the call** | a bot joins the meeting, the server records and transcribes, and it can also tell who is speaking | Fathom, Fireflies |
| **Runs on your device** | no bot joins. It listens through your **microphone** (your voice) and **system audio** (other people's voices from your speaker), then transcribes locally | Granola, Meetily |

- The calendar access is only so the tool knows **when to join or start**.
- **Zoom and Teams** have their own built-in transcripts too: your voice goes to their servers and text comes back.
- If transcription never starts, nothing else works. **The transcript is the foundation.**

### What "privacy first" really means
It means **your data never leaves your device.** No audio or text goes to an outside AI service. The transcription and the AI model both run **locally**. That is the opposite of a cloud meeting bot, whose servers receive your meeting.

### Why this was taught
- Many new apps are built on **open-source and local models**, because companies worry about where their data goes.
- If your team says "let's use tool X", that's easy. If you can say **"we can build a similar one internally, I know the parts"**, that is far more valuable.
- **Real-world fit:** customers who don't allow recording to leave the premises can be served with a local setup.

---

## 8. Transcriber

A **transcriber** turns **speech into text** (**STT, speech to text**). It is the opposite of **TTS** (text to speech), which was covered with voice agents.

- A transcriber is a **speech model, not a chatbot**. It listens and writes. Another AI model does the summary afterwards.
- It runs **in the cloud** (Zoom, Fireflies and similar) or **locally** on your computer.
- Local transcriber options named: **OpenAI Whisper** (the gold standard), **NVIDIA Parakeet**, and the one built into Apple devices.

### Using a transcriber well
- **Languages:** check the model's documentation (or ask ChatGPT) to see if your language is supported.
- **Long meetings:** **don't send a whole hour at once.** Cut audio into about **15-minute blocks**, transcribe each, and summarize in parts. Sending less context at a time gives better summaries, and a one-hour call in one go can give an incorrect summary.
- **Who is speaking:** bot-based tools (Fathom) are good at it. Granola doesn't do it by default.

### The full local pipeline
```mermaid
flowchart LR
    A["Audio file or live call"] --> B["Cut into 15-minute blocks"]
    B --> C["Whisper (local)<br/>speech to text"]
    C --> D["Transcript"]
    D --> E["Local model (Ollama, LM Studio)"]
    E --> F["Summary and Q&A<br/>nothing leaves your machine"]
```

---

## 9. Whisper

**Whisper** is **OpenAI's open-source speech-to-text model.** You can download it and run it **on your own computer for free.**

- **Install:** it is a Python package (`pip install`) from OpenAI's GitHub page.
- **Languages:** it covers many, from Dutch to **Tamil and Bengali**. It can also **translate speech into English**.
- **Sizes:** it comes in several sizes. The **large** model has about **1,550 million parameters** and takes about **10 GB**, so it is the most accurate but heavy. The **medium** model is a good middle choice.
- **Cost:** no per-minute fee when you run it locally. You pay with your own computer's power.
- **Not an LLM:** it is from OpenAI, but it only does speech to text.

**Real-world uses:** local meeting notes (as in Meetily), transcribing interviews and lectures, subtitles, voice notes to text. After the transcript, pass it to any model for summaries.

**Project idea:** at the end of the course, you can build a **Granola-like transcriber app** from these parts.

---

## 10. Gamma for PPT

**Gamma** creates a presentation from a prompt, a pasted text, or an uploaded **file or link.**

### Steps (as demonstrated)
1. Choose **Import file or URL** (or paste text, or start from a template). A document about a self-hosted product was used.
2. Choose the options: **text amount** (concise or detailed), **language**, **theme**, and the **image model** (auto or pick one, such as Nano Banana or the GPT image model from Day 12).
3. Generate. The slides appear one by one, with images, tables and diagrams.
4. Edit, then **share a link** or **export** (PDF and other formats; some Gamma-specific parts may not look perfect after exporting).
5. Time taken: about **5 minutes**, which would have taken days earlier.

### How it works inside
```mermaid
flowchart TD
    A["Your document or prompt"] --> B["AI brain"]
    C["Gamma's menu of slide elements<br/>(title, bullets, roadmap, table, image)"] --> B
    B --> D["Picks an element for each part<br/>and fills it with your data"]
    D --> E["Finished deck"]
    E --> F["You swap elements by hand<br/>(no AI needed)"]
```

- The AI **doesn't draw slides.** It is given a **toolbox of elements** (type `/` in Gamma to see them all) and decides **which element and what content** go on each slide.
- That is why you can change a **roadmap into bubbles or concentric circles** in one click. The data stays and only the element changes. **That edit is not AI, so it costs nothing.**
- This is the reason a plain Claude or ChatGPT slide file is less editable. Gamma deals **only with presentations**, so its elements are much richer. Copilot's slides have also improved.
- Similar tools: **Beautiful AI**, **Canva** and others. They work on the same idea.

### Plans and limits
- **Free credits** let you try it.
- Your **own template** and the **API** need the **Pro** plan (about ₹1,300 a month). It isn't available on the free version.
- **Workaround on free:** generate the deck, then copy the nice slides or content into your own template. You can also duplicate a deck you made.
- It can also **beautify an existing PPT** without changing the data.

### Can you make your own?
- Yes. Open-source AI presentation generators exist. You connect a model provider and define the elements.
- If your company allows only Claude or Copilot, you can build **a slide-by-slide agent or skill** that follows the same idea: the AI picks the layout and fills in the content.

### Watch out
- **Always check the numbers.** Charts made with AI can sometimes change the data. Ask the AI first to say what it will put on each slide, then verify. A person in the loop is always needed (**human in the loop**).

---

## More to know

### Notion AI is the same recipe again
- Notion's built-in AI reads **the page you are on**, and with a model of your choice can **summarize it or add a table** in the page (it loads its Notion tools to do that).
- Same formula: **instructions + your data + a brain + the right tools.** Better model gives a better answer, and without the right tools, the AI can't act.
- **Granola** can export notes to Notion, Gmail, Slack and Zapier, and has an API/MCP route as well, so meeting notes can flow into Notion.

### APIs connect everything
- Whenever one application talks to another (a chatbot to Slack, to Sheets, to a calendar), **APIs** are working. **MCP is just a collection of APIs.** It will be taught in depth in the automation classes.

### Ready-made vs own-built
- Pre-made tools are good for **startups and solo founders** who just want a chatbot or deck now.
- Their platform handles hosting, chat history and updates. If you want alerts (an email when a lead arrives) or full control, **you build the workflow yourself**, which is the automation part next.
- **"Tool vs programming gap":** tools like Gamma are just code someone wrote. There is no magic gap. It is **effort** to build your own, nothing more.

---

## Which tool for what

| Need | Tool |
|---|---|
| A website chatbot with docs, logs and an embed code | **Voiceflow** |
| A chatbot with tools (web search, sheets) and many channels | **Botpress** |
| Bot inside Slack, Telegram or WhatsApp | **Botpress channels** |
| Put a video or widget on your site | **Embed code** (YouTube, Voiceflow) |
| Meeting notes with a bot joining | **Fathom, Fireflies** |
| Meeting notes on your own device | **Granola, Meetily** |
| Speech to text, free and local | **Whisper** |
| Summaries of long meetings | **Local or cloud model**, in 15-minute blocks |
| Quick, good-looking slides | **Gamma** |
| Notes inside a workspace | **Notion AI** |

---

## Key takeaways

1. **Every chatbot = front end + brain + instructions + knowledge + tools.** The platform around it adds hosting and logs.
2. **Global prompt = who the bot is. Instructions = how it does this job.**
3. **A knowledge base lets the bot answer from your own documents** (RAG under the hood).
4. **Embedding means "a space on your page for someone else's content".** Lovable gives the space, YouTube or Voiceflow supplies the content, and if they are down, that part stops.
5. **A tool is what the agent can do.** No web-search tool means no fresh facts. Give only the tools needed, and tell the bot what it has access to.
6. **Costs are tokens.** Smaller models cost less per message.
7. **One bot can serve many channels** (website, Slack, Telegram, WhatsApp), because it only needs a message in and a reply out.
8. **A meeting summarizer is a transcriber plus an AI model.** Privacy-first means both run on your device.
9. **Whisper is the free, local speech-to-text standard.** Send long audio in 15-minute blocks.
10. **Gamma's AI picks elements and fills data.** Switching elements afterwards is free. Always check the facts and numbers.
11. **Next: automation** with n8n, MCP and RAG, where these pieces are built from scratch.
