# Day 7: AI vs Automation vs Agents (14 June)

Revision notes for the session on AI vs automation vs AI automation vs agents, plus a tour of AI tools.
Topics 1 to 9 follow the class outline.

> **How to read the demos:** the instructor built them in **n8n**, a visual workflow tool. It will be taught properly later. For now, think of each node as a box in a flowchart.

---

## The big picture

```mermaid
flowchart LR
    AI["AI = BRAIN<br/>thinks, but cannot act"]
    AUTO["Automation = RULES<br/>acts, but cannot think"]
    AI --> AIA["AI automation<br/>automation + an AI step"]
    AUTO --> AIA
    AGENT["AGENT = brain + memory + tools<br/>decides WHICH tool to use"]
    AI --> AGENT
    AGENT -. "can sit inside as one node" .-> AIA
    AIA --> KING["Rule of thumb:<br/>automation is still the king"]
```

One-line memory aids:
- **AI** is a man-made brain.
- **Automation** is "if this, then that".
- **AI automation** is automation plus a brain at one step.
- **Agent** is a digital human, or an intern, with a brain, memory and tools.

---

## 1. What is an AI?

**Simple idea:** humans solve problems with three things. An AI is just the first one, built by people.

| Human has | Used for | In AI terms |
|---|---|---|
| Brain | thinking | the AI model (LLM) |
| Memory | remembering | stored history, preferences, knowledge |
| Tools (hands, eyes, ears, mouth) | acting | apps, search, email, calculator |

```mermaid
flowchart LR
    H["Human brain"] -- "trained on experience, reading, observing" --> HD["Reason, connect, decide"]
    M["LLM (AI brain)"] -- "trained on vast amounts of data" --> MD["Inference: reason and give an answer"]
    HD --> L1["Communicates in language"]
    MD --> L2["Communicates in tokens"]
```

- **LLM** = Large Language Model. ChatGPT, Claude and Gemini are different brains, like different people.
- **Inference** = reaching a conclusion from evidence and reasoning. This is what the model does when it answers.
- **A brain without action is only a brain.** Early ChatGPT could write a perfect email but could not send it. It had no tools and no web search.
- **Real-world example:** thinking "I will be the richest person" does not make you rich. You must act.
- **Proof that search is a tool, not part of the brain:** switch off the web-search tool and ask "Who is the current president of X?" The model can no longer answer reliably. Capabilities like search are added around the brain.

---

## 2. What is Automation?

**Simple idea:** software that does repetitive, rule-based work for you, so you do not have to.

- Automation is **old**, much older than AI. It is not an AI-era idea.
- 1G, 2G and 5G are telecom upgrades, not automation milestones.

```mermaid
flowchart LR
    A["18th century<br/>Factory and industrial revolution"] --> B["1950<br/>Factory automation"]
    B --> C["1980<br/>ERP"]
    C --> D["2000<br/>Workflow engines"]
    D --> E["2020<br/>RPA"]
    E --> F["2026<br/>AI automation"]
```

- **RPA (Robotic Process Automation):** software bots that copy what a person does on screen, like data entry, form processing or file transfer.
- **Everyday examples:** the OTP you get on login, the out-of-office auto-reply in Outlook, and even your morning routine (wake, brush, get ready).

**Demo in class:** an automation checks Gmail every minute. For every new email it sends the same fixed reply: "Thanks for reaching out to me." No AI is used.

**Watch out:** if the automation replies to emails from your own address, it can reply to its own reply forever. Add a condition: "only reply if the sender is not me."

---

## 3. Automation follows rules

**Simple idea:** automation is **deterministic**. Same input gives the same output, every time.

- The auto-reply always sends the same sentence, whoever writes in.
- AI is **not deterministic**. If you say "hi" to ChatGPT twice, you may get two different replies.

```mermaid
flowchart LR
    T["Trigger<br/>new email"] --> C{"Rule met?"}
    C -- "yes" --> A["Action<br/>send fixed reply"]
    C -- "no" --> S["Do nothing"]
```

**Do you need AI at all?** Often not.
- A problem like "reply with a fixed message" needs only automation. Adding AI wastes money and adds risk.
- Automation is **faster and cheaper to build**. Many real problems need automation and no AI.
- The instructor's advice: first think logically about the problem, then decide whether AI is needed. People who add AI "because it is the AI era" often make bad decisions.

---

## 4. Automation is fast but not intelligent

