# Day 8: AI Tools 1 (20 June)

Revision notes for the first AI-tools class: knowledge assistants (the LLM "brains"), where they came from, Custom GPTs, and open-source models you can run on your own computer.

Topics 1 to 9 follow the class outline. The section "Also covered in class" adds essential points that were taught but are not on the outline.

---

## The big picture

**Core idea from the class:** there are hundreds of AI tools, but they are all built on a few "brains" (LLMs). A brain can be trained and equipped for different jobs, like children sent to become writers, artists or coders.

```mermaid
flowchart TD
    B["The brain (LLM)<br/>ChatGPT, Claude, Gemini, Grok, Llama, DeepSeek ..."]
    B --> T1["Knowledge assistants<br/>(today)"]
    B --> T2["Research tools"]
    B --> T3["Image and video tools"]
    B --> T4["Voice and audio tools"]
    B --> T5["Coding tools"]
    B --> T6["Apps and agents"]
    T1 -. "next 3 to 4 classes cover the rest" .-> T2
```

- ChatGPT (30 Nov 2022) was the first big "opening" of the brain: ask anything, get a real answer, not an if-else reply.
- Seeing tools as one family of brains removes the fear of "too many tools to learn".
- Example: image tools such as GPT Image, Nano Banana, Seedance and Grok Imagine are just different "people" who learned to draw.

---

## 1. Knowledge Assistants (basic LLMs)

**Simple idea:** a knowledge assistant is a chat app on top of a brain. You type, it answers. Different brains differ in size, speed, focus and company style, but at the core each one is a chat model running on a company's servers.

```mermaid
flowchart LR
    U["You type a message"] --> S["Company server<br/>runs the brain"]
    S --> A["Answer (tokens)"]
    A --> U
```

| Assistant | Company | What to remember |
|---|---|---|
| ChatGPT | OpenAI | General-purpose all-rounder. Custom GPTs live here |
| Claude | Anthropic | Covered in depth earlier in the course. Skills, connectors, projects |
| Gemini | Google | Strong with Google data: mail, YouTube, tools. Fast "Flash" models |
| Copilot | Microsoft | Common in offices because companies already use Microsoft Office. A full session on it comes later |
| Grok | xAI (Elon Musk) | Strong on X (Twitter) data |
| Meta AI (Llama) and other open models | Meta, Google (Gemma) and more | Open-source brains you can download. See topic 9 |
| Sarvam AI | Sarvam | Listed on the class board as a company with its own models. Not demoed |
| DeepSeek | DeepSeek (China) | Open-source models that shook the market. See topic 9 |

**Left out of this list on purpose:** Perplexity, Manus and NotebookLM. They are products built on top of other brains (wrappers), so they come in later classes.

**Same ideas apply everywhere**
- All of them have a **context window**, a **knowledge cutoff** and a **usage limit**. Gemini shows a usage meter just like Claude.
- By default the app picks the **cheapest, fastest model**. You can choose a stronger model or a higher "thinking" level.
- You can change tone and style (concise, formal, tutor, and so on) with custom instructions.
- Paid plans exist for all of them. The class advice: **do not buy any tool yet.** Buy only after you know it fits your job (video work might need a video tool, customer care might need a voice tool).

---

## 2. "Attention Is All You Need"

**What it is:** the 2017 research paper by Google researchers that introduced the **transformer**, the design behind almost every modern LLM. Everything in topic 1 traces back to it.

- It explained the transformer architecture for the first time. The company gave the idea away openly without knowing how big it would become.
- Instructor's advice for this non-tech class: **know that it exists and why it matters, but do not try to read it.** It needs prerequisites (maths, deep learning).
- Real-world link: the class demo of a Custom GPT used this paper as its uploaded knowledge file.

```mermaid
flowchart LR
    P["2017 paper:<br/>Attention Is All You Need"] --> TR["Transformer architecture"]
    TR --> L["LLMs"]
    L --> C["ChatGPT, Claude, Gemini, Grok, Llama, DeepSeek"]
```

