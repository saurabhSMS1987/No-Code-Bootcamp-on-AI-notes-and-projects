# Day 8.2: Microsoft Copilot

Revision notes on Microsoft Copilot, a companion to Day 8 (AI Tools 1). Written in simple words with real-world examples.

> **Source:** the course's companion page for Copilot (https://copilot-ai-mayank.netlify.app/). Prices, plan names and rollout details are **as stated on that page**. Microsoft changes these often, so check Microsoft's site before you buy.

---

## 1. What is Copilot? (in one minute)

**Copilot is Microsoft's AI assistant.** The confusing part is that "Copilot" is really **two different products**:

| | Consumer Copilot | Microsoft 365 Copilot |
|---|---|---|
| Cost | free (web, Windows, mobile) | paid add-on |
| Can it see your work files? | **No**, unless you give them to it | **Yes**, through your Microsoft 365 account |
| Where it works | its own chat window | inside Outlook, Word, Excel, PowerPoint, Teams |
| Best for | personal help, learning, images, voice | office work for teams |

**Simple picture:** consumer Copilot is a smart stranger you chat with. Microsoft 365 Copilot is a colleague who already has access to your inbox, calendar, meetings and shared files (with the permissions you already have).

```mermaid
flowchart LR
    C["Consumer Copilot (free)"] --> C1["Only knows what you type or upload"]
    M["Microsoft 365 Copilot (paid)"] --> M1["Microsoft Graph connects to:<br/>email, calendar, Teams, SharePoint,<br/>OneDrive, Office apps"]
```

**Why companies use it:** most offices already run on Microsoft Office, so adding AI there is easy. As discussed in Day 8, this is why many employers give staff Copilot.

---

## 2. Free vs paid: the four tiers

| Tier | Price on the page | What it gives you | Good for |
|---|---|---|---|
| Consumer Copilot | free | web and the context you provide. Vision, Daily, Discover, images, voice | learning and personal use |
| Copilot Pro | about $20 | individual paid plan, limited personal app links. Not a company data layer | an individual power user |
| M365 Copilot Business | paid add-on | works with your Microsoft 365 data. Needs a base Microsoft 365 license | small and medium businesses |
| M365 Copilot Enterprise | paid add-on | governance and compliance options | large companies |

- The add-on range quoted is **$18 to $30 per user**, **on top of** the base Microsoft 365 license. So the add-on price is **not** the total cost.
- Opening line the page suggests when teaching: there are free and paid versions, and do not claim it knows your files.

---

## 3. The 2026 shift ("Wave 3"): from suggesting to doing

Earlier, Copilot mostly **suggested and drafted**. The page says the new wave lets it **act inside Word, Excel, PowerPoint, Outlook and Teams**.

- Edits files directly, builds spreadsheets and decks.
- Role-based **agents**: Researcher, Analyst, Prompt Coach, Facilitator, and coaches for career, ideas and learning.
- Shows **checkpoints** so you can review each step.
- How to describe it: "less app-switching and faster first drafts", not "AI magic".
- Rollout of Wave 3 and agents varies by company account and timing.

---

## 4. Features by app

| App | What Copilot does | Real-world example |
|---|---|---|
| **Outlook** | summarises long threads, drafts replies, finds action items | A manager returns from leave to 200 emails and asks for the key ones and replies to draft |
| **Word** | drafts and restructures documents | HR turns rough notes into a first leave-policy draft |
| **Excel** | writes formulas, builds dashboards and charts | A project lead asks for a tracker with status formulas and a summary dashboard |
| **PowerPoint** | builds decks with speaker notes | An 8-slide leadership update from a report |
| **Teams** | transcripts, action items, owners | After a weekly call, a list of tasks with names |
| **Agents** | guided helpers for specific jobs | A "Prompt Coach" that improves your instructions |

