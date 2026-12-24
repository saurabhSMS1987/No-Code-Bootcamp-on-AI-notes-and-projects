# Day 10: Microsoft Copilot and Voice AI Agents

**27 June (AI Tools + Automation, chatbot creation).** Revision notes in simple words, with real-world examples.

---

## The big picture

Until now we mostly used **chatbots**. Today has two halves:

1. **Microsoft Copilot:** the AI that most people already have on their office laptop.
2. **Voice AI:** an AI that can **talk**, on the phone, in real time.

```mermaid
flowchart LR
    A["Chatbots<br/>(typing)"] --> B["Copilot<br/>AI inside Outlook, Excel, PowerPoint"]
    A --> C["Voice agents<br/>(speaking)<br/>Vapi, Retell, Bolna"]
```

**Teaching approach:** the instructor teaches the **concept first, then the tool**. If you understand the parts, you can use any tool and explain costs to a client.

---

## 1. Microsoft Copilot: how to use it

### Why Copilot exists (simple history)

- Microsoft owns **distribution**: Windows, Outlook, Excel, PowerPoint, Word, Teams. Most companies already run on them.
- Microsoft partnered with and invested in **OpenAI**. So it built a **wrapper** around GPT (the idea from Day 9) and put it inside its own products.
- Microsoft already handles **security and updates**, which is a big reason companies pick it, even when other AIs are stronger.
- Copilot appears as a **dedicated key** on many keyboards and in many places, even where people feel it is not needed.

**The instructor's description:** Copilot is a **corporate AI**. It is polished, careful and filtered, like how we behave in a conference room. It is not the flashiest AI, but it is the one most offices allow.

### Two versions (do not mix them up)

| | **Copilot (free, personal)** | **Microsoft 365 Copilot (work)** |
|---|---|---|
| Who | anyone, on the Copilot site or in Bing | people with a work account whose company has bought or enabled it |
| What | a simple chatbot, like other AIs | chat plus **agents**, plus Copilot inside Office apps |
| Agents | no | yes (if your company enables it) |
| Cost | free | paid, handled by your company |

```mermaid
flowchart TD
    A["Copilot"] --> B["Copilot Free<br/>plain chatbot, no agents"]
    A --> C["Microsoft 365 Copilot<br/>work account"]
    C --> D["Chat with your files and email"]
    C --> E["Agents (like Custom GPTs)"]
    C --> F["Inside Outlook, Excel,<br/>PowerPoint, Word"]
```

**Example of the free version:** ask "NBA results". It answers in conversation instead of just showing links.

---

## 2. Copilot 365

### Naming and plans (it really is confusing)

- **Office 365 is now Microsoft 365.** The word "Office" was dropped from the plan name, and Microsoft moved to subscriptions.
- **Personal plans:** Personal, Family and Premium. Which of them includes Copilot, and in which apps, is not obvious. Check the plan details.
- **Work accounts:** **Copilot Chat** is available at no extra cost to users on an eligible company subscription. **Microsoft 365 Copilot** (the full version inside the apps) is a **paid** business add-on.
- **Tip from class:** the easiest way to understand the offerings is to ask ChatGPT, "Explain Microsoft Copilot and Office 365 offerings." They change often.

### Your company decides what you get

- Every company's setup is different. One person may see more models, agents or features than a colleague at another company.
- **Examples seen in class:** one account showed only ChatGPT models in the model picker, while many companies also show Claude. **Copilot Cowork** exists, but the screen said "your account needs access and usage from your organization."
- If you cannot see agents, **ask your admin or manager**. They may need to give you a higher tier or enable it.
- If you have no work access, you can still learn the ideas, since they match ChatGPT and Claude.

### Is my data safe?

- Copilot sends your prompts to a GPT model, but Microsoft has **contracts with OpenAI** to treat company data separately, with its own data centres, and not to use it for training. The instructor said this is more believable than a normal consumer app, and it is why companies approve it.
- Still follow your own company's rules.

### Connected to your work

Because it lives inside Microsoft's ecosystem, it can use your **SharePoint, email, Teams chats and files**. Example: pick a file and ask, "Can you help me summarise this year?"

### Agents in Copilot (Custom GPTs, under a different name)

An agent is like an **intern with instructions and tools**.

```mermaid
flowchart TD
    A["Create agent"] --> B["Describe it in words, or use Configure"]
    B --> C["Name + description"]
    C --> D["Instructions (system prompt)"]
    D --> E["Knowledge sources<br/>(for example specific websites)"]
    E --> F["Tools (documents, images)"]
    F --> G["Suggested starter prompts"]
    G --> H["Create, test, then share"]
```

**Example built in class:** a "researcher" agent told to do complete research, give accurate numbers, and ask relevant questions of the user. Asked about "loop engineering" in AI, it searched and replied. Its first answer misread the topic as industrial control loops, and a clearer follow-up fixed it.