---

## 3. The journey of AI

**Simple idea:** each step built on the one before it. Scientists were always trying to copy how a human brain learns.

```mermaid
flowchart LR
    M["Maths"] --> P["Programming"]
    P --> D["Data science"]
    D --> ML["Machine learning"]
    ML --> DL["Deep learning"]
    DL --> N["NLP"]
    N --> G["Gen AI"]
    G --> A["AI (LLM assistants)"]
    A --> AG["Agentic AI"]
```

| Step | In plain words |
|---|---|
| Maths | the base of everything, including training |
| Programming | write rules so a computer does things for you |
| Data science | look at data and find what it says. Once called "the sexiest job of the 21st century" |
| Machine learning (ML) | give an algorithm data and it **learns** from it (still maths underneath). Works with images too |
| Deep learning (DL) | connect many artificial **neurons**, like a brain, and let it learn on its own from data |
| NLP (natural language processing) | teaching machines human language |
| Gen AI and AI | models that create text, images and more. The brain we use today |
| Agentic AI | brain plus memory plus tools, doing work for you |

- Technical terms like transformers and embeddings sit inside this journey. They are not needed for this no-code course.

---

## 4. ChatGPT: the generic use case

- **Best known for:** everyday, all-round work. The instructor called it one of the best models of the last 4 to 5 months.
- **Features inside the app:** image creation, deep research, custom GPTs. These are **features around the brain**, not the brain itself.
- **Model facts shown on OpenAI's developer page for the chat model:** text in and out, image input, and tools such as web search, image generation, file and code tools, and MCP.
- **Plans:** custom GPT creation needs a paid plan (at least the Go tier).
- **Privacy tip from class:** the incognito mode and "don't train on my data" settings are helpful, but for company data use only your **organisation-approved** tool.

---

## 5. Claude: the "smartest of all"

- The class board labels Claude as the smartest of the group. It was covered in depth in earlier classes (skills, connectors, projects, Cowork, Code).
- **Claude cannot create images.** It can **understand** images you give it, but drawing is a function Anthropic has not built. Image and video need a separate tool.
- A **skill file is just text instructions**, so in principle any AI can read it. Only Claude has built the whole application around skills.

---

## 6. Gemini: tools and YouTube

- Made by Google, so it works well with **Gmail, YouTube, Drive and other Google tools**.
- Fast models such as **Gemini 3.5 Flash** are good for quick answers.
- Google's model page shows the family clearly:
  - **Nano Banana** only makes images (it cannot give you text).
  - **Veo 3.1** makes video.
  - There are also audio, music, embedding and agent models.
- A usage meter shows how much of the limit you have used.

---

## 7. Grok: X (Twitter) related

- Made by Elon Musk's company, which also owns X.
- Because it comes from the same company, it can use **X data** easily, such as trends and posts.
- It works as a normal chat assistant, with its own paid tiers.

**Why different assistants feel different (company philosophy):** like Apple pricing a simple mug high because of its style, each company builds for its own strengths and data. Google leans on Google data, X leans on X data.

---

## 8. Custom GPT

**Simple idea:** a Custom GPT is **your instructions placed on top of a normal brain**. It is not a new model.

```mermaid
flowchart TD
    BR["Normal ChatGPT brain"] --> CG
    subgraph CG["Your Custom GPT"]
        N["Name and description"]
        I["Instructions"]
        CS["Conversation starters"]
        K["Knowledge files"]
        CP["Capabilities: web search, canvas, images, code"]
        AC["Actions: connect an API"]
    end
    CG --> SH["Share by link"]
```

**How to build one**
1. Describe what you want in plain words (you can even ask AI to write the setup).
2. Or fill in the fields yourself: name, description, instructions, starters, knowledge, model, capabilities.
3. Save and share the link. Others use it from **their own** usage allowance.

**Class demo:** a "mentor" GPT that explains AI with analogies and examples, with the transformer paper uploaded as knowledge.

