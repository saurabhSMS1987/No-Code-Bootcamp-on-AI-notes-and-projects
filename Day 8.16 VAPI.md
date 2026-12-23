# Day 8.16: VAPI (Voice AI Agents)

Revision notes on Vapi, a companion to Day 8 (AI Tools 1). Written in simple words with real-world examples.

> **Source:** the course's companion page for Vapi (https://vapi-ai-mayank.netlify.app/). Prices are **as stated on that page**. Check Vapi's own site before you plan a budget.

---

## 1. What is Vapi? (in one minute)

**Vapi is developer-first infrastructure for building voice AI agents** that talk on the phone, on the web, or by SMS and chat. It handles the plumbing: phone lines, listening, thinking, speaking, tools and logs.

**Simple picture:** an AI receptionist. A customer calls a dental clinic, the agent answers, books an appointment, sends an SMS confirmation, and hands tricky calls to a human.

```mermaid
flowchart LR
    C["Caller speaks"] --> S["STT<br/>speech to text"]
    S --> L["LLM<br/>thinks and decides"]
    L --> T["TTS<br/>text to speech"]
    T --> C2["Caller hears reply"]
    L --> X["Tools<br/>CRM, calendar, transfer"]
```

**Three core layers:** STT (speech-to-text), LLM (the brain), TTS (text-to-speech). You can **mix providers** for each.

**Best for:** technical teams, phone-heavy work, provider flexibility, and cases needing a human fallback.

**Warning:** Vapi reduces infrastructure work, **not business responsibility**. Healthcare, finance, collections and payments still need human review, legal review, consent wording, retention rules and escalation paths.

---

## 2. Building blocks

| Block | What it is |
|---|---|
| **Assistant** | prompt, model, voice, transcriber, tools and structured outputs. Recommended for new builds |
| **Squad** | several assistants handing a call between them (for example medical routing, orders and returns, VIP routing) |
| **Tools** | transfer or end a call, call APIs, query a CRM, book a calendar, run code, trigger Make or GoHighLevel |
| **Channels** | inbound or outbound phone, browser or mobile voice, webhooks, widgets, SMS and chat, SIP |

*The page notes Vapi no longer recommends Workflows for new builds. Default to Assistants, and use Squads for multi-agent splits.*

**Assistant design anatomy:** first message, system prompt, model, transcriber, voice, tools. (Example: a dental clinic's greeting.)

---

## 3. Fit

| Strong fit | Weak fit |
|---|---|
| AI agencies, SaaS adding voice, voice-first startups, enterprise automation, healthcare operations (with compliance review), sales and RevOps with developer help | no clear success metric, no technical skills, want a fully managed call centre, no privacy or consent review, customers who dislike AI calls, high-stakes judgement calls |

**Versus others (as on the page):** DIY voice stacks (faster, less control), contact-centre platforms (more flexible, more engineering), no-code builders (more configurable, steeper learning), model-provider voice APIs (provider-neutral, extra cost layer), automation tools (real-time voice, but not a general automation suite).

---

## 4. Use cases (start narrow)

**Principle:** one caller, one outcome, one measurable workflow, with a human fallback.

| Use case | Flow |
|---|---|
| Customer support | detect intent, check CRM or order, answer or escalate, save a summary |
| Appointment scheduling | collect details, calendar API, confirm, SMS confirmation |
| Lead qualification | call, qualify, score, book or route to sales |
| Healthcare front office | scheduling, reminders, intake, non-diagnostic triage (needs legal, consent and data-privacy review) |
| Recruiting screening | confirm interest, role questions, summarise, update the ATS |
| Logistics | delivery confirmation, driver check-ins, dispatch |

**Review level by industry (page):** healthcare high, financial services high, insurance high, real estate medium, education medium, home services moderate.

---

## 5. Pricing logic (as on the page, verify live)

| Item | Build plan | Scale plan |
|---|---|---|
| Call hosting | $0.05 per minute | volume-based |
| Concurrency | 10 lines included, then $10 per line per month | custom |
| SMS and chat | $0.005 per message | volume-based |
| STT, LLM, TTS | provider cost, or $0 through Vapi with your own API key | at cost or custom |
| Call history | 14 days | custom |
| Chat history | 30 days | custom |
| HIPAA add-on | $2,000 per month | $2,000 per month |
| Zero Data Retention add-on | $1,000 per month | $1,000 per month |

**Real cost** = Vapi hosting + phone line + STT + LLM + TTS + extra lines + compliance add-ons + engineering, testing and monitoring.
**Budget tip:** judge **cost per successful outcome**, not per minute. A short booked call can beat a long unresolved one.

---

## 6. Six-step build

```mermaid
flowchart TD
    A["1. Define the call job as a concrete outcome"] --> B["2. Choose the channel"]
    B --> C["3. Create an Assistant"]
    C --> D["4. Add ONE safe tool first"]
    D --> E["5. Test messy calls<br/>interruptions, silence, wrong numbers,<br/>angry callers, accents, noise"]
    E --> F["6. Monitor and improve<br/>transcripts, completion, escalations, cost per outcome"]
```

---

## 7. Ready-made workflows

| Workflow | Steps |
|---|---|
| AI Receptionist | identify intent, answer or collect, route, transfer if unsure, summary, push to CRM |
| Outbound sales qualification | CRM trigger, call, score, book, update CRM, alert the rep on Slack or Teams |
| Appointment reminder | daily list, reminder call, confirm, cancel or reschedule, update calendar, SMS, escalate odd cases |
| Multi-agent healthcare routing | intake, billing or scheduling or nurse desk, hand over with context, summary, retention rules |

**Extras:** CRM lookup, calendar booking, human transfer, call summaries, follow-up SMS, tickets in Zendesk, Freshdesk or Jira.

---

## 8. Prompts (RCTFC: Role, Context, Task, Format, Checks)

| Prompt | Output |
|---|---|
| AI receptionist system prompt | call goals, conversation rules, escalation, safety limits, sample openings. Must sound natural when spoken |
| Lead qualification agent | call flow, questions, scoring, CRM fields, edge cases. No pressure, handle opt-outs |
| Appointment reminder agent | workflow, prompt, tool definitions, scripts, SMS templates, QA tests |
| Pilot and ROI plan | scope, metrics, cost model, risks, go or no-go table |

---

## 9. Safety checklist

- **Strategy:** a defined outcome, a human fallback, ROI based on completed outcomes.
- **Design:** voice-friendly prompt, restricted topics, clear escalation triggers.
- **Engineering:** provider choice for speed, accuracy and cost; tool permissions; error handling; logs.
- **Testing:** silence, interruptions, accents, noise, angry or confused callers, wrong numbers, tool failures.
- **Always hand over or stop for:** legal advice, medical advice, payments, identity disputes, threats, frustrated callers, unclear intent.

---

## Key takeaways

1. **Vapi = the engine for voice agents:** listening (STT), thinking (LLM), speaking (TTS), plus phone lines and tools.
2. **Start with one narrow job** and a human fallback.
3. Cost = more than the per-minute price. **Measure cost per successful outcome.**
4. **Test messy, real calls** before launch.
5. Regulated areas need legal, consent and privacy review.
6. It is for builders. Non-technical teams may prefer no-code tools.