**Other agents the instructor made:** Daily Plan Guardian, Corporate Communication Crafter, Professional Email Writer, and an Analytics person for Excel and Word.

**How to use them**
- Open the agent from the list, **or** call it in any normal chat by typing **@** and its name. Typing **/** lets you pick a file or person.
- **Sharing:** you can share an agent with specific people or with everyone in your organisation, if your company allows it.
- Some agents are **built by Microsoft** (for example a Jira agent), but they need that tool to be connected and approved by your company.
- **Skills:** in the version shown, you create **agents, not skills**. The "@" list is effectively skills. Companies move slowly, so more may arrive later.

**Real-world idea:** create 10 to 15 agents for your daily tasks and reuse them across all the Office apps.

### Copilot inside the Office apps

| App | What was shown in class |
|---|---|
| **Outlook** | summarise email, "which emails need urgent replies?", draft a reply (even with an agent such as the email writer), make an email "more formal", include a technical document as context, **create a meeting** from an email |
| **Excel** | reads the whole workbook structure, builds assumptions, balance sheet and cash flow, with changes you can accept or undo. Formula quality had improved a lot |
| **PowerPoint** | builds slides from an Excel file (type **/** and pick the file), **asks clarifying questions first** ("what should the slide emphasise?"). The result is **editable slides, not images** |
| **Word / SharePoint** | works on your documents and files |
| **Not available** | Visio had no Copilot in the version shown. The video editor Clipchamp asked for a separate sign-up |

**Notes**
- In the demo company, Copilot could **draft** emails but not send them, for security.
- Compare the old way: attach the file to ChatGPT, copy the email in, ask, then copy the answer back. Copilot does all of it in one place.
- A deck made six months earlier looked far weaker than the current one. The instructor said ten editable slides took about 5 minutes, work that might take days by hand.
- A sample slide from class claimed a company's analysis found around **7 hours saved per leader per week**. This is a claim from that example, not a guarantee.
- Many people find Copilot popping up everywhere irritating. The instructor's view is balanced: it is not the best AI, but it is useful if you learn to use it well, and often it is the only one your company allows.

### Claude inside Microsoft Office (alternative)

- You can add **Claude as an add-in** in Excel and PowerPoint, from Microsoft's add-in store. You sign in with a **Microsoft account** (a Gmail address may not work) and need a **newer version** of Office, not an old or pirated one.
- It needs a **paid Claude plan** (about $20 per month at minimum, as said in class).
- In Excel it showed a skill-based audit of the selected cells, planning formula checks and reference checks.
- It may not work on an office laptop with company restrictions. Try it yourself first.
- **Never share company files with an outside AI without permission.**

### Not covered today (different products)

**Copilot Studio** and **GitHub Copilot / Copilot for VS Code** are separate. GitHub Copilot is a coding tool, closer to Claude Code and Cursor. **Power Automate** also came up and will be covered with automation. Do not confuse them with the Copilot above.

---

## 3. Audio with AI

A voice AI is not just a chatbot with a speaker. It has **parts**, and each part can be swapped.

### Speech to text (STT)

- STT turns your speech into text.
- **Simple demo in class:** use your computer's built-in dictation (a key on Mac, "Dictate" on Windows). It works, but makes mistakes, depending on the model.
- Better, specialised models exist (for example OpenAI and Gemini transcription models), and some apps are built on them.
- STT only **hears** words. It does not fix grammar or understand meaning. That is the brain's job.

### Text to speech (TTS)

- TTS turns the AI's text reply into a **voice**.
- Different voices come from different providers. You can even clone a voice, for example through ElevenLabs.

### Why "ChatGPT voice mode" is not the same thing

ChatGPT voice mode is a feature inside a chatbot. A **voice agent** is a system you build and attach to a **phone number** (or website), with your own prompts, tools and rules, so it can make or take real calls.

---

## 4. Vapi: how to use it

**Vapi** is a platform for building voice agents. The instructor used it because he knows it well, but the ideas apply to every similar tool.

**Getting started:** sign up with a simple (Gmail) account. It gives about **$10 of free credits**, enough to try things.

```mermaid
flowchart TD
    A["Sign in to Vapi"] --> B["Create assistant<br/>(blank or a template)"]
    B --> C["Pick the TRANSCRIBER (STT)"]
    C --> D["Pick the MODEL (the brain)"]
    D --> E["Pick the VOICE (TTS)"]
    E --> F["Write first message<br/>+ system prompt + files + tools"]
    F --> G["Publish"]
    G --> H["Test by talking to it"]
    H --> I["Attach a phone number<br/>(optional)"]
```

### The settings, one by one

