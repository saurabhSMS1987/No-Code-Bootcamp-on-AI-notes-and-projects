# Day 2 Notes: The Big 3 Assistants, Hallucinations, Memory, Temperature & the AI Ecosystem

**Session:** 24 May, Day 2: The Big 3 Assistants (ChatGPT, Gemini, Claude)
**Scope:** Only the topics from the Day 2 outline.

---

## 1. What is hallucination?

A **hallucination** is when AI gives a wrong answer with the same confident tone as a right one.

**Why it happens:** an LLM predicts *likely* text. It does not check facts. It fills gaps with what *sounds* right.

| Cause | Simple explanation | Real-world example |
|---|---|---|
| **Pattern completion** | It predicts the next likely words, not verified facts | Asked how many "r"s are in "strawberry," older models guessed instead of counting |
| **Training data gaps** | It was never trained on that information | Asked for your company's HR policy, it invents one |
| **High temperature** | More randomness = more creative guesses | Creative settings make up details more often |
| **Knowledge cutoff** | It knows nothing after its training date | Asked "who is president of Venezuela?" it answered from old data until web search was turned on |
| **Context window full** | Older info has dropped out, so it forgets who you are | After a long chat, it doesn't know your name |

**Exam-style analogy from the session:** a student in a viva who was never taught to say "I don't know" answers every question confidently, even when unsure.

## 2. High risk: always verify

| Type | Example |
|---|---|
| **Contact details** | Phone numbers, email addresses |
| **Legal clauses** | Contract wording, laws, compliance rules |
| **Statistics & data** | Market size, percentages, financial figures |
| **Recent events** | News or anything after the knowledge cutoff |
| **Quotes from people** | Who said what, word for word |

## 3. Low risk: generally safe

| Task | Example |
|---|---|
| **Writing & editing** | Drafting an email, polishing a paragraph |
| **Brainstorming** | 20 campaign ideas, option frameworks |
| **Summarizing your docs** | Condensing a report you uploaded |
| **Reformatting** | Turning notes into a table or bullet list |
| **Reasoning & analysis** | Thinking through a problem you have fully described |

## 4. How to reduce hallucinations

- **Give it the right tools:** internet access for current news, a calculator for math.
- **Use agents where possible.** Agents work in a loop: they act, check the result, and try again. A plain LLM answers once with no check.
- **Verify high-risk answers** with a trusted source.
- **Keep chats short and focused** (see Day 1 context window notes).
- **Lower the temperature** for precise tasks.
- **Never trust AI blindly.** Treat it as a fast first draft.

## 5. Short-term vs. long-term memory

| | Short-term memory | Long-term memory |
|---|---|---|
| **What it is** | The current chat (the context window) | Facts saved outside the chat |
| **Lasts** | Until the chat fills up or you start a new chat | Until you delete it |
| **Example** | "Write code in Python" works only in this chat | Saved preference: "Always give code in Java" works in every new chat |
| **Forgets when** | The window fills up (the oldest messages drop out) | You delete it |

**Memento analogy from the session:** the protagonist forgets things after a short time. Short-term memory works like that: once it's gone, it's gone.

**Key points:**
- Memory depends on **volume** (how much text fits), **not time**. Resuming an old chat sends all its messages again.
- Saved memories count as tokens when they are sent.
- You can view, edit, and delete saved memories in the AI's settings (for example, under Personalization in ChatGPT).
- **Incognito chats** are not saved to memory.
- **Projects** group chats together. Project instructions and files are sent with every chat in that project.

## 6. Hermes Agent

- An example of an agent that **keeps long-term memory and improves over time**.
- Everything you teach it is stored, so it grows with you. The session called it a "self-improving AI agent."

## 7. Temperature: what it is

**Temperature** is a setting that controls how **random or creative** an AI's answer is.

- It works like a knob: **cold = predictable, hot = surprising.**
- You **cannot** set it in the consumer web apps (ChatGPT, Claude, Gemini chat). It appears when you build applications using the API.
- Temperature is not a direct cost. It can still raise token use, because creative answers are often longer.

## 8. Temperature spectrum

```mermaid
flowchart LR
    A["0.0 Deterministic<br/>Same answer every time<br/>Best for: finance, code, facts"] --> B["0.5 Balanced<br/>Some variety, still coherent<br/>Best for: sales, general work"]
    B --> C["1.0 Creative<br/>Surprising, more random<br/>Best for: brainstorming, marketing copy"]
```

**Example from the session:** the same prompt "hi" at low temperature returned "Hello, how can I help you today?" every time. At high temperature, the answers varied each time.

**Example of risk:** if the income tax rate is 15%, a very high temperature might produce 20%.

**Session guidance by role:**
- **Finance, HR, technical/coding:** low
- **Sales:** middle
- **Marketing and creative work:** high
- **Research:** close to zero, but not exactly zero (around 0.2)

**Important:** temperature alone **does not stop hallucinations**. Tools, verification, and good sources do.

## 9. Saved memories (in practice)

- Ask: "Always remember I prefer answers in Java." The AI saves this as a memory.
- In a new chat, ask for a binary search code with no language mentioned. It answers in Java.
- You can say "for this chat, use Python." That overrides the saved preference for this chat only.

