# Day 11: AI with APIs (Voice Agent on Your Own Website)

**28 June (AI with APIs).** Revision notes in simple words, with real-world examples.

---

## The big picture

Today you built a **personal portfolio website** and gave it a **talking assistant**, then taught that assistant to **book meetings**.

```mermaid
flowchart LR
    A["LinkedIn profile<br/>saved as PDF"] --> B["ChatGPT writes<br/>a prompt for Lovable"]
    B --> C["Lovable builds<br/>and publishes the website"]
    D["Vapi voice assistant<br/>(prompt + profile)"] --> E["Assistant ID +<br/>Public API key"]
    E --> C
    C --> F["Visitor clicks the voice button<br/>and talks to your assistant"]
    G["Google Calendar tools"] --> D
    F --> H["Assistant can check your calendar<br/>and create a meeting"]
```

**The mindset for the day:** the 80% (website, voice agent, tools) is quick. The last 20% (testing, connecting your own systems) is where the real work is.

---

## 1. Why developers choose Vapi

**A voice agent** is an AI that can hold a natural conversation over the phone (or on a website).

- You *can* build one yourself. The instructor did it once for an interview product, designing the whole architecture, and it was a good learning experience. But now ready-made platforms do it in minutes, so few people would pay for a custom build.
- **Vapi handles the orchestration layer.** It connects hearing, thinking, speaking, tools and the phone call so you do not wire each piece yourself.
- **Similar platforms exist:** Vapi, Retell, SynthFlow, PlayAI, Bolna. The concept matters more than the tool, so learn it once and switch freely.
- **Languages:** Vapi has its own transcriber and also supports third-party ones, so it supports almost every language. In class, picking the Nova 3 transcriber showed all languages, and the voice can be set to English (India) or others. The AI model already understands the language.
- **Voice agents often use RAG**, which means they look up answers in a knowledge base you attach.

**Building a voice agent in about 10 minutes:**

```mermaid
flowchart LR
    A["Create assistant"] --> B["Write system prompt"]
    B --> C["Choose voice"]
    C --> D["Add knowledge base"]
    D --> E["Add tools"]
    E --> F["Test call"]
    F --> G["Deploy phone number"]
```

---

## 2. Transcriber, model, text-to-speech

An assistant in Vapi is built from three parts. Think of a person on a call.

| Part | Plays the role of | What it does | Choices and trade-offs |
|---|---|---|---|
| **Transcriber** (speech to text) | ears | turns the caller's speech into text | Deepgram is the usual choice. Others: Google, OpenAI, ElevenLabs. Multi-language models cost more |
| **Model** (LLM) | brain | understands the text and decides the reply | smarter models (for example Anthropic) cost more and can be slower |
| **Voice** (text to speech) | mouth | turns the reply into spoken audio | Vapi's own voices are faster. ElevenLabs voices (including your cloned voice) add delay because Vapi must call another service |

**Two things to watch every time you change a part**
- **Latency** (delay): every extra call to another service adds time.
- **Cost:** each part has a price. Vapi shows how both change as you switch.

**Reminder:** the transcriber only writes what it hears. It does not fix grammar or understand meaning. That is the model's job.

---

## 3. Where voice agents create value

**Why voice is the next interface:** it is more natural, faster, hands-free and accessible to everyone.

**Industries named in class:** healthcare, financial services, enterprise, retail and education.

**The rule of thumb:** every business process that starts with a phone call can potentially be automated with voice AI.

| Use | Example |
|---|---|
| Lead qualification | an agent calls an enquiry and asks a few questions (the Bolna demo from last class) |
| Customer support | answers questions on one product, then hands over to a human if needed |
| Receptionist | answers calls, books meetings, transfers to a person |
| Your own website | a visitor talks to an assistant that knows your profile (built today) |

**Cost note (India):** voice agents cost more per minute in India than in the US, but they give very consistent results, so they can still make sense.

---

## 4. Architecture

**Human analogy:** you hear (speech to text), your brain thinks, you may use a tool (look at the calendar), and then you speak (text to speech).