| Setting | What it means | Real-world note |
|---|---|---|
| **Transcriber** | who converts speech to text | Deepgram is the usual choice. Others include Google, OpenAI and ElevenLabs. Some are English-only, some **multi-language** (usually costs more) |
| **Model** | the brain | OpenAI, Anthropic and others. Smarter models cost more and can be slower. Vapi shows latency and cost as you change it |
| **Voice** | the speaking voice | Vapi's own voices are faster. Picking ElevenLabs raised latency, because Vapi has to call another service |
| **First message** | how the call starts | for example, "Hello, this is Morgan from Growth Partners..." |
| **System prompt** | the instructions | role, how to speak, what to ask, when to stop |
| **Files and tools** | knowledge and actions | like giving a receptionist documents and a calendar |

**Templates:** pick a blank assistant, or a ready one such as a **lead qualification specialist** with a full prompt already written.

**Writing the system prompt:** you do not have to write it from scratch. Ask ChatGPT or Claude, explain what you want, and paste the result. Vapi can also generate it.

**Language:** a transcriber and voice can work in other languages. Multi-language speech recognition is better but costs more.

### Demo in class

An assistant called **Morgan** (from "Growth Partners", selling custom software) called on the demo and held a short, natural conversation: it greeted, asked about the business and industry, then asked about current systems and processes. The instructor answered as an IT consultant.

### Phone numbers

- You can buy a **US number** in Vapi (an area code is chosen). It uses a little of your credit.
- For Vapi's own numbers, only **US numbers** were offered at the time.
- To **call Indian numbers**, you need a telephony provider such as **Twilio**.

### Cost (and why it matters)

- The call in class showed a cost of about **$0.14 per minute**, which the instructor converted to about **13 rupees per minute**.
- **Is that expensive?** For the US it can be fine. For many Indian use cases it is expensive. So you must understand cost before promising a client anything.
- Costs change with the parts you pick. Changing the model or voice brought the rate down to about **$0.10 per minute**.
- Vapi **charges for hosting**. With deeper skill you can host it yourself and make it a fixed cost.
- The cost is **per minute of conversation**, so it depends on how many calls and how long they last.
- **Never free:** voice agents are costly for the companies, so you only get trial credits ($5 to $10), never a permanent free plan.

**How to talk to a client:** separate your costs first. If they say it is too expensive, say you will try for a lower cost after some testing. If they want multi-language, say that it may raise the price.

---

## 5. Why developers use Vapi

You *could* build a voice agent yourself. But then you need to connect and manage all of these:

| Piece | Why it is hard alone |
|---|---|
| Speech to text | pick one, handle many languages and accents |
| The LLM | connect and prompt it |
| Text to speech | pick a good, fast voice |
| **Telephony** | phone numbers, calls, carrier rules |
| **Tool calls and APIs** | calendars, CRMs, transfers |
| **Real-time handling** | keeping the delay short and handling interruptions |
| **Logs and monitoring** | knowing what happened on each call |

**Vapi does the plumbing.** You choose the parts, write the prompt and attach tools, and it runs the call. You can also **swap providers** (for example, change the voice or model) and see the effect on latency and cost at once.

**Real-world example:** an agency wants a receptionist agent for a clinic. With a platform, it builds, tests and connects a number in a day instead of writing the whole real-time call system.

**Also:** platforms like Vapi, Retell and Bolna all work in basically the same way, so learning one teaches the others.

---

## 6. Architecture of a voice agent

**Think of a human conversation:** your ears and brain turn the sounds into words (STT), your brain thinks (the LLM), and then you speak (TTS).

```mermaid
flowchart LR
    C["Caller speaks<br/>(phone or web)"] --> S["STT<br/>speech to text"]
    S --> L["LLM brain<br/>(instructions + knowledge)"]
    L --> T["Tools / APIs<br/>calendar, CRM, transfer"]
    T --> L
    L --> V["TTS<br/>text to speech"]
    V --> R["Reply spoken back<br/>to the caller"]
```

**The three core parts:** **STT (hear), LLM (think), TTS (speak).** Add **tools** for actions and **telephony** for the phone.

**Hiring analogy used in class:** think of hiring a receptionist. You give them (1) instructions on how to talk, (2) documents to read, and (3) tools like a calendar. The voice agent is the same, with an assistant, knowledge files and tools.

**Latency (delay):** every hop adds time. Each step (STT, LLM, TTS) makes a call to a provider and each call takes a moment. More hops and bigger models mean more delay. This is why picking an outside voice made the call slower.

**Cost:** each part has its own price, so the total is the sum. Provider choices change both cost and quality.

**Grammar and meaning:** STT will not correct mistakes. It writes what it hears. The LLM works out what the person meant.

---

## 7. Retell AI

**What it is:** another voice agent platform in the same family as Vapi. In class it was named alongside Vapi and Bolna as a tool where the basics are the same: an assistant with a transcriber, a model, a voice, a prompt, tools and a phone number.