## 10. The 4 waves of AI

```mermaid
flowchart LR
    W1["Wave 1: PREDICT<br/>Data science, ML<br/>Spam filters, loan approvals,<br/>Netflix recommendations"] --> W2["Wave 2: CREATE<br/>Generative AI<br/>ChatGPT launched Nov 2022<br/>Writes emails, images, code"]
    W2 --> W3["Wave 3: THINK<br/>Reasoning models<br/>Step-by-step thinking,<br/>math, logic, planning"]
    W3 --> W4["Wave 4: ACT<br/>AI agents<br/>Does tasks for you,<br/>sends emails, runs tools"]
```

| Wave | Core idea | Simple example |
|---|---|---|
| **1. Predict** | Learn patterns from data to make decisions | Spam filter, loan approval |
| **2. Create** | Generate new text, images, code | Write an email with ChatGPT |
| **3. Think** | Reason step by step before answering | Solving multi-step math |
| **4. Act** | Take actions with tools | Agent books slides, sends emails, pays |

**Speed of change (session):** Wave 1 took decades. Wave 2 took about 2 years. Wave 3 took about 18 months.

**Limits today:** hallucination risk is still high in multi-step tasks, and agents with system access raise security concerns.

## 11. The AI ecosystem map

Every AI tool has two layers.

```mermaid
flowchart TB
    subgraph APP["Application layer (the product you use)"]
        A1["Writing & research<br/>ChatGPT, Claude, Perplexity, NotebookLM"]
        A2["Images<br/>Midjourney, Canva AI, Ideogram"]
        A3["Video & voice<br/>HeyGen, Sora, ElevenLabs"]
        A4["Automation<br/>Zapier, Make, n8n"]
        A5["Building<br/>Lovable, Bolt, Claude Code"]
    end
    subgraph FOUND["Foundation layer (the brain)"]
        F1["Anthropic: Claude"]
        F2["OpenAI: GPT"]
        F3["Google: Gemini"]
        F4["Meta: Llama"]
    end
    APP --> FOUND
```

- **Foundation models** = the raw "brain," built by big AI companies.
- **Application layer** = products built on top of those brains. Many apps use the same model underneath.
- **Real-world example:** Perplexity can run on GPT or Claude underneath. When the brain improves, the apps built on it improve too.
- **Analogy:** foundation models are raw ingredients; the application is the final dish.

## 12. The big 3 assistants: which to use for what

| Task | Best fit (per session) | Why |
|---|---|---|
| **Analyze a long document (~50 pages)** | Claude | Strong with long text |
| **Generate many ad copy variations** | ChatGPT | Good for everyday, varied output |
| **Research a competitor or news topic** | Perplexity or Gemini | Built for searching the web |
| **Write a quarterly board report** | Claude | Strong writing and analysis |
| **Build a dashboard app** | Claude Code or Lovable | Built for making apps |

**Session point:** no single AI is "the best." It depends on the task.

## 13. Claude: the basics

- **Anthropic** owns Claude. Claude's models come in tiers: **Haiku** (fastest, cheapest), **Sonnet** (middle), **Opus** (most capable, more expensive).
- **Choose the right tier:** using Opus for a simple email is like hiring an experienced expert to write a short note.
- **Claude's chat is stateless:** it does not remember you. Each message sends the chat history again.
- **Voice mode** works by converting speech to text (input), then text back to speech (output).
- **Incognito chats** are not saved to memory or used for training.

## 14. What is a Project in Claude?

A **Project** is a folder for related chats.

- **Instructions:** sent with every chat in the project (for example, "this client is in the US, use dollars and Los Angeles time").
- **Files:** uploaded once and available across the project's chats.
- **Project memory:** builds up over time as you chat.

**Example from the session:** create a project for a US client with instructions, then ask for "a hello email to client." Claude uses the instructions without you repeating them.

## 15. Claude Code and Claude Cowork

Both use the same Claude brain, trained for different jobs.

| | Claude Code | Claude Cowork |
|---|---|---|
| **For** | Developers | Non-developers |
| **Output** | Creates files and code | Creates files and completes tasks on your computer |
| **Where** | Terminal / VS Code | Desktop app |
| **Analogy** | Students trained for coding | Students trained for marketing or sales |

- Both are **application layers** on top of Claude.
- The session noted that Cowork's early tagline was "Claude Code for everything else."
- Claude Code works without coding knowledge in this course (taught step by step).

## 16. Quick homework (from the session)

- Read the industry playbooks shared in the course resources.
- Create a Claude account and follow the quick-start guide.
- Save a memory, create a test project, and upload one PDF.
- Make a prompt library (a Notion page or Google Doc).

---

## Key takeaways

1. **Hallucination** = confident but wrong. It comes from predicting likely text, not checking facts.
2. **Verify high-risk** content (contacts, legal, numbers, recent events, quotes).
3. **Short-term memory** = this chat. **Long-term memory** = saved outside the chat.
4. **Temperature** controls randomness: low for precision, high for creativity.
5. AI has moved through **4 waves**: Predict, Create, Think, Act.
6. **Foundation models** are the brain. **Applications** are the products built on top.