```mermaid
flowchart LR
    C["Caller<br/>(phone or website)"] --> V["Vapi<br/>(orchestrates everything)"]
    V --> S["Speech to text"]
    S --> L["LLM brain<br/>instructions + knowledge"]
    L --> T["Tool calls / APIs<br/>calendar, transfer, SMS"]
    T --> L
    L --> X["Text to speech"]
    X --> R["Reply spoken<br/>back to the caller"]
```

**Parts in one line:** caller, speech-to-text, LLM, tool calls or APIs, text-to-speech, back to the caller.

---

## 5. Twilio

**Twilio** is a service that provides phone numbers (and SMS and calls). The instructor uses it for a client in the US.

| Question | Answer from class |
|---|---|
| Which numbers does Vapi give? | US numbers |
| Where do I get other numbers? | Twilio, or an Indian provider |
| Trial? | Twilio showed a **$15 trial credit** and a trial phone number |
| Trial limits | a trial account can only call **verified numbers** (for example your own) |
| Indian numbers? | Twilio needed an upgrade and showed no matching number. The instructor suggested going via **Bolna** instead, an Indian service that offers Indian virtual (VoIP) numbers |
| How to connect Twilio to Vapi? | In Vapi, create a phone number and give the Twilio **Account SID, Auth Token** and your number |

**Customer already knows my old number. What now?**
- Use the new number and ask your team to send customers an SMS about the switch, **or**
- **Forward** the old number to the new one.
- Importing an existing number into Vapi is possible, but the instructor did not suggest it, because the number becomes tied to that service.

**Keep your SID and token private.** They work like a password to your Twilio account.

---

## 6. Why builders use Lovable

**Lovable** is a vibe-coding tool for building websites and apps by describing them in plain words.

```mermaid
flowchart LR
    subgraph OLD["Before: manual development"]
        A1["Design"] --> A2["Front-end code"] --> A3["Back end"] --> A4["Database"] --> A5["Login"] --> A6["Deploy"]
    end
    subgraph NEW["With Lovable"]
        B1["Describe what you want"] --> B2["AI builds UI, data, login"] --> B3["Edit by chatting"] --> B4["Publish with one click"]
    end
```

**Why people pick it**
- It works **online**, so it gives you a **shareable link** that keeps working.
- It is tuned to build good-looking **websites**, so the first result is usually strong.
- Free credits exist (about 5 per day, as said in class). No licence needed for what we did.
- Search engines can find a published site, and SEO support is decent.

**How it differs from other tools**

| Tool type | What it does |
|---|---|
| **Lovable** | builds and **hosts** a website online, focused on websites |
| **Antigravity, Cursor, Claude Code** | general vibe-coding tools that write code on **your computer** (covered later) |
| **Claude on its own** | can write a site, but hosting is the problem, and it is a generalist |

**Similar tools:** Replit, v0 by Vercel, Bolt, Emergent (an Indian company). All work in the same way. Lovable is the most common.

**What AI website builders are good for:** landing pages, SaaS products, internal tools, dashboards, startup MVPs, basic e-commerce, learning projects.

**Business value:** faster prototyping, lower development cost, less dependence on big teams, quicker feedback from stakeholders, faster innovation.

**Compared with the earlier Netlify class:** that was a simple HTML page. A Lovable site is built on a full code framework, so you can do much more later (custom features, a backend).

**Limits to know**
- It does not build Android apps (a different approach is needed, shown separately).
- A **custom domain** needs a paid plan. A free site lives on a Lovable address.
- Backend and domain setup will be taught later, step by step.

---

## 7. Create a prompt in ChatGPT from your LinkedIn PDF, then build the website in Lovable

**The 6 steps**

```mermaid
flowchart TD
    S1["1. Create a Lovable account"] --> S2["2. Download your LinkedIn profile as PDF"]
    S2 --> S3["3. Give the PDF to ChatGPT and ask for a Lovable prompt"]
    S3 --> S4["4. Copy the prompt"]
    S4 --> S5["5. Paste it into Lovable and build"]
    S5 --> S6["6. Ask for edits, then publish"]
```