**Good to know**
- The same feature exists in **Copilot** as an "agent" builder.
- Think of it as a **custom AI**. If it has no file to answer from, it may hallucinate or fall back on web search if that is on.
- It cannot run on a schedule, and you cannot call it from other apps through an API.
- A **skill** can do the same job. NotebookLM is better tuned for answering only from your documents.
- The class said this feature did not take off as much as ChatGPT expected, but it is still handy.
- Privacy: do not upload confidential company files unless your organisation approves.

---

## 9. Open-source models

### 9.1 Closed vs open

**Simple idea:** think of a recipe.

| | Closed source | Open source |
|---|---|---|
| Analogy | Coca-Cola, Pepsi or KFC. The recipe is secret | Maggi noodles, ORS, paracetamol. The recipe is public |
| In AI | ChatGPT and Claude keep their model files (called **weights**) secret | Companies share the weights so anyone can download and run them |
| Why | the model is their business | the community improves it, and the company benefits too |
| Examples | ChatGPT, Claude | Llama (Meta), Gemma (Google), Nemotron (NVIDIA), GPT-OSS (OpenAI), Qwen, GLM, DeepSeek |

### 9.2 Where it runs (a separate question)

```mermaid
flowchart TD
    Q["A model"] --> W{"Where does it run?"}
    W -- "company servers (cloud)" --> CL["Your data goes to someone else's server"]
    W -- "your laptop or your company server (local)" --> LO["Data stays with you"]
    LO --> NOTE["Only possible if the model is open source"]
```

- Closed vs open is **who owns the recipe**. Cloud vs local is **where you cook**. They are two different questions.
- Closed models can only run in the company's cloud. Open models can run **either** way.
- **ORS analogy:** order it from an online shop and your name and address go out. Mix it at home and nothing leaves the house.

### 9.3 Running a model on your own computer

**Tools used in class**

| Tool | What it is |
|---|---|
| **LM Studio** | an app to download and chat with local models. Easiest for beginners (the class tool) |
| **Ollama** | a similar app, also very common |
| **Hugging Face** | a website that works like an **app store for models** |

Think of LM Studio or Ollama as a **media player** (like VLC) and the model as the **file** it plays.

```mermaid
flowchart LR
    A["Install LM Studio<br/>(normal mode)"] --> B["Search for a model"]
    B --> C["Pick a size that fits your RAM"]
    C --> D["Download the file"]
    D --> E["Load and chat"]
    E --> F["Runs on your machine<br/>no internet, no charge"]
```

**Sizes and your hardware**
- Models come in sizes counted in **parameters** (billions). Bigger usually means more capable, but needs more memory. Example from Gemma 4: the smallest was about 4 GB and the 31 billion version about 19 GB.
- Pick a model your computer can handle, like choosing a recipe your kitchen can cook. The demo laptop had 16 GB of RAM, so it used small models (about 2.7 GB in RAM).
- A huge model such as GLM 5.2 (216 GB) will not run on a normal laptop. LM Studio even warns "likely too large".
- The file first takes **disk space**, then loads into **RAM** to run. Some models also use the GPU.
- Companies and rich individuals buy powerful machines (many Mac Minis, for example) to run bigger models.

### 9.4 What local models can and cannot do

| Good | Limits |
|---|---|
| **Free** to use (you pay with hardware and electricity) | Smaller models are much **weaker** than ChatGPT or Claude |
| Works **offline** | Small **context window** (the demo showed about 8,000 tokens) |
| **Data stays on your machine** | Features depend on the model: files, images, tools may not work |
| Good for emails, simple support, internal chat, some coding | Can be wrong, for example about today's date |
| Can be **fine-tuned** by experts (a different, harder skill) | No Claude-style skills. Just give it instruction text |

- Tokens, context window, cutoff date and hallucination all work **exactly as they do in ChatGPT or Claude**.
- Thinking text still counts as tokens (and cost, when you pay by usage).
- If a local setup uses **web search or an API**, then some data can leave your machine. Fully offline use keeps everything inside.
- You cannot add skills the Claude way, and "custom GPT" is a ChatGPT feature. The same idea there is simply starting a chat with your instructions.