**Consumer features (free)**
- **Chat** for everyday questions.
- **Vision:** share your screen or camera and talk to it. Example: you are stuck on a confusing settings screen, so Copilot guides you step by step.
- **Daily:** a short audio news briefing.
- **Audio Expressions:** turns a script into narration.
- **Photo Restyle and Images.**
- **Experiments:** unstable and may disappear. Never base an important demo on it.

---

## 5. How to demo it (the "ladder")

```mermaid
flowchart LR
    A["1. Vision<br/>(free WOW)"] --> B["2. Audio Expressions"]
    B --> C["3. Excel tracker<br/>(enterprise WOW)"]
    C --> D["4. Teams meeting to actions"]
    D --> E["5. Prompt Coach"]
```

- **Best free demo:** Vision helping with a confusing screen. Backup: Daily or Audio Expressions.
- **Best enterprise demo:** one prompt that builds a project tracker with formulas and a dashboard, first on dummy data, then real data after review.
- **Teaching order:** make clear which product it is, show Vision, bridge to the business value, then teach prompting and review.

---

## 6. Where it helps in a company

| Department | Typical use | Human must check |
|---|---|---|
| Executives | email triage, meeting summaries | tone and decisions |
| Sales | follow-up emails, pipeline tracker in Excel | customer claims |
| Marketing | drafts, decks | brand and facts |
| Finance | formulas, reports | **numbers and forecasts** |
| HR | policy drafts, onboarding material | **legal compliance and sensitive data** |
| Operations | trackers, SOP drafts | process accuracy |

The page says **Sales and Excel-based operations** are the easiest demos for people to relate to.

---

## 7. Prompt recipe: RCTFC

**Role, Context, Task, Format, Checks** (checks = guardrails and review).

**Sample prompts on the page (in my words)**

| Prompt | What it does |
|---|---|
| Outlook email triage | sorts an executive's inbox by importance and drafts replies |
| Word HR policy | drafts a policy from rough notes |
| Excel tracker | builds a project tracker and dashboard, using **dummy data first** |
| Teams meeting summary | summary with owners **only if they were named** |
| PowerPoint deck | leadership deck, **8 slides maximum** |
| Vision coaching | numbered steps to fix what is on your screen |

**Example (illustrative):** "You are a project manager. Using the data in this sheet, build a tracker with status, owner and due date, plus a dashboard. Use dummy values first. Do not invent owners. Flag anything missing."

---

## 8. Limits to remember

- **Vision can misread** what is on the screen.
- The add-on price is **not** the full cost (you also need the base license).
- **Work-account chats may be visible to admins.** Do not enter personal sensitive content.
- **Experiments can change or vanish.**
- Wave 3 and agent features **roll out at different times** for different companies.
- **Vague prompts give vague results.**
- **Mindset:** treat Copilot as a capable junior colleague. Review its work.

---

## 9. Rolling it out in a company

**5 steps:** pick three high-frequency workflows, confirm data access and governance, create approved prompt patterns, run department demos, then measure time saved and quality.

```mermaid
flowchart LR
    W1["Week 1<br/>Foundations: tiers, custom instructions,<br/>RCTFC, sensitive-data rules"] --> W2["Week 2<br/>Core workflows:<br/>Outlook, Teams, Word, Excel"]
    W2 --> W3["Week 3<br/>Department playbooks:<br/>sales, finance, HR, ops"]
    W3 --> W4["Week 4<br/>Review and scale:<br/>best prompts, failures, governance"]
```

**When to use Copilot:** when your team already works in Microsoft 365. Show the return as **time saved per department**.

---

## Key takeaways

1. **Copilot is two products:** free consumer Copilot and paid Microsoft 365 Copilot. Only the paid one works with your company data.
2. The add-on price sits **on top of** your Microsoft 365 license.
3. The 2026 direction is **doing the work inside Office apps**, not just suggesting.
4. Best first demos: **Vision** (free) and an **Excel tracker** (paid).
5. Use **RCTFC** prompts and start with dummy data.
6. **Review everything.** Copilot is a capable junior colleague, not a final decision maker.
7. Use only your company's **approved** AI tools for work data.