### Getting the PDF
On your LinkedIn profile, open **More** (or **Resources**, depending on your account) in the introduction section and choose **Save to PDF**. LinkedIn tests different layouts for different people. You can also use your **CV** instead.

### The ChatGPT prompt idea
Drag the PDF into ChatGPT and ask for a **high-quality website prompt for Lovable**, so it creates a very high-quality **"$5K USD" professional website** for you.
- **"5K USD" just signals premium.** It should feel like a startup-founder site that would normally cost $5,000 to $10,000 to design. It is not a literal price.
- ChatGPT writes a far better prompt than most people could. It also suggested a **follow-up refinement prompt** to use after the first version.
- If you cannot copy the answer, ask: *"Give me the same in a copyable code block."*
- A bigger prompt can take longer to build. Claude can also write the prompt and may ask you useful questions first.

### In Lovable
- Paste the prompt and choose **build** (not plan mode). You can also attach the PDF.
- **Tip:** make sure your **name and details** are in the prompt. In the demo, the prompt left out the name, so Lovable invented details. Fixing it took one message: ask it to correct the information from the attached profile and revamp.
- **Add a photo:** attach an image and ask Lovable to use it.
- **Add projects or other work:** just ask in the chat.
- **Change the design:** colours, layout, light and dark mode, all by asking. Example: *"Add a light and dark mode."* It added a sun/moon toggle.
- Click **Publish** (top right). Choose public visibility if you want it findable. After **every** change, publish again with **Update**.
- You can open the **code** view to see the code, but non-coders can ignore it.

**Privacy:** your LinkedIn details go to the AI tool. If you are not comfortable, enter only what you want, or use incognito mode.

**Where it goes next:** share the link anywhere (a custom domain is optional).

---

## 8. Softr.io

- The instructor shared **Softr** as a second tool to open alongside Lovable.
- Points said in class: you can **host** with it, but you need a **paid plan**, and it can help build an **end-to-end application**.
- It was **only introduced, not demoed**. The instructor planned to show it with the later build and hosting classes. Check its site for details.

---

## 9. Create an assistant using Vapi

Same flow as last class, now for **your own personal assistant**.

```mermaid
flowchart TD
    A["Vapi dashboard"] --> B["Create assistant<br/>blank template"]
    B --> C["Name it"]
    C --> D["First message"]
    D --> E["System prompt<br/>who you are, what to say"]
    E --> F["Attach your profile file"]
    F --> G["Choose transcriber, model, voice"]
    G --> H["Publish"]
    H --> I["Test with your mic"]
```

- **Sign up:** a simple Gmail account works. You get about **$10 free credit**.
- **First message example:** *"Hello, I am (your name)'s assistant. How can I help you?"*
- **System prompt:** you do not have to write it yourself. Ask ChatGPT or Claude (for example, "I want to create a voice agent that answers questions about me") and paste the result.
- **Knowledge:** attach your **LinkedIn PDF** so it knows your background.
- **Test:** the demo assistant answered "tell me about Mayank" correctly from the attached profile, in a natural voice.
- **Receptionist idea:** like hiring someone, you give it instructions (prompt), documents (files) and tools (calendar). That is all an assistant is.

---

## 10. Put the voice assistant on your Lovable website

You need **two things from Vapi**, then Lovable does the rest.

```mermaid
flowchart TD
    A["Vapi: open your assistant"] --> B["Copy the Assistant ID<br/>shown at the top, under the name"]
    A --> C["Settings, then API Keys:<br/>copy the Public API key"]
    B --> D["Lovable chat"]
    C --> D
    D --> E["Ask: add my Vapi voice agent<br/>to the bottom right of my website"]
    E --> F["Check for the voice button"]
    F -->|"not visible"| G["Tell Lovable it cannot see the button<br/>and ask it to check"]
    G --> F
    F -->|"visible"| H["Publish / Update"]
```

**Steps in plain words**
1. Open your Vapi assistant and **copy the Assistant ID** (every assistant has its own).
2. Go to **Settings, then API Keys**, and copy the **Public API key**.
3. Paste both into Lovable with a message like: *"Above are details about my Vapi voice agent. Can you please add it to my website on the bottom right."*
4. If the button does not show, **tell Lovable** ("I cannot see the voice button, can you check?"). It diagnosed and fixed the problem in the demo. AI can make mistakes, so asking it to check is normal.
5. **Publish (Update)** and test on the live page.

