# Day 8.17: Automation Tools (n8n, Make, Zapier)

Revision notes on workflow automation, a companion to Day 7 (AI vs Automation vs Agents) and Day 8. Written in simple words with real-world examples.

> **Source:** the course's companion page on automation systems (https://ai-automation-tool.netlify.app/), built from an automation handbook. The page gives **no prices**. Check each tool's official pricing page.

---

## 1. What is automation? (in one minute)

**Automation = software doing repetitive tasks for you, by rules, without manual effort.**

**Analogy from the page:** a railway. **Data is the train, steps are stations, conditions are signals, and the trigger is the engine.**

**Four pillars of any workflow**

| Pillar | Meaning | Example |
|---|---|---|
| **Trigger** | the event that starts it | a new form response |
| **Logic** | filters, conditions, routers, data changes | is the budget above ₹50,000? |
| **Action** | the work that gets done | create a CRM record, send an email |
| **Monitor** | logs, retries, alerts, admin review | alert me if it fails |

---

## 2. Core building blocks

| Term | Plain meaning | Example |
|---|---|---|
| **Trigger** | starts the flow | new payment, a 9 AM schedule, a new lead |
| **Action** | a task after the trigger | send an email, update a database, make an AI summary |
| **Filter or condition** | continue only if true | lead score above 80? notify sales. Otherwise, nurture list |
| **Router** | split into paths | by lead source, customer type or priority |
| **Variables and transformation** | clean or reshape data | turn a timestamp into a readable date |
| **API** | how systems talk (GET, POST, PUT, DELETE) | send customer data to a CRM |
| **Webhook** | an app **pushes** an event to you | a Razorpay payment success starts an invoice flow |
| **Error handling** | what to do when things break | API down, missing data, duplicates |
| **Authentication** | proof you may access an app | OAuth, API key, bearer token |

**Different names:** n8n calls steps *Nodes*, Make calls them *Modules*, Zapier calls them *Steps* or *Actions*.

---

## 3. Workflow architecture

```mermaid
flowchart LR
    A["Trigger"] --> B["Collect data"]
    B --> C["Validate"]
    C --> D{"Decision"}
    D --> E["Action"]
    E --> F["Store"]
    F --> G["Notify"]
    G --> H["Monitor"]
```

**Lead capture example:** a form is submitted, the email and budget are checked, high-budget leads go to the CRM with a sales alert and a premium email, others get a newsletter and a general email. Everything is logged.

**Layers:** trigger, data, logic, integration (APIs and webhooks), AI (classify, write, summarise), error (retry, fallback, alerts), security (login, permissions, secrets).

---

## 4. The three tools

| | **n8n** | **Make** | **Zapier** |
|---|---|---|---|
| **One line** | technical control | visual routing | fast setup |
| **Best for** | technical teams, developers, self-hosting, custom AI workflows | agencies, marketing, operations wanting flexible visual flows | beginners, small businesses, quick app-to-app |
| **Ease** | medium | easy to medium | very easy |
| **Style** | node canvas | scenario canvas with modules | Zaps (trigger, actions, filters) |
| **Custom API power** | very strong | strong | good, via webhooks |
| **Hosting** | cloud or self-hosted | mostly cloud | cloud |
| **Complex branching** | strong | strong visual routers | good, can get costly |
| **Cost model** | executions and hosting | credits | tasks |
| **Security** | strong if self-hosted (more responsibility) | managed app permissions | managed cloud with team permissions |
| **Watch out** | self-hosting means you handle servers, updates, access | complex scenarios use many credits, get messy without naming and docs | cost rises at scale, less flexible for heavy custom logic |

### Which one to choose

```mermaid
flowchart TD
    Q{"Who builds it,<br/>and how complex?"}
    Q -->|"Non-technical, simple app to app, fast"| Z["Zapier"]
    Q -->|"Visual multi-step with routers, marketing or ops"| M["Make"]
    Q -->|"Technical, heavy API use, self-hosting, custom AI"| N["n8n"]
```

---

## 5. Ready-made business workflows

| Workflow | Steps |
|---|---|
| **Sales lead routing** | validate, score, route by budget or source, create CRM contact, notify sales, log |
| **Marketing content** | topic from a sheet, AI caption and hashtags, Slack approval, scheduled post, performance log |
| **Support ticket classifier** | AI classifies, urgent ones alert Slack and create a high-priority task, all saved |
| **Invoice reminder** | scheduled check of unpaid invoices, send reminders, escalate overdue, update tracker |
| **HR candidate intake** | parse resume, check fit, create record, notify recruiter, send acknowledgement |
| **E-commerce order update** | payment success, create order, update stock, message customer, alert fulfilment, log |

**Practice projects:** lead capture, daily report to Slack or email, AI support triage, approval workflow, and an API-plus-webhook challenge (receive, transform, call, handle failures, log).

---

## 6. Prompts (RCTFC: Role, Context, Task, Format, Checks)

| Prompt | What it does |
|---|---|
| Manual process to automation blueprint | turns a manual process into trigger, validation, decisions, actions, storage, errors, monitoring. Human approval for high-risk steps |
| Choose n8n vs Make vs Zapier | takes your skill level, budget, data sensitivity, complexity, apps and volume, and gives a ranked recommendation. Avoids outdated price claims |
| Automation risk review | checks security, reliability, data quality, cost, permissions, rate limits. Gives critical risks, missing controls, test cases, launch checklist |
| AI plus automation design | adds an AI step for classifying, summarising or drafting, while keeping it auditable. No final high-impact AI decisions without review |

---

## 7. Security and scaling

**Security:** use OAuth where possible; never hardcode API keys in public workflows; protect and validate webhooks; use **team accounts**, not personal ones; limit permissions; rotate credentials when people leave.

**Scaling:** name workflows clearly; track volume and cost; add retries and admin alerts; document owners and changes; test edge cases; add fallback paths.

**Trainer tip:** **design the error path before the success path.**

---

## 8. Common interview questions

| Question | Short answer |
|---|---|
| API vs webhook | an API is **pull** (your flow asks or sends). A webhook is **push** (the other app sends an event when something happens) |
| How do you handle errors? | find failure types, validate early, retry temporary failures, log, alert admins, add fallback routes |
| n8n vs Zapier | n8n for deep API control, custom logic, self-hosting. Zapier for quick, beginner-friendly app-to-app |
| Enterprise ready? | clear ownership, safe credentials, role-based access, monitoring, retries, documentation, testing, audit trail, human review for high-impact decisions |

---

## Key takeaways

1. Every automation = **Trigger, Logic, Action, Monitor.**
2. **Zapier** = easiest, **Make** = visual and flexible, **n8n** = technical and powerful.
3. **API = pull, webhook = push.**
4. **Plan for errors first**, then the happy path.
5. Never put secrets in public workflows. Use team accounts.
6. Keep **human review** for money, legal, customer and privacy-sensitive steps.
