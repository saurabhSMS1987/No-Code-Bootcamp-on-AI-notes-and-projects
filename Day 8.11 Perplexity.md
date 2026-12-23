# Day 8.11: Perplexity

Revision notes on Perplexity, a companion to Day 8 (AI Tools 1). Written in simple words with real-world examples.

> **Source:** the course's companion page for Perplexity (https://perplexity-ai-mayank.netlify.app/). Plans and prices are **as stated on that page**. Check Perplexity's official pricing page before you buy.

---

## 1. What is Perplexity? (in one minute)

**Perplexity is a research-first AI answer engine.** You ask a question and it replies with a direct answer plus **clickable source links**.

**Simple picture:** Google is a library where you search the shelves yourself. Perplexity is a **librarian who has already checked the shelves** and hands you a short briefing with the book titles.

- Best for: "what is true and current?" questions.
- Not for: polished creative writing, storytelling or final business copy.
- **Core rule:** use it when you need **proof** and want to answer "where did this come from?"

```mermaid
flowchart LR
    Q["Your question"] --> P["Perplexity searches<br/>live sources"]
    P --> A["Short answer"]
    P --> C["Clickable citations"]
    A --> V["You open key sources and verify"]
    C --> V
```

*(In class on Day 8, Perplexity was described as a "wrapper": a product built on top of other AI models, with its own extra tools for search.)*

---

## 2. Which tool for which job

| Need | Best tool | Why |
|---|---|---|
| Current market information | **Perplexity** | live sources with citations |
| Polished email, memo, story | ChatGPT or Claude | better tone and structure |
| Long internal documents | NotebookLM or Claude | stays within your files |
| Work inside Gmail, Docs, Sheets | Gemini | Google integration |
| Checking a claim before a presentation | **Perplexity** | links you can open |

**Working model:** **Find** with Perplexity, **write** with ChatGPT or Claude, **decide** with your own expertise.

**Best triggers:** sourced numbers (market size, pricing, policy dates), fast-changing topics (competitors, rules, funding), and a first brief before a meeting or strategy review.

---

## 3. Key features

| Feature | Plain explanation |
|---|---|
| **AI Search** (free) | ask in plain language, get a structured, multi-source answer |
| **Deep Research** (limited free) | multi-step, report-style research on complex topics |
| **Source filters** | pick **Web, Social, Finance, Academic** or your own files. The filter shapes the answer |
| **Spaces** | shared workspaces with files and instructions for recurring projects |
| **Scheduled Tasks** (Pro) | automatic daily or weekly queries for scans and alerts |
| **Labs** (Pro) | agent mode that builds dashboards, spreadsheets, apps or presentations |
| **Pages** | turn research into a shareable page or report |
| **Model Council** (Max) | ask one question to several models and compare |

**Beginner habit:** choose the right **source filter** before you ask.

---

## 4. Before and after AI

| Task | Before | With Perplexity |
|---|---|---|
| Competitor research | gather from sites, news and analyst notes by hand | one cited comparison covering companies, news, sentiment and financials |
| Board fact-check | verify each number manually | claim-by-claim check with links and confidence notes |
| Regulation monitoring | search agencies, news and newsletters separately | a 30 to 60 day update using official sources |
| Sales meeting prep | scan many sites | a pre-meeting brief with news, priorities, risks and talking points |
| Market-entry scan | hours of gathering | a first consulting-style brief via Deep Research (needs review) |

**Important caveat:** a citation proves a source **exists**, not that the AI **read it correctly**. For serious work, **click through**.

---

## 5. Real-world use cases