**Public key vs private key**
- The **public key** is the one used in a website.
- The **private key** is used in server-side code or an SDK, so keep it secret and do not paste it into a website.

**Important safety lesson from class:** someone tried the instructor's published agent from his website and used up his credits, so his balance went negative and the voice stopped working. So:
- Use **your own** Assistant ID and key. Never use someone else's.
- A public voice agent can be used by **anyone** who visits, and it **spends your credits**. Keep a small budget.
- If an assistant ID gets used where you do not want, **duplicate** the assistant and **delete** the old one, so the old ID stops working.
- When credits run out, the voice button stops responding, so top up if the agent is live for real.

**Tip from the instructor:** first watch and understand, with pen and paper, then repeat the steps from the recording on your own.

---

## 11. Connect Vapi with Google Calendar to create meetings and events

**Think of a receptionist.** You give them access to your calendar and tell them how to book meetings.

```mermaid
flowchart TD
    A["Vapi: Manage, then Integrations"] --> B["Choose Google Calendar"]
    B --> C["Sign in with Google and allow access"]
    C --> D["Connected"]
    D --> E["Create two tools:<br/>Check availability + Create event"]
    E --> F["Open your assistant, Tools"]
    F --> G["Add both tools"]
    G --> H["Publish"]
    H --> I["Test: ask the agent to book a meeting"]
```

**Steps**
1. In Vapi, open **Integrations** (on the left, in Manage, near API Keys). Search **Google Calendar** and **Connect** with your Google account.
2. Permissions requested: **view and edit events** and **view availability**. Give only what a receptionist would need.
3. Create the two calendar tools (next section).
4. Open your assistant, go to **Tools**, add them, and **Publish**.

**Calendar details**
- **Calendar ID:** leave it as the default (the **primary** calendar) or find another calendar's ID in Google Calendar under **Settings and sharing**. You can also ask ChatGPT how.
- **Time zone:** enter yours.

**What it can do after setup:** a visitor says "book a meeting with Mayank next Tuesday", and the agent checks availability and creates the event. This turns website visitors into meetings.

**Not shown live:** the live booking demo did not run because the account credits had run out. The instructor planned to show it next time.

**Other integrations in the list:** Google Sheets (can append a row, so you can track leads), Slack, AWS S3 and more. **Outlook calendar is not in the default list.** For things not listed, use an **API call or MCP** (covered later).

---

## 12. Create a tool in Vapi

**A tool is something you give the agent so it can act**, not just talk. Like giving a new hire a laptop, phone or calendar.

**Where:** assistant list, then **Tools**, then **Create tool**.

| Tool | What it does | Notes from class |
|---|---|---|
| **Transfer call** | hands the call to a real person | you add a **destination phone number**. Like an IVR saying "let me connect you to customer care". Used for a client when the caller asks for a human |
| **End call** (hang up) | the assistant ends the call | |
| **Send SMS** | sends a text message | Vapi supports SMS |
| **Google Calendar: check availability** | **reads** your calendar only | cannot change anything |
| **Google Calendar: create event** | **creates or edits** events | needs edit permission |
| **Google Sheets: append row** | adds a row to a sheet | handy for logging leads |
| **API or MCP (custom)** | calls any outside system | for tools not in the list. MCP and APIs come later |

**Naming:** you can rename each tool, for example "Transfer to human".

**Steps to remember**
1. Connect the integration.
2. Create the tool.
3. Go back to the assistant and add the tool.
4. Publish.

**Same idea elsewhere:** other voice platforms (Retell, Bolna) work the same way: an assistant plus tools.

**Why you can't just say "build me a tool that reads anyone's calendar":** access must be given by the owner. That is a good thing for security. Tools work only on accounts you have connected.

---

## Also covered in class (not on the outline)