Automation is fast and reliable, but it **cannot think or adapt**.

**Example:** the same fixed reply goes out to both of these emails.
- "I never want to talk to you, you are the worst teacher."
- "I have 1 million dollars for you. Send me your address in the next 5 minutes."

A person would answer these very differently. Automation cannot tell them apart.

| Automation is good at | Automation is bad at |
|---|---|
| Speed | Understanding meaning |
| Reliability | Handling new situations |
| Repeating fixed steps | Judging spam vs a real query |

This gap is exactly where AI helps.

---

## 5. Traditional automation vs AI automation

> The outline says "Traditional AI vs AI Automation". In the class demo the comparison was traditional automation vs AI automation, so that is what these notes cover.

**Equation to remember:** Automation + AI = **AI automation**. (It is not "AI + automation = agent".)

**Same email problem, two versions:**

```mermaid
flowchart TD
    subgraph T["Traditional automation"]
        T1["New email"] --> T2{"Sender is not me?"}
        T2 -- "yes" --> T3["Send fixed reply"]
    end
    subgraph AIA["AI automation"]
        A1["New email"] --> A2{"Sender is not me?"}
        A2 -- "yes" --> A3["LLM step<br/>Is this a real query?<br/>If yes, write a reply"]
        A3 --> A4{"Legitimate = true?"}
        A4 -- "yes" --> A5["Send the written reply<br/>and mark as read"]
        A4 -- "no (spam, promo)" --> A6["Stop"]
    end
```

- In the demo, the LLM step returned three things: `legitimate` (true or false), a **reasoning** line, and a drafted **reply**.
- Test email: "What is RAG?" The AI judged it a legitimate query and wrote a proper answer.
- The model used was a small, cheap one (named in class as GPT 5.4 mini). Simple jobs do not need expensive models.
- This was **not possible** with plain rules, because deciding "is this a real question?" needs understanding.

| | Traditional automation | AI automation |
|---|---|---|
| Decisions | fixed rules | AI judges the content |
| Output | same every time | tailored to each input |
| Cost and speed | very cheap, instant | cost per AI call, slower |
| Best for | structured, predictable work | messy, human-language work |

---

## 6. The 3 components of an agent

**Simple idea:** an agent is a **digital human**. The easiest picture is an **intern** you hire.

```mermaid
flowchart TD
    G["Goal or message"] --> AG
    subgraph AG["AGENT"]
        B["BRAIN<br/>LLM that thinks and decides"]
        M["MEMORY<br/>past chats, preferences, knowledge"]
        TL["TOOLS<br/>Gmail, calculator, web search, ..."]
    end
    AG --> R["Result or action"]
```

| Part | Intern analogy | In practice |
|---|---|---|
| Brain | the intern's intelligence | any LLM (OpenAI, Claude, Gemini and others) |
| Memory | what the intern remembers about you | chat history, likes and dislikes, facts. Can be a database, an Excel sheet or even pen and paper |
| Tools | the laptop and accounts you hand over | send email, calculator, Wikipedia, calendar |

- **An LLM alone has no memory and no tools.** It is just the brain. It does not remember you and cannot do anything.
- In the demo the agent had: an OpenAI chat model, "simple memory" (remembers recent messages), and tools (send Gmail, calculator, Wikipedia).
- Each tool has fields (to, subject, message). A button lets the **AI fill these in** from the conversation.
- Using an LLM through a workflow tool needs a **paid API** account.

---

## 7. How an agent works

**Simple idea:** the agent reads the situation and **chooses whether and which tool to use**. You are not drawing the path in advance.

```mermaid
flowchart TD
    U["User message"] --> BR["Agent brain reads message and memory"]
    BR --> D{"Which action fits?"}
    D -- "just talk" --> RP["Reply in chat"]
    D -- "needs maths" --> CA["Use calculator tool"]
    D -- "asked to email" --> GM["Use Gmail tool"]
    CA --> BR
    GM --> BR
    RP --> OUT["Answer"]
```

**Demo results:**
- "Hi" → the agent just replied.
- "What is 5 plus 5?" → it answered and did **not** send any email.
- "Send an email saying..." → it used the Gmail tool and the email arrived.

The agent decides from **context**. If you do not ask for an email, it will not send one.

### The big lesson: automation is still the king

Two demos proved this. Many founders believe "add an AI or agent and it will run my whole workflow." That is not true.