### 9.5 Why this matters: DeepSeek

- When DeepSeek's open-source R1 model launched (January 2025), Nvidia and other AI stocks lost about **$1 trillion** in value in a day, as quoted in class.
- Reason: a free, open model close to the top paid ones threatens the paid business model.
- The full DeepSeek model (671 billion parameters, about 404 GB) is too big for a normal PC, but a large company can buy the machine and **cancel paid subscriptions**.

**Why companies still use Copilot, Claude and ChatGPT**
- Open models are often not as good for the job.
- Running and scaling them needs **infrastructure and talent**.
- Many companies simply prefer an approved, ready-made service.

**When local is the answer:** if your manager says "we want AI but our data must never leave", running a model locally (or on your company's own servers) is the way. Banks and similar firms may buy expensive machines for this reason.

```mermaid
flowchart TD
    Q["Need AI for a task"] --> P{"Must the data stay inside?"}
    P -- "yes" --> L["Local or company-hosted open model"]
    P -- "no" --> S{"Need the smartest model?"}
    S -- "yes" --> CL["Closed cloud model<br/>(Claude, ChatGPT, Gemini)"]
    S -- "no, simple task, low cost" --> LO2["Open model, cloud or local"]
```

---

## Also covered in class (not on the outline)

### The brain is not the app
- An AI **app** = a brain + features (images, deep research, GPTs, tools).
- Do not mix them up. Image creation is a **ChatGPT feature**. Claude's brain does not draw.

### Models have inputs and outputs (modalities)
- Almost all models handle **text** in and out. Beyond that it varies: some take images, some produce only images, video or audio.
- Example: Nano Banana (images only), Veo (video), an embedding model (for search).
- A model's page lists what it supports. Check it before expecting a feature.

```mermaid
flowchart LR
    T["Text in and out<br/>(all LLMs)"] --> I["Image input<br/>(Claude, ChatGPT)"]
    T --> IO["Image output<br/>(Nano Banana, ChatGPT images)"]
    T --> V["Video output<br/>(Veo)"]
    T --> AU["Audio and music"]
```

### How an LLM "knows" things
- An LLM does **not** store data like a database. Training adjusts its **weights** (numbers), like our brain being tuned by learning.
- It answers using what it learned, plus tools such as search if available.
- **Web search** works through search APIs (not only Google). When the brain lacks knowledge, it sends a query, reads the results and answers. It cannot see private or locked data.
- Because training changes weights, "teaching" a model your files is different from uploading them to a chat.

### Rules for using AI tools at work (from the opening of the class)
1. Do not buy tools until you know they fit your job.
2. Keep company, client and personal data out of public AI tools unless your organisation approves.
3. Follow your company policies and regulations. Do not install unapproved software on an office laptop.
4. Prefer **approved, enterprise-grade AI** with proper security and governance. Opt-out and incognito settings are not a guarantee.
5. Join the class from a laptop and take notes instead of watching passively.

---

## Key takeaways

1. All AI tools are built on **brains (LLMs)**. Learn the brain, and the many tools make sense.
2. **Attention Is All You Need** (2017) gave us the transformer behind every modern LLM.
3. The journey: Maths → Programming → Data science → ML → DL → NLP → Gen AI → AI → Agentic AI.
4. ChatGPT is the all-rounder. Claude is the smartest of the group but cannot draw. Gemini is strong with Google data. Grok is strong with X data.
5. **Features are not the brain.** Check what a model can take in and give out.
6. A **Custom GPT is just your instructions** on a normal brain.
7. **Closed vs open** is about who owns the recipe. **Cloud vs local** is about where it runs.
8. Local open models are **free, private and offline**, but smaller and weaker. Match the model size to your RAM.
9. For company data, use only **approved tools**, or run a local model.
