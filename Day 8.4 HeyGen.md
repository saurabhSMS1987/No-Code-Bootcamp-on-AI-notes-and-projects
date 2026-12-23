# Day 8.4: HeyGen

Revision notes on HeyGen, a companion to Day 8 (AI Tools 1). Written in simple words with real-world examples.

> **Source:** the course's companion page for HeyGen (https://heygen-ai.netlify.app/). Prices, credits, dates and compliance statements are **as stated on that page**. Verify pricing and compliance before buying or deploying.

---

## 1. What is HeyGen? (in one minute)

**HeyGen turns a script into a video of a person speaking it** (an AI avatar), with no camera crew. Think of it as a **virtual video studio**.

**Headline feature: the Digital Twin.** You record a short reference video of yourself once, and then HeyGen can make new videos of "you" saying new things, in many languages.

```mermaid
flowchart LR
    S["Script"] --> H["HeyGen"]
    A["Avatar<br/>(stock or your Digital Twin)"] --> H
    V["Voice<br/>(stock or cloned)"] --> H
    H --> O["Presenter video<br/>with captions and lip-sync"]
```

**Numbers on the page:** 175+ languages on paid plans, a 15-second reference video for Avatar V, a 3-minute limit for Video Agent output, 100K+ businesses served. The page also states the company began as Movio in 2020 and is based in Los Angeles.

**Honest caveat:** HeyGen gives you a **draft**. It does not replace message strategy, legal review, fact-checking or cultural review.

---

## 2. Why it matters

- The saving comes mainly from **less coordination** (booking, recording, editing, translating, re-doing), not from cheap software.
- Three benefits: **speed**, a **consistent presenter and brand**, and **affordable localisation**.

| Situation | Without AI | With HeyGen |
|---|---|---|
| Onboarding policy changes | re-record the HR video | edit the script and regenerate |
| Global announcement | separate versions per country | translate with lip-sync |
| Sales follow-up | plain email | a short personal video message |
| Course update | re-film the lecturer | change the changed lesson only |

---

## 3. Core features

| Feature | Plain explanation |
|---|---|
| **AI Studio** | the main editor: script in, video out. Most control |
| **Video Agent** | give it a prompt and it builds the script, scenes, avatar, voice and video. Fast drafts |
| **Avatar V / Digital Twin** | realistic avatar from a 15-second reference video |
| **Video Translation with lip-sync** | translates speech and re-draws the lips to match |
| **Avatar Shots** | 15-second cinematic clips for ads and social |
| **Seedance 2.0 integration** | puts Digital Twins into dynamic cinematic scenes |
| **LMS and SCORM export** | for training platforms. Business plan only |
| **Brand Kit** | stores logos, colours, fonts and assets |

---

## 4. Best workflow (7 steps)

```mermaid
flowchart TD
    A["1. Decide the business goal"] --> B["2. Write and review the script FIRST"]
    B --> C{"3. Choose a mode"}
    C -- "need control" --> D["AI Studio"]
    C -- "need a quick draft" --> E["Video Agent"]
    D --> F["4. Pick avatar and voice<br/>stock for drafts, Avatar V or Digital Twin for high stakes"]
    E --> F
    F --> G["5. Generate in 45 to 60 second scenes"]
    G --> H["6. Review like a producer<br/>lip-sync, captions, gestures, facts"]
    H --> I["7. Export and document<br/>script, prompt, settings, approvals"]
```

**Example:** an HR team needs a 2-minute update on a new leave policy. They write and approve the script, use a stock avatar for the first draft, switch to the company's Digital Twin for the final, generate it in two short scenes, check lips and captions, then export.

---

## 5. Free vs paid, and credits (as on the page)

| Plan | What you get | Use for |
|---|---|---|
| Free | stock avatars, test videos up to 1 minute, 720p with watermark, 30+ languages | trying it out only, not client-facing |
| Creator | no watermark, 1080p, 175+ languages, Digital Twin and voice clone access | the minimum for real demos |
| Business | adds LMS and SCORM export | training teams |

**Credit cost per minute (page):** Avatar III costs 3, Avatar IV or V costs 20, Video Agent costs 20, Video Translation costs 5, Precision Translation costs 10, and Digital Twin training costs 60 per training.

**Layman tip:** credits drain fast on the premium avatar. Use cheap stock avatars for drafts and the premium one only for the final.

---

## 6. Updates in 2025 to 2026 (as on the page)

| When | Change |
|---|---|
| 2025 | Video Agent public launch |
| Feb 2026 | ChatGPT integration |
| Mar 2026 | pay-as-you-go API |
| Apr 2026 | Avatar V launch, Seedance 2.0, Gamma integration |
| May 2026 | credit-based pricing |

Older tutorials may not match today's screens.

---

## 7. Who uses it

| Team | Example |
|---|---|
| Marketing | one product campaign in many languages |
| Sales | personalised 45 to 60 second follow-up videos |
| HR and learning | onboarding and policy training (LMS export on Business) |
| Leadership | global internal announcements |
| Customer support | help-centre walkthroughs |
| Product | release-note explainers |
| Operations | SOP training libraries |
| Education | lesson updates without re-recording |

Each use needs a **human review step** before it goes out.

---

## 8. Prompting (RCTFC)

**Role, Context, Task, Format, Checks.** The page offers ten prompts: training script, sales outreach, product explainer, employee onboarding, leadership announcement, localised video, customer support, social short, compliance or policy update, and video review.

**Common rules in every prompt:** use **only the material you supplied**, flag missing facts, and require human review.

**Example (illustrative):** "You are a sales trainer. Using only the notes below, write a 45-second follow-up script for a prospect. Warm tone. Mark any missing facts. Do not invent numbers."

---

## 9. Demo order and workshop

- Show: Digital Clone demo, then a **language swap**, then Video Agent, then cinematic Avatar Shots.
- A 90-minute workshop: explain HeyGen, show the free UI, run a pre-made Digital Twin demo, translate one clip, then have teams write a prompt and a QA checklist.

---

## 10. Limits and common mistakes

**Limits (page)**
- Credits burn quickly on Avatar IV and V.
- Scenes are capped at 3 minutes.
- Credits can be lost on failed jobs.
- No published HIPAA documentation as of March 2026.
- Imported workflows may degrade the voice.
- Very expressive motion can look unnatural.

**Mistakes to avoid**

| Mistake | Better habit |
|---|---|
| Generating before the script is reviewed | review first |
| Using the premium avatar for every draft | stock avatar for drafts |
| Trusting translations blindly | have a fluent person check |
| Making videos too long | short 45 to 60 second scenes |
| **Skipping consent and governance for Digital Twins** | get permission and set rules |

---

## Key takeaways

1. **HeyGen = script in, presenter video out.** No camera needed.
2. **AI Studio** for control, **Video Agent** for quick drafts.
3. Use **stock avatars for drafts** and **Avatar V or a Digital Twin for important content**.
4. Keep scenes **short (45 to 60 seconds)**.
5. **Consent first** for any Digital Twin or cloned voice.
6. A strong script plus human review matters more than the software.
