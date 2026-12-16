# Day 1 Notes: How LLMs Work

**Session:** 23 May, Day 1: AI Foundation, landscape & how LLMs reason
**Scope:** Only the topics from the Day 1 outline.
**Prices and context sizes as of December 2026.** Recheck Anthropic's pricing page before relying on exact numbers.

---

## 1. What is a token

- A **token** is a small chunk of text that an LLM reads and writes. Think of it as the AI's currency.
- A token is **not** a word. On average, one token is about **¾ of a word**.
- **Example:** "disproportionate" splits into *dis* + *proportionate*, which is 2 tokens.
- **Example:** "Hi, how are you?" is about **5 tokens**.

## 2. Why it matters

- You are **charged per token**, for both what you send (input) and what the AI sends back (output).
- The **context window** is measured in tokens, so tokens also decide how much the AI can handle at once.
- Rule of thumb: **1,000 tokens ≈ 750 English words**.
- Long prompts and long chats = more tokens = higher cost and faster usage limits.

## 3. How tokenization works

- Before the AI reads your text, it is **cut into tokens**. Each token gets an ID number.
- Common short words are usually 1 token. Long or rare words split into 2 to 3 tokens.
- Spaces and punctuation count too.
- **Each model has its own tokenizer.** Claude's newest tokenizer produces about **30% more tokens** for the same text than Sonnet 4.6 and earlier models did.
- Images and video are also converted into tokens. An image uses far more tokens than a sentence.

## 4. The three most important models

| Company | Model family | Simple way to think about it |
|---|---|---|
| OpenAI | **ChatGPT** | The most widely used AI |
| Google | **Gemini** | Google's AI model |
| Anthropic | **Claude** | Comes in several sizes (below) |

**Claude's sizes** (the session's analogy: Einstein vs. you):
- **Fable**: Anthropic's top tier, the most capable and most expensive
- **Opus**: biggest "brain" among everyday models, very capable, higher cost
- **Sonnet**: middle ground, strong quality at a moderate cost
- **Haiku**: smallest "brain," fastest and cheapest

## 5. Claude pricing model

- **API pricing** is pay-as-you-go, billed **per million tokens (MTok)**, with input and output priced separately. There is no subscription fee for the API.

| Model | Input (per 1M tokens) | Output (per 1M tokens) | Context window |
|---|---|---|---|
| Fable 5.1 | $10 | $50 | 1M |
| Opus 5.5 | $4 | $20 | 1M |
| Sonnet 5.5 | $2 | $10 | 1M |
| Haiku 5.5 (prompt up to 100K tokens) | $0.10 | $0.50 | 1M |
| Haiku 5.5 (prompt over 100K tokens) | $0.50 | $2.50 | 1M |

- **Cache reads** (reusing repeated text) cost a fraction of the normal input price.
- **Subscriptions (Pro, Max, etc.)** are a fixed monthly fee with usage limits. Long chats use up your limit faster.
- Analogy from the session: a subscription is like an **all-you-can-eat buffet with limits**. The API is like **paying per dish**.

## 6. Input vs. output tokens

**Which is more expensive? Output tokens.** On Claude's current models, output costs **5× the input price**.

- **Input** = your message + chat history + files. The AI has to read and understand all of it.
- **Output** = the AI's reply. The AI must think, predict each word, and generate it, which takes more processing.
- **Real-world example:** Give someone a 500-page book and ask for a 5-minute summary. Reading the book is the input. Writing the summary is the costly part.
- **Tip from the session:** Ask for shorter answers when you don't need long ones.

## 7. LLM workflow

```mermaid
flowchart LR
    A[1. Input text<br/>your prompt] --> B[2. Tokenization<br/>text split into tokens]
    B --> C[3. Neural processing<br/>patterns matched in the network]
    C --> D[4. Prediction<br/>next token is chosen]
    D --> E[5. Output<br/>words appear one by one]
    D -. repeat for every token .-> D
```

- An LLM is a **next-word (next-token) predictor**. It guesses the next token again and again until the reply is done.
- **Autocomplete** on your phone works the same way, but on a tiny scale (your typing history).
- **LLM** = trained on billions of books, articles and websites, so it can handle far more complex tasks.

## 8. What is a context window

- The **context window** is the AI's **working memory**: the amount of text (in tokens) it can consider in one go.
- The AI is **stateless**. It does not remember you between messages.
- **Every time you send a message**, the app re-sends the whole conversation (system instructions, earlier messages, earlier replies) plus your new message.
- So the chat gets **bigger with every turn**, and so does your cost.
- **Size today:** Fable, Opus 5.5, Sonnet 5.5 and Haiku 5.5 have **1M tokens** (about 750,000 words). Other Claude models have **200K tokens**.

**Example from the session:** the first message is 5 tokens, the reply is 100, your next message is 15 tokens. The third message sends about 120 tokens of history plus the new one.

**The four-part framing from the outline** (Goal, Context, Action, Output) was not explained in these words in the session. Here is how it maps to what was taught:

| Part | Meaning |
|---|---|
| **Goal** | What you want (your request) |
| **Context** | Everything sent along with it: instructions, history, files |
| **Action** | The model predicts the reply, token by token |
| **Output** | The reply you see (and pay for) |

```mermaid
flowchart TD
    S[System instructions + memory] --> CW
    H[Earlier messages + earlier replies] --> CW
    N[Your new message] --> CW
    CW[(Context window<br/>everything sent in this call)] --> M[Model predicts reply<br/>token by token]
    M --> R[Reply shown to you]
    R -. added to history for next message .-> H
```

## 9. The Forgotten Problem

- When the chat goes past the window, the **oldest content drops out silently**. The AI does not warn you.
- **Example:** You say "answer in Hindi" at the start. Much later, replies switch back to English because that instruction has dropped out.
- **Example:** You ask for Python code at the start. After hundreds of messages, the AI may reply in Java.
- **Result:** vague answers, ignored instructions, and **hallucinations** (confident but wrong answers).
- **Fixes from the session:**
  - Start a **new chat** for a new topic.
  - **Summarize** the old chat and paste the summary into the new one.
  - **Repeat key instructions** in long chats.

## 10. The Murky Middle

- A **bigger context window does not mean better attention**. The AI remembers the **start** and the **end** of the input best. The **middle** gets less attention.
- **Real-world example (meeting):** In a one-hour meeting you remember the opening and the final action items, but the middle blurs.
- **Attention pattern:** strong at the start, weaker in the middle, strong again at the end.
- **What to do:**
  - Put **critical instructions at the top** of your prompt.
  - **Repeat important context near the end**, for example: "Please summarize the above, focusing on X."

---

## Key takeaways

1. A **token** is about ¾ of a word and is what you pay for.
2. **Output tokens cost more** than input tokens (5× on current Claude models).
3. The AI is a **next-token predictor** with no memory between calls.
4. **Every message re-sends the whole chat**, so long chats get expensive and forgetful.
5. Put **key instructions at the start and end**; start new chats for new topics.
