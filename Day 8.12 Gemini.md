# Day 8.12: Google Gemini

Revision notes on Google Gemini, a companion to Day 8 (AI Tools 1, topic 6). Written in simple words with real-world examples.

> **Source:** the course's companion page for Gemini (https://gemini-ai-mayank.netlify.app). Plan names, quotas and regional availability are **as stated on that page** and described there as dated session notes. Check Google's pages before you buy.

---

## 1. What is Gemini? (in one minute)

**Gemini is Google's AI**, built into Gmail, Docs, Sheets, Slides, Drive, Search, Chrome, Maps, Android and Google Labs.

**Simple picture:** don't see it as "Google's ChatGPT". The chat window is just the **front door** to a bigger work layer.

```mermaid
flowchart TD
    G["Gemini"] --> A["Gemini App<br/>chat, Canvas, Deep Research, Gems, Live"]
    G --> W["Workspace<br/>Gmail, Docs, Sheets, Slides, Drive<br/>(business users)"]
    G --> L["Labs<br/>experimental creative tools"]
```

**Why it stands out (consistent with Day 8):** because it is part of Google, it works well with Gmail, YouTube and other Google data. Strengths: **Workspace**, **multimodal** (text, images, audio, video) and **Labs**.

---

## 2. Feature map (and the best order to learn them)

| Feature | Free? | Plain explanation | Example |
|---|---|---|---|
| **Gemini Chat** | free | multi-turn chat with live Google Search, uploads of files, images, audio and video, voice. Flash for speed, Thinking or Pro for harder reasoning | ask about a photo of a broken appliance |
| **Canvas** | free | builds apps, games, sites, dashboards, infographics, quizzes and prototypes from a prompt | a simple arcade game made in one prompt |
| **Deep Research** | limited free | scans many sites and returns a cited report. Takes minutes | a competitor brief with sources |
| **Gems** | free | reusable custom assistants with instructions and optional knowledge | a "weekly report writer" Gem |
| **Gemini Live** | free | hands-free voice chat, camera on mobile | ask about what your camera sees |
| **Image generation** | limited | text to image and editing. Better quality on paid plans | a poster draft |

**Suggested teaching order:** Canvas, then Deep Research, then Gems, then Workspace and Labs.

**Best first demo:** Canvas turning one prompt into a working app, for example "a simple browser arcade game with keyboard controls, score, lives, rising difficulty and a restart button, no sign-ins or outside libraries".

---

## 3. Google Workspace (Workspace Intelligence)

**This is the main business use.** It needs a **Workspace business subscription** (a personal Gmail account does not get it).

```mermaid
flowchart LR
    A["1. Connect context<br/>Gmail, Drive, Docs, Sheets,<br/>Slides, Calendar, Chat"] --> B["2. Ask a work question"]
    B --> C["3. Get a draft<br/>with source references"]
    C --> D["4. Human review"]
```

| App | What Gemini does |
|---|---|
| Gmail | catch-up summaries, action items, replies in your tone, status updates |
| Docs | project updates, policy rewrites, research summaries, notes to decisions |
| Slides | first-draft decks, bullet rewrites, speaker notes, pulling from Drive. Gets roughly **80 to 90%** of a deck, then you refine |
| Drive projects | a shared hub with less copy-paste |

---

## 4. Google Labs (experimental tools)

| Tool | What it does | Example |
|---|---|---|
| **Flow** | creative studio for images, video, audio and timelines | mood board to image to short video |
| **Stitch** | turns text, sketches, images or voice into multi-screen app designs | five mobile screens for an investing app |
| **Pomelli** | reads your website URL, builds "Business DNA", then makes on-brand campaigns and product photos | social posts for a small shop |
| **Flow Music** | makes songs, remixes and music videos from prompts | a background track |
| **Labs Tool Picker** | maps a need to a tool | screens to Stitch, marketing assets to Pomelli, video to Flow |

---

## 5. Research and creative pipelines

**Research stack:** **Deep Research** to discover, **NotebookLM** to study your sources (audio overviews, mind maps, video overviews, quizzes), **Canvas** to make findings visual or interactive.

**Creative pipeline**

| Goal | Steps |
|---|---|
| Brand campaign | Pomelli scans the site, builds Business DNA, makes creatives |
| Product concept | Stitch screens, export to Figma, refine, hand to developers |
| Launch content | Flow for visuals and video, Flow Music for soundtrack, AI Studio for voiceover |

---

## 6. Demo playbook (most reliable first)

1. **Canvas game or app** (best first demo).
2. **Deep Research to a Canvas infographic** (run the research in advance).
3. **Pomelli** campaign from a small business URL.
4. **Stitch** five-screen app.
5. **NotebookLM video overview** (show a finished one).
6. **Workspace project update** (needs a proper account).

**Rule:** run free, reliable demos **live**. Screen-record anything gated, slow or region-limited.

---

## 7. Business uses

| Team | Examples |
|---|---|
| Marketing | category research, campaign ideas, product photos, content calendars |
| Product | UI screens, Canvas prototypes, onboarding flows, feedback dashboards |
| Research and learning | Deep Research reports, NotebookLM Q&A, training modules |
| Operations | file summaries, weekly updates, action items, SOPs, simple trackers |

**Prompts (RCTFC: Role, Context, Task, Format, Checks).** The page has eight, including a Deep Research decision brief (under 400 words, with citations), a reusable Gem with guardrails, a Workspace weekly update (under 500 words), a Canvas dashboard with editable sample data, a five-screen Stitch app, a Pomelli campaign with claim-checking, a NotebookLM quiz (10 questions) and a short Flow video concept that avoids copyrighted characters.

---

## 8. Free vs paid (as on the page)

| Option | What it gives |
|---|---|
| Free | chat, Canvas, Gems, Live, NotebookLM, limited Deep Research, Labs with quotas. Enough for most demos |
| Google AI Plus | more model access, credits, storage, family sharing. Suggested next step for Indian consumers |
| Google AI Pro | higher access, larger context, more credits, developer benefits |
| Google AI Ultra | top access and credits. A specialist tier |
| Workspace Business | Gemini inside work apps with business data. Separate from personal Gmail |

---

## 9. Limits and positioning

- **Writing quality:** good for research and structure. For final polished writing, the page suggests Claude or a human editor.
- **Personal Intelligence** was a US-only beta (Pro and Ultra) at the time. Do not demo it in India without checking.
- **Workspace Intelligence** is a business feature. Use a Workspace account or a recording.
- **Deep Research** can take several minutes. Run it early.
- Stitch, Slides, Canvas, Pomelli and Flow are **accelerators**. Human review is still needed.
- **Privacy:** the page has little privacy guidance. Avoid confidential or personal details unless necessary. Strict privacy needs may rule it out.

**Use Gemini when:** your work lives in Google, you need grounded research, or you need apps, decks or multimodal assets.
**Use something else or review by hand for:** final polished copy, big codebases, strict privacy, region-limited features, and legal, financial, medical or compliance material.

---

## Key takeaways

1. **Gemini is Google's AI layer**, across chat, Workspace and Labs.
2. **Start with Canvas**, then Deep Research, Gems, Workspace and Labs.
3. **Workspace Intelligence** needs a business account.
4. **NotebookLM, Stitch, Pomelli and Flow** extend Gemini into research, design and media.
5. It excels at **research, Google context and multimodal drafts**, not final polished writing.
6. **Review before you send, publish or decide.** Verify prices, quotas and availability.