**What was said about it:**
- The instructor has tried it and says the structure is **the same** as Vapi's.
- It offers ready-made solutions you can build and **sell to clients**. Pricing was said to include per-minute usage and **concurrency** (how many calls can run at once).
- It was **not demoed in detail**, so treat the platform details as unverified and check its site.

**Takeaway:** once you understand the voice-agent architecture, you can move between Vapi, Retell, Bolna and others easily. Compare them on price per minute, languages, voice quality, phone-number support and compliance.

---

## 8. Bolna AI

**What it is:** a voice-agent platform used in India, shown with demos in class. It gave about **$5 of starting credit** at sign-up (as shown).

### Templates

| Template | Demo |
|---|---|
| **Lead qualification agent** ("Sunil") | called about a **PGDM program**, asked if the person had graduated, their stream (engineering), and hostel preference. It then logged the answers and said a counsellor would follow up |
| **Customer support agent** ("Anika") | a support agent for a **shaving cream and razor** brand, which stayed on topic and said it could not help with marketing and sales queries |

**What impressed the instructor**
- The voice sounded natural, with **correct pauses**.
- It **switched to Hindi** when asked and stayed clear.
- It answered only on what it was **trained on**, like a receptionist who deals with one product. Off-topic questions were politely redirected.
- **Cost:** the demo screen showed about **$0.09 per minute**, and the balance went down as it was used.

### Phone numbers in India

- Buying an Indian number needs a **compliance application**, because phone numbers can be misused.
- A telephony provider such as **Twilio** can be connected.
- The flow stays the same: **transcriber, LLM, voice, telephony, platform**. Tools and inbound/outbound calling were left for the next class.

**Real-world example of use:** banks and companies now call people with voice agents for reminders and lead follow-up.

---

## Also covered in class (not on the outline)

### Common questions
- **Can a chatbot or voice agent go on my website?** Yes. A chat button, or even a voice agent, can be added to a site. This is coming in later classes.
- **Can I give the agent a phone number to call people?** Yes (outbound calls), covered later.
- **Any free voice assistant?** No permanent free plan. Only trial credits.
- **Visio and diagram tools:** one learner asked about generating Visio network diagrams from a prompt. Copilot did not support Visio in the version shown, and Claude gave only very simple single-line diagrams. A third-party tool may be needed.
- **Brochures in Claude:** Claude cannot generate images. It makes an HTML page, which you can open and save as PDF, though the page breaks may change. For image-based designs, ChatGPT's image tool or Nano Banana (next class) are better.
- **A trading business wanting quotations and tracking:** better to use proper business software first, then add automation (the n8n class will cover this) instead of building everything from scratch.

### What comes next
Tool calling for voice agents, then images and video tools, then automation (n8n).

---

## Voice agent checklist (added for revision)

1. **One clear job** (for example, qualify leads, book appointments, answer support for one product).
2. **Write the prompt well:** who it is, how to talk (short, voice-friendly sentences), what it must ask, what it must refuse, when to hand over to a human.
3. **Choose parts for the use case:** transcriber for the language, model for the cost and quality balance, voice for speed and naturalness.
4. **Estimate cost per minute** and per call before quoting a client.
5. **Test messy calls:** accents, noise, Hindi and English mixing, interruptions, off-topic questions.
6. **Compliance:** phone numbers, call recording consent and data rules. Regulated areas (banking, health) need extra care.
7. **Human fallback** for anything sensitive or unclear.

---

## Quick comparison

| Need | Use |
|---|---|
| AI inside the Office apps at work | **Microsoft 365 Copilot** (if your company enables it) |
| Same, but with a stronger model and a paid plan | **Claude add-in for Excel or PowerPoint** |
| Build a voice agent with a global platform | **Vapi** |
| Same idea, another platform | **Retell AI** |
| Voice agent for Indian use cases and Hindi | **Bolna** |
| Convert speech to text on your own computer | built-in dictation or an STT model |

---

## Key takeaways

1. **Copilot is a wrapper around GPT**, put inside Microsoft's ecosystem. Its strength is **distribution and security**, not being the smartest AI.
2. **Two versions:** free Copilot (a simple chatbot) and **Microsoft 365 Copilot** (agents and Office apps, paid, company-controlled).
3. **Your company decides** your models and features. Ask your admin if something is missing.
4. **Copilot agents = Custom GPTs.** Make 10 to 15 for your daily tasks and call them with **@**.
5. **Copilot Studio and GitHub Copilot are different products.** They are not the same thing.
6. **A voice agent = STT (hear) + LLM (think) + TTS (speak), plus tools and telephony.**
7. **Latency and cost both come from the parts you choose.** Know them before quoting a client.
8. **Vapi, Retell and Bolna work the same way.** Learn the concept once, then any tool.
9. **Voice agents are never free.** Plan costs per minute, test with messy calls, and keep a human fallback.
