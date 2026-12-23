# Day 8.13: Lovable

Revision notes on Lovable, a companion to Day 8 (AI Tools 1). Written in simple words with real-world examples.

> **Source:** the course's companion page for Lovable (https://loveable-ai.netlify.app/). Credits, prices and incident details are **as stated on that page**, which asks you to verify current pricing. Check Lovable's own site before you buy.

---

## 1. What is Lovable? (in one minute)

**Lovable is a chat-based AI app builder.** You describe an app in plain English and it builds a working web app (React front end with a Supabase back end) with login, database and a live link. **No code, no terminal, no server set-up.**

**Simple picture:** an AI builder that turns "I want a simple client portal where clients can log in and see their project status" into a real, clickable website you can share.

```mermaid
flowchart LR
    I["Your idea in plain English"] --> L["Lovable"]
    L --> A["Working web app"]
    A --> B["Login + database + live URL"]
    B --> R["Review, test and fix"]
```

**Numbers on the page:** about 30 minutes from idea to live app, 5 free credits a day (30 a month cap), and the last ~30% of a project usually still needs developers.

**How to position it:** a **fast prototyping tool**, not "instant production software". The real skill is **planning first, building in small steps, testing often and reverting early**.

---

## 2. Good fit or not?

| Good fit | Poor fit |
|---|---|
| non-technical founders | native iPhone or Android apps |
| consultants building dashboards, portals, CRMs | complex multi-tenant systems from day one |
| product managers | regulated industries without developer and security review |
| designers turning Figma into an app | back ends other than Supabase |
| educators, micro-SaaS experiments | senior developers needing deep code control |

**Quick fit check (0 to 5):** is it a web app, are you fine with Supabase, is the goal to validate an idea, will you test carefully, will a human review before launch?

---

## 3. Core features

| Feature | Plain explanation |
|---|---|
| **Prompt-to-App** | plain English in, React app with Supabase back end out |
| **Plan Mode** (saves credits) | proposes pages, features and data before coding |
| **Chat Mode** | brainstorm and diagnose without spending build credits |
| **Visual Edits** | click the preview to change text, colours, spacing and layout |
| **Lovable Cloud / Supabase** | login, database, file storage, server functions, secrets |
| **Lovable AI** | add AI assistants inside your app (check privacy) |
| **Version History** | every change is saved. Revert instead of burning credits in fix loops |
| **Security Scan** | checks for missing row-level security, exposed keys, missing login, risky access. A starting point, not a full audit |

*Recent changes on the page: Lovable 2.0, Plan Mode, test and live environments, image generation, SEO, MCP connectors, team workspaces, and credits based on complexity. Older tutorials may be out of date.*

---

## 4. The 7-step build workflow

```mermaid
flowchart TD
    A["1. Write the brief<br/>users, problem, pages, data, permissions, success"] --> B["2. Refine scope in Chat Mode"]
    B --> C["3. Edit the plan in Plan Mode BEFORE building"]
    C --> D["4. Build a thin first slice<br/>login + one key workflow + basic dashboard"]
    D --> E["5. Connect the back end early<br/>test refresh, sign-out, sign-in"]
    E --> F["6. Iterate in small batches<br/>one feature per prompt"]
    F --> G["7. Security scan + human review"]
```

**Rules**
- Big, vague prompts **waste credits**.
- If a fix breaks something else, **stop, revert, and narrow the request**.

**Example:** a consultant wants a client portal. First slice: client login, a page showing project status, a list of documents. Only after that works do they add messages and requests.

---

## 5. Prompts (RCTFC)

**Role, Context, Task, Format, Checks.**

| Prompt | What it asks |
|---|---|
| Build the first MVP | plan first, build after approval, include login, dashboard and the core flow, no extras |
| Plan Mode scope review | plan only, list pages, tables, risks and version-2 items, ask at most five questions |
| Supabase schema | propose tables and ownership rules first, use row-level security, verify data persists |
| AI assistant inside the app | define scope, allowed data and fallbacks, no cross-user data exposure |
| Pre-publish security review | risk table (risk, location, severity, test, fix) and top five fixes. **Do not claim full security** |
| Broken-iteration recovery | diagnose the likely cause, propose the smallest fix, wait for approval |
| Final launch review | sort into Safe to Demo, Must Fix, Needs Human Review, plus a 10-step manual test |

---

## 6. What people build

| App | What it includes |
|---|---|
| Sales CRM Lite | contacts, deal pipeline, notes, dashboard, reminders |
| Client Portal | client login, project status, documents, requests, messages |
| Internal Ops Tracker | tasks, owners, due dates, approvals, reports |
| Micro-SaaS MVP | a niche tool with login and a paywall. Add payments only after the core works |
| AI Coach or Advisor | profile, progress, AI chat, action plans (needs privacy and output review) |
| Figma to prototype | turn a static design into a clickable app for feedback |

---

## 7. Credits and plans (as on the page, verify live)

| Plan | Price | Credits and features |
|---|---|---|
| Free | $0 | 5 daily credits (reset midnight UTC), up to 30 a month, public projects only, no card |
| Pro | about $25 per month (about $21 billed yearly) | 100 monthly credits plus 5 daily, private projects, custom domain, Code Mode, top-ups |
| Business | $50 per month | single sign-on, data-training opt-out, templates, advanced security |
| Enterprise | custom | governance and dedicated support |

- **Top-ups:** paid plans only, roughly $0.25 to $0.30 per credit, valid 12 months.
- **Advice:** budget for lots of iteration, especially after the prototype stage. Free is fine to explore, not for a guided full build.

---

## 8. Security and human review

- The page cites an **April 2026 incident** in which chat histories and source code of some public projects (created before November 2025) were exposed for 48 days. It uses this to stress: **use private projects, run security scans, and have humans review.** (This is the page's claim. Verify it independently if you plan to rely on it.)
- **Automated scan checks:** row-level security present, keys exposed in front-end code, protected pages without login, unsafe data access, AI features seeing too much data.
- **Humans must check:** are the security rules actually right, payments and refunds, privacy and consent, regulated advice, permission escalation.
- **Safe default:** if the app touches **real customers, money, sensitive files, or health, financial or legal data**, get a developer and a domain expert to review before launch.

---

## 9. Checklists

| Stage | Do |
|---|---|
| **Before building** | define users and the problem, list **v1 features only**, decide on login, list data and permissions, set success criteria |
| **While building** | use Chat Mode to think, Plan Mode before building, test each feature, use Visual Edits for styling, revert quickly when stuck |
| **Before publishing** | run the security scan, check permissions, test login, refresh and sign-out, review payments and secrets, get a developer review for sensitive apps |

---

## Key takeaways

1. **Lovable = describe an app, get a working web app** with login and database.
2. **Plan first** (Chat Mode, then Plan Mode), **build small**, **test often**, **revert early**.
3. One feature per prompt. Vague big prompts waste credits.
4. Great for **MVPs and demos**. The last stretch usually needs developers.
5. **Always run the security scan** and get human review before real users or real data.
6. It is for web apps with Supabase. Not for native mobile apps.