```mermaid
flowchart LR
    TR["Trigger"] --> AIN
    subgraph SCOPE["Agent's scope: only its own tools and output"]
        AIN["AI or agent node"]
    end
    AIN --> NEXT["Next node, for example send email or WhatsApp<br/>ALWAYS runs, whatever the AI said"]
    NEXT --> END["End"]
```

- **Demo A (AI step whose output is not used):** trigger → read an email → ask the LLM "should I reply?" → send a fixed "hi". The email **always** arrives. The LLM's answer changes nothing because nothing reads it.
- **Demo B (agent, then a normal send node):** the agent was told "do not send an email" and obeyed. But the **separate send-email node after the agent still sent one**. The agent controls only the tools inside it, not the nodes after it.

**Rules that follow:**
1. A workflow runs from start to end. Every node in a straight line runs.
2. AI or an agent is **one node**, not the owner of the workflow.
3. To make a later step depend on AI, you must add an **IF condition** that reads the AI's output. Then that step is rule-driven again, which is fine.
4. **If the process is wrong, AI cannot fix it.** Fix the process first, then add AI. (Garbage in, garbage out.)

---

## 8. What is AI automation?

**AI automation = a normal automation with AI added at one or more steps.**

| | Steps | Who chooses the path? | Example |
|---|---|---|---|
| Automation | fixed | the rules you wrote | auto-reply "Thanks for reaching out" |
| AI automation | fixed order, with an AI step | you fixed the order. AI improves the content at that step | draft a personalised reply, then send |
| Agentic AI automation | the agent picks its tools | the agent decides, inside its own box | agent chooses to email, search or calculate |

```mermaid
flowchart LR
    S["Trigger"] --> R1["Rule step"]
    R1 --> AIs["AI step<br/>classify, summarise or draft"]
    AIs --> R2["Rule step"]
    R2 --> OUT["Output"]
```

Why add AI to automation? The automation gets **smarter** (understands text, drafts, classifies) while keeping a **predictable skeleton**.

---

## 9. Different AI tools for different purposes

**Simple idea:** every tool is built on a brain like the ones above. Brains are trained for different jobs, just as people become doctors, designers or singers. One brain plus the right tools can do many jobs.

| Purpose | Example tools |
|---|---|
| Writing and general chat | ChatGPT, Claude, Gemini, Copilot |
| Research | Perplexity |
| Coding | Claude Code, Cursor, GitHub Copilot, Google Antigravity |
| Video and avatars | HeyGen (shown as the avatar example), Sora |
| Images and drawing | Midjourney, Nano Banana, ChatGPT images |
| Voice | ElevenLabs |
| Notes and docs | Notion AI, NotebookLM |
| Building apps without code | Lovable, Bolt |
| Voice agents | Vapi |
| Automation (not a brain) | n8n, Zapier, Make |
| Hosting and servers | Hostinger, AWS |

Do not fear the "hundreds of tools". They all fit into these few jobs.

### Wrapper idea

A **wrapper** is an app that uses another model inside it and presents it as its own product.

```mermaid
flowchart TD
    FM["Foundation models<br/>ChatGPT, Claude, Gemini"] --> W1["Perplexity"]
    FM --> W2["Cursor"]
    FM --> W3["Lovable"]
    FM --> W4["Notion AI"]
    W1 --> X["Added value:<br/>custom instructions + extra tools + good UI"]
    W2 --> X
    W3 --> X
    W4 --> X
```

- A wrapper is not "just a copy". It adds a **system prompt**, extra **tools** and a better interface. You could not recreate Perplexity just by having access to a model.
- Same brain does not mean same product. Claude Code and Google Antigravity can use similar models, but they differ in setup and approach, like two burger chains using the same potatoes and buns.
- **Ollama** only gives you another brain (models run on your own machine). It is not one of the use-case tools above.
- Copilot is common in offices, but plans differ a lot by company.

---

## Key takeaways

1. **AI is the brain. Automation is the rules. Agent is a digital intern with brain, memory and tools.**
2. Automation + AI = **AI automation**. Agents are a different idea.
3. **Do not add AI unless the problem needs thinking.** Many jobs need only automation.
4. **An AI or agent node controls only its own box.** Every other node still runs. Automation is the king.
5. To make later steps depend on AI, use an **IF condition** on its output.
6. A wrong process stays wrong when you add AI. **Fix the process first.**
7. Hundreds of AI tools boil down to a few jobs. Most are **wrappers** over a few foundation models.
