# Day 8.18: Revision of All AI Tools

One-page revision across all the Day 8 tools, from the course's "AI Tools Revision Master" page. Written in simple words with real-world examples.

> **Source:** the course's revision page (https://ai-revison-tool.netlify.app/). It has no pricing, plan limits or privacy section. Its only privacy points are review notes.

---

## 1. The big idea: keep the jobs separate

**Do not use one tool for everything.** Separate **thinking, making, building, automating and talking.**

```mermaid
flowchart TD
    A["AI TOOLS"] --> T["THINK<br/>ChatGPT, Claude, Perplexity"]
    A --> M["MAKE<br/>Canva, HeyGen, ElevenLabs, Higgsfield"]
    A --> U["AUTOMATE<br/>Zapier, Make, n8n"]
    A --> B["BUILD<br/>Lovable, Bolt"]
```

**Seven categories on the memory map:** AI landscape, research and knowledge, marketing and design, video, voice, automation, no-code AI builders.

---

## 2. Tool cards (best use and what to review)

| Tool | Best for | Review note |
|---|---|---|
| **ChatGPT** | everyday productivity | can hallucinate. Verify current facts |
| **Claude** | writing, long documents, reasoning | verify live data. Design still needs polish |
| **Gemini** | Google Workspace work | features vary by plan and region |
| **Perplexity** | cited web research | verify the sources |
| **NotebookLM** | learning from your own sources | depends on source quality |
| **Canva AI** | quick visuals | templates can look generic |
| **Claude Design** | design thinking and prototypes | not a full design editor |
| **Higgsfield** | AI video and image generation | consistency varies. Needs brand and legal review |
| **HeyGen** | avatar presenter videos | consent for face and voice is essential |
| **ElevenLabs** | realistic voices | consent is critical. Costs scale |
| **Vapi** | developer voice agents | technical set-up and compliance review |
| **Retell AI** | AI phone-call automation | compliance review and human escalation |
| **Zapier** | simple app-to-app automation | complex routing may need Make or n8n |
| **Make** | visual multi-step workflows | needs documentation and error handling |
| **n8n** | self-hosted technical automation | needs security and maintenance |
| **Lovable** | prompt-to-app MVPs | production apps need QA and security checks |
| **Bolt** | browser-based app building | AI-written code needs review |

**Skill levels:** Beginner (Perplexity, Canva, Zapier) to Advanced (Vapi, n8n).

**Common mistakes:** using ChatGPT for every job, skipping source checks, automating a broken process, publishing generated media unchecked, choosing advanced tools too early, ignoring maintenance.

---

## 3. Fast decision formula

| Need | Use |
|---|---|
| Research | Perplexity or NotebookLM |
| Writing | ChatGPT or Claude |
| Design | Claude, then Canva |
| Video | Higgsfield or HeyGen |
| Voice | ElevenLabs, Vapi or Retell |
| Automation | Zapier, Make or n8n |
| Apps | Lovable or Bolt |
| Google work | Gemini |

**Master memory line (short form):** ChatGPT thinks, Claude refines, Gemini works in Google, Perplexity researches, NotebookLM studies, Canva designs ... and Bolt codes in the browser.

**Task-to-tool examples:** competitor scan (Perplexity, with Claude or ChatGPT), avatar training video (HeyGen, with ElevenLabs or ChatGPT), voice appointment agent (Vapi or Retell, with Make or n8n).

---

## 4. Risk levels

| Risk | Examples | Needed |
|---|---|---|
| **Low** | brainstorming, first drafts | still review before sharing outside |
| **Medium** | client-facing content | brand, fact and legal checks |
| **High** | automation, code, voice, decisions | testing, monitoring, consent, escalation paths, clear ownership |

**Human review is needed for:** current facts, compliance workflows, voice and likeness consent, production code, brand claims, client outputs.

---

## 5. Real-world tool chains