| Case | What you ask | You get | You check |
|---|---|---|---|
| **Competitor intelligence** | compare three competitors on launches, pricing, 30-day sentiment and financials | a comparison table plus what it means for leadership | financials and sentiment sources |
| **Regulatory scan** | what changed in my sector in the last 60 days, prioritising official regulators | a dated list: date, link, change, who is affected, suggested action | legal or compliance confirms the meaning |
| **Pre-meeting brief** | recent news, leadership changes, priorities, challenges, competitor moves | a one-page brief with questions to ask | keep only verifiable points |
| **Market-entry brief** | market size, drivers, segments, players, pricing, rules, risks, recommendation | a first brief | validate key numbers before investing |

**By department:** Finance (borrower and sector news), Sales (pre-call intelligence), Marketing (competitor positioning and customer complaints), HR (hiring trends, salary benchmarks, labour law updates), Operations (supplier alternatives and risks), Leadership (executive briefings that separate fact from opinion).

---

## 6. Better prompts: RCTF

**Role, Context, Task, Format**, plus **time window, geography, source preferences and verification rules**.

**Never just say "research this."** Give the situation, place, time period, sources and structure.

| Template | What it asks for |
|---|---|
| Quick industry brief | 5-bullet summary, developments, players, impact, risks, watchlist, source notes |
| Competitor comparison | table, five insights, three implications, a manual-verification checklist |
| Fact-check business claims | rate each claim Supported, Partly Supported, Unsupported, Outdated or Unclear, with the best source and a correction |
| Source quality check | reliability table, then safe, cautious and do-not-use lists |
| Daily briefing | five items: what happened, why it matters, source, confidence, follow-up |
| Weekly leadership update | memo separating confirmed facts from speculation |
| Improve a research answer | rewrite into findings, implications, evidence table, open questions |
| Turn research into action | top five actions with reason, evidence, benefit, risk, effort, owner |

**Example (illustrative):** "You are a market analyst. In the last 60 days, what changed in India's fintech lending rules? Use official regulator sources first. Give a table: date, link, change, who it affects. Flag anything you are unsure of."

---

## 7. Best-practice workflow

```mermaid
flowchart TD
    A["1. Define the decision the research supports"] --> B["2. Choose the source filter"]
    B --> C["3. Ask for structure: sections, tables, dates, links"]
    C --> D["4. Ask it to challenge itself:<br/>what may be wrong, outdated or missing?"]
    D --> E["5. Open the key citations"]
    E --> F["6. Turn verified research into a memo, slide or email"]
```

**Common mistakes:** vague prompts, trusting citations without opening them, pasting confidential data without approval, and sending final communications before review.

---

## 8. Plans (as on the page, verify live)

| Plan | Price | Notes |
|---|---|---|
| Free | $0 | cited everyday search and light research |
| Pro | $17 per month, billed yearly | personal, non-commercial use. Latest models, model choice, deeper financial and science sources |
| Enterprise Pro | $34 per seat per month, yearly | **no training on your data**, search across web and team files, premium sources, single sign-on and user provisioning |
| Enterprise Max | $271 per seat per month, yearly | unlimited queries, strongest models, large-scale Deep Research, bigger uploads, multi-model comparison |

**Good fit:** market and competitor research, fact-checks before meetings, monitoring industries and regulations, cited briefs.
**Not ideal for:** polished writing, creative or brand copy, coding-heavy work, sensitive internal data on personal accounts, and real-time stock or breaking-news decisions.

---

## 9. Privacy and safety

- Do **not** paste confidential client, patient or employee data, pricing strategy, passwords or sensitive internal files into a **personal** account.
- For internal data, involve IT, legal and security teams.
- The page says the Enterprise plans state they do not train on your data.
- Treat all output as a **first draft**. Verify numbers, quotes, policies and dates before using them in client or board material.

---

## Key takeaways

1. **Perplexity = answers with sources.** Best for current, checkable facts.
2. **Find with Perplexity, write with ChatGPT or Claude, decide yourself.**
3. **Pick the source filter** (Web, Finance, Academic, Social, files) before you ask.
4. **Specific prompts win:** place, time window, sources, format.
5. **Open the citations** for anything that influences a decision.
6. Keep confidential data out of personal accounts.