### Why a real project takes weeks, not minutes
- The instructor has been working with a client for about **2 months** to deploy a voice agent, even though the demo took minutes.
- **The 80/20 rule:** the first 80% is quick. The next 20% takes the time.
- **Testing is the big job.** Treat the agent like a new intern or receptionist:
  - Try about 10 sample calls or emails and ask questions about them.
  - Check the **intent** is right. The wording can differ (it may say "hi" or "hello"), but it should not say something off.
  - Is it using the latest data? Does it answer in the language you want?
  - Does it **stay on topic**? If someone asks for Python code, it should refuse. If it does not, tighten its instructions (for example, "only talk about X").
- **Testing cannot be fully automated.** If you automate the test, you still have to check the results, so a human stays in the loop.
- **Connecting internal apps** also takes time. That needs APIs and MCP, taught later.
- **Be realistic:** simple steps are easy, but a sellable product needs testing and care.

### What is an API? (added for revision)
An **API** is a way for one piece of software to ask another to do something, like a waiter taking your order to the kitchen. An **API key** is the pass that proves who you are. This is why Vapi gives you a public key for your website and a private key for your own code, and why Google Calendar asks your permission first.

### Webhooks (a quick preview for automation)
- Automations need a **trigger**. You can start one **manually**, from an **app event** (Excel, Google Sheets, a CRM such as Salesforce), or with a **webhook**.
- A **webhook is like a phone number for your automation.** Anything that sends data to that address starts the workflow. It is useful when your app is custom-built or not supported directly.
- CRM is not required. You choose the trigger. This returns in the n8n classes, and Vapi can connect to n8n.

### Handling big data
When you connect a database, **don't send huge result sets (such as 1 lakh rows) to the AI**. It is expensive, and with many users the bill grows fast. The agent has to be set up to handle large results sensibly. This links back to how Julius works with code (Day 9).

### Quick answers from class
- **Can I move a Vapi assistant to Bolna?** No. They are just instructions, so copy the prompt and rebuild.
- **Can Lovable use the calendar and tools?** No. The tools live in **Vapi**. Lovable only shows the voice button.
- **A chatbot instead of voice?** Yes, it is possible and often cheaper. Voice was shown as the next step up.
- **Vapi pricing:** pay-as-you-go with about **$10 free credit** to start (as said in class).
- **Unpublish an assistant?** You can delete it or duplicate it first.
- **Is the Lovable site permanent?** It stays online while the platform runs. Treat it as a hosted site, and add a custom domain if it matters.
- **Copilot (recap from last class):** Copilot is the corporate AI inside Outlook, Word, Excel, PowerPoint and Teams. It can also create images and infographics from its library. Your company decides what you get.

### What comes next
Images and video tools, then agents and automation (about 2 to 3 classes with n8n), then a project. Hosting, domains, backend and MCP and APIs will be taught in steps.

---

## Quick reference: which tool for what

| Need | Use |
|---|---|
| Build a voice agent quickly | **Vapi** |
| Phone numbers beyond US ones | **Twilio** (or an Indian provider such as Bolna) |
| A website from a plain description | **Lovable** |
| Write the prompt for Lovable or Vapi | **ChatGPT or Claude** |
| Let the agent book meetings | **Vapi + Google Calendar tools** |
| Log leads in a sheet | **Vapi + Google Sheets tool** |
| Transfer to a human | **Vapi transfer call tool** |

---

## Key takeaways

1. **A voice agent is transcriber (ears), model (brain) and voice (mouth), plus tools and a phone number.** Vapi runs them together.
2. **Latency and cost change with every part you pick.** Check both when you switch.
3. **Twilio gives phone numbers.** Vapi's own are US only. Indian use cases may need an Indian provider.
4. **Lovable turns a description into a published website.** Always publish again after changes.
5. **Let ChatGPT write your prompts.** Include your name and details, and use the PDF as the source.
6. **To add the voice agent to your site: copy the Assistant ID and Public API key, paste them into Lovable, and ask it to add the button.**
7. **Protect your keys and credits.** A public agent spends your credits for every visitor.
8. **Tools make an agent act.** Connect the integration, create the tool, add it to the assistant, publish.
9. **The demo is 80%. Testing and integrations are the other 20%.** Test like you would test a new employee.
