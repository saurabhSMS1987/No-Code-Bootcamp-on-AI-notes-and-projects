# Day 8.5: Claude Design

Revision notes on Claude Design, a companion to Day 8 (AI Tools 1). Written in simple words with real-world examples.

> **Source:** the course's companion page for Claude Design (https://claude-design-ai.netlify.app/). Plans, limits and model details are **as stated on that page** and may have changed. The page itself lists several things to confirm before teaching it.

---

## 1. What is Claude Design? (in one minute)

**Claude Design turns a plain-English description into a first draft** of a slide deck, landing page, app prototype or animated video, **in your brand's look**. You then fine-tune it on a live canvas.

**Simple picture:** it removes the "blank page" problem. Instead of starting from nothing, you get a branded draft in minutes and improve it.

- Status on the page: **research preview**.
- Access: **paid Claude plans only** (not Free).
- It is a **prototype accelerator**, not a replacement for designers, Figma or production design systems.

```mermaid
flowchart LR
    I["Your idea, copy<br/>and brand sources"] --> D["Claude Design"]
    D --> O["Branded first draft:<br/>deck, page, prototype, video"]
    O --> R["Refine: chat, comments,<br/>direct edits, tweak sliders"]
    R --> X["Export or hand off<br/>to Claude Code"]
```

**Who it suits:** founders, product managers and marketers who need investor decks, customer pages and concepts fast.

---

## 2. Feature map

| Feature | Plain explanation | Example |
|---|---|---|
| **Design system extraction** | reads your website, Figma file, code or a screenshot and picks up colours, fonts, spacing and components | Point it at your company site so every draft looks like your brand |
| **Slide decks** | interactive decks, exportable to PowerPoint | A 12-slide investor pitch |
| **High-fidelity prototypes** | clickable screens with states and animation | A mobile app onboarding flow |
| **Wireframes** | simpler layouts for complex flows | A checkout flow sketch |
| **Animated launch videos** | built in HTML5 (no native MP4 file) | A 25-second product launch teaser |
| **Tweaks panel** | sliders, toggles and pickers for quick variations | Try three colour moods without re-prompting |
| **Verifier agent** | checks its own visuals (a human is still needed) | |
| **Frontier design** | voice, video, WebGL, 3D | |
| **Multi-source import** | prompts, documents, spreadsheets, URLs, repos, Figma | |
| **Claude Code handoff** | packages the design for developers to build | |

**Caveat:** extraction **creates new matching elements**. It does not reuse your real component library.

---

## 3. Workflow playbook

**Think first in Claude Chat, build in Claude Design.**

```mermaid
flowchart TD
    A["1. Prepare outside Design<br/>audience, structure, copy"] --> B["2. Create or import the brand system"]
    B --> C["3. Generate ONE concrete first draft"]
    C --> D["4. Use tweaks before re-prompting"]
    D --> E["5. Human review<br/>copy, numbers, logos, accessibility"]
    E --> F["6. Export or hand off<br/>PPTX, screen recording, Claude Code"]
```

**Session checklist:** write the copy first, set up the design system first, use wireframes only for complex flows, export checkpoints, protect logos, and confirm which model powers Design.

---

## 4. Sample prompts (RCTFC)

**Role, Context, Task, Format, Checks.** The page has six:
1. Extract a design system from a company website.
2. Founder pitch deck, 12 to 15 slides, **no made-up metrics**.
3. Landing page prototype with hero, proof, FAQ and call to action, **no over-claiming**.
4. Interactive mobile app prototype with onboarding, flows, empty and error states.
5. A 25 to 30 second animated launch video (problem, reveal, features, results, call to action).
6. Logo protection: restore the exact approved logo, **do not redraw it**.

**Example (illustrative):** "You are a product designer. Using the brand system from our website, build a 12-slide pitch deck for a bakery delivery app. Use only the facts I give. Do not invent numbers. Keep our exact logo."

---

## 5. Demos and a 90-minute session

**Demos:** an animated launch video (the "wow" opener), a design system from a URL, a two-pass pitch deck, and an app spec turned into a clickable prototype.

| Minutes | Topic |
|---|---|
| 0 to 10 | opening wow demo |
| 10 to 20 | what it is and is not |
| 20 to 35 | design system setup |
| 35 to 60 | core build |
| 60 to 72 | tweaks and saving usage |
| 72 to 82 | export and handoff |
| 82 to 90 | limits and Q&A |

---

## 6. Plans and usage (as on the page)

| Plan | Access |
|---|---|
| Free | none |
| Pro | yes, but limits run out fast in a workshop |
| Max 5x | the recommended minimum for regular use and 90-minute demos |
| Max 20x | for people building many assets every week |
| Team | useful, but protect usage |
| Enterprise | an admin must enable it first |

**Key catch (per the page):** Claude Design, Claude chat and Claude Code **share one weekly usage pool**. Tips to save usage: write first in Chat, tweak locally instead of re-prompting, and start a fresh thread when a long one degrades.

---

## 7. Limits and workarounds

| Limit | Workaround |
|---|---|
| Complex logos can be distorted | upload a clean asset and check by hand |
| Usage runs out quickly | plan in Chat first |
| No real component reuse | keep Figma for production libraries |
| No native MP4 export | screen-record or render through code |
| No undo or version history | save checkpoints |
| Copy needs editing | write in Chat, then review |
| Not pixel-production ready | use it for first drafts and agreement |

---

## 8. How it compares

| Tool | Better at | Weaker at |
|---|---|---|
| **Figma / Figma Make** | production UI, teamwork, developer handoff | quick business drafts |
| **Canva AI** | high-volume marketing and social graphics | interactive prototypes and code |
| **Lovable** | working full-stack apps | brand extraction and decks |
| **v0** | React and Tailwind code | non-technical and presentation work |

**Rule of thumb on the page:** pick Claude Design when you already pay for Claude and need a branded draft within an hour. Pick another tool for production specs, high-volume templates or apps with a backend.

**Not ideal for:** production UI specs, real component libraries, high-volume social graphics, full apps needing login and a backend from day one, and logo creation.

---

## 9. Do and don't

| Do | Don't |
|---|---|
| start with brand extraction | brainstorm inside Design (use Chat) |
| prepare copy in Chat | promise pixel-perfect output |
| one deliverable per prompt | rely on it for complex logos |
| use tweaks | imply free users can use it |
| export checkpoints | hide the shared usage limit |
| review manually | publish unreviewed AI copy |

**Confirm before teaching:** the model version, any recent usage-limit change, availability of certain templates, participants' plans, and Enterprise enablement.

**Privacy:** the page does not discuss data handling. Treat confidential brand or customer material with your company's normal rules.

---

## Key takeaways

1. **Claude Design = branded first drafts from a description.** Decks, pages, prototypes, motion.
2. It is a **prototype accelerator**, not a replacement for designers or Figma.
3. **Plan in Chat, build in Design**, to save usage.
4. Usage is **shared** with Claude chat and Claude Code.
5. Always **protect the real logo** and **review copy and numbers**.
6. The result is a draft a human approves, not final "AI art".