```mermaid
flowchart LR
    subgraph "AI Training Business"
    A1["NotebookLM"] --> A2["Claude"] --> A3["ChatGPT"] --> A4["Canva"] --> A5["HeyGen"] --> A6["ElevenLabs"] --> A7["Zapier"]
    end
```

| Business | Chain |
|---|---|
| **AI agency client delivery** | Perplexity, ChatGPT, Claude, Canva, Zapier, Make or n8n, HeyGen or ElevenLabs |
| **Automated content engine** | Perplexity, ChatGPT, Claude, Canva, Higgsfield, ElevenLabs, Zapier or Make |
| **AI training business** | NotebookLM, Claude, ChatGPT, Canva, HeyGen, ElevenLabs, Zapier |
| **AI voice agent business** | ChatGPT (call script), Claude (objection logic), Vapi or Retell, ElevenLabs, n8n, Zapier or Make |
| **SaaS MVP builder** | Perplexity, Claude (PRD), Lovable or Bolt, n8n, Zapier, Canva, HeyGen |

**Example:** a clinic wants fewer phone calls. Chain: ChatGPT, Claude, Retell or Vapi, Make or n8n, CRM.

---

## 6. Quality gates

| When | Do |
|---|---|
| **Before AI** | define the outcome, list sources, assign an approver, note privacy limits |
| **During** | use RCTFC prompts, separate facts from opinions, ask for assumptions, save good prompts |
| **Before delivery** | check claims and citations, review tone and brand, test automations, record what AI made and what humans approved |
| **After launch** | track time saved and issues, collect feedback, update monthly, assign owners |

**Success metrics:** time saved, less rework, team adoption, errors caught.

---

## 7. Starter stacks

| Stack | Tools |
|---|---|
| Beginner creator | ChatGPT, Canva, Perplexity, ElevenLabs, Zapier |
| AI agency | Perplexity, ChatGPT and Claude, Canva, HeyGen and Higgsfield, ElevenLabs, Zapier and Make, Lovable |
| Enterprise productivity | Gemini, Claude, NotebookLM, Make or n8n, Retell or Vapi, Canva Teams |
| Developer or technical | ChatGPT or Claude, Bolt, Lovable, n8n, Vapi, ElevenLabs |
| Training and education | ChatGPT, Claude, NotebookLM, Canva, HeyGen, ElevenLabs, Zapier |

**Advice:** start with **one** tool each for thinking, research, creation and automation. Add specialist tools only when a repeatable use case exists.

---

## 8. Client discovery and AI readiness score

**Questions to ask a client:** What task repeats weekly? Where does it start and end? What inputs and people are involved? What does good output look like? Is data sensitive? Who reviews? What happens on failure? Who maintains it?

**Score 0 to 2 on each:** repeatable task, known inputs, defined output, assigned reviewer, low privacy risk.

| Score | Meaning |
|---|---|
| 0 to 4 | clarify the process first |
| 5 to 7 | good for a guided pilot |
| 8 to 10 | strong candidate for automation |

**Red flags:** unclear ownership, sensitive data, no review or fallback, vague metrics, expecting AI to replace accountability.

---

## 9. RCTFC prompt bank

**RCTFC** = Role, Context, Task, Format, Checks. Prompts on the page: Research Report Builder (Perplexity and Claude), Content Engine Planner, Training Revision System, Voice Agent Design Brief, MVP Builder Brief, AI Adoption Roadmap (30-day plan), Automation Discovery Interview, Brand Content Repurposer, Voice Agent Script Planner, NotebookLM Study Pack, MVP Scope Controller.

**Trainer exercise:** run one task through three tools. ChatGPT drafts, Claude refines, Perplexity validates.

---

## Key takeaways

1. **Separate the jobs:** think, make, build, automate, talk.
2. Use the **decision formula** above to pick a tool in seconds.
3. Higher risk (money, voice, code, automation) means **more testing and human review**.
4. **Start small** with one tool per job, then add.
5. **Score readiness** before automating: repeatable, known inputs, clear output, a reviewer, low privacy risk.
