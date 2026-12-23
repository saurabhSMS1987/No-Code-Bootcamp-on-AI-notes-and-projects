# Day 8.10: NotebookLM

Revision notes on NotebookLM, a companion to Day 8 (AI Tools 1). Written in simple words with real-world examples.

> **Source:** the course's companion page for NotebookLM (https://notebooklm-ai.netlify.app/), based on a research note dated May 27, 2026. Prices (in Indian rupees) and features are **as stated on that page**. Check Google's pages for live pricing and regional availability.

---

## 1. What is NotebookLM? (in one minute)

**NotebookLM is a private research room that only reads what you give it.** You upload your sources (PDFs, Google Docs, YouTube videos, audio, spreadsheets, web pages), ask questions, and it answers **with citations back to your material**. Then it can turn the same material into reports, podcasts, slides, infographics, tables, quizzes and mind maps.

**Simple picture:** a research assistant locked in a room with only your documents. It cannot make things up from outside, and it shows you the page where each answer came from.

```mermaid
flowchart LR
    S["Your trusted sources<br/>PDFs, docs, videos, web pages"] --> N["NotebookLM"]
    N --> Q["Cited answers"]
    N --> O["Reports, audio overviews, slides,<br/>infographics, tables, mind maps, quizzes"]
```

- **Think of it as** a "controlled research room", not another chatbot.
- **Good framings:** private research analyst, study partner, business briefing maker, content repurposing engine.
- **Avoid using it for:** free creative writing, live web search during chat, finished slide or brand design, or replacing expert judgement.

*(In class on Day 8, the instructor said NotebookLM is better tuned than a Custom GPT for answering only from your documents.)*

---

## 2. Feature map

| Feature | Plain explanation |
|---|---|
| **Source-grounded chat** | ask across many sources and get cited answers |
| **Audio Overviews** | a two-host podcast-style chat about your sources. You can interrupt live, which is the best demo moment |
| **Studio Reports** | briefing docs, competitor analyses, custom reports |
| **Slide Decks** | presenter or detailed decks, PowerPoint export. A starting draft that needs editing |
| **Infographics** | one-picture summaries in several styles |
| **Mind Map** | click a topic to open a focused chat on it |
| **Data Tables** | turns scattered facts into a table that exports to Google Sheets |
| **Video Overviews** | narrated slideshow-style video. Cinematic video is a premium tier feature |
| **Deep Research / Discover Sources** | finds web sources you can add to the notebook |
| **Flashcards and Quizzes** | study material built from your sources |

---

## 3. Business workflows (real-world examples)

| Workflow | How | Output | Check |
|---|---|---|---|
| **Sales call prep (about 3 min)** | upload client pages, reviews, competitor pages and notes. Ask for gaps, pain points and call angles | briefing doc | verify citations before the meeting |
| **Competitive intelligence** | add competitor pages, pricing screenshots, PDFs, reviews. Use Data Tables | comparison table | check the freshness of sources |
| **Content repurposing** | one notebook gives a report, audio overview, infographic, slide outline and mind map | many formats | adjust the tone for each audience |
| **Meeting and transcript synthesis** | find decisions, risks, objections, owners and contradictions across meetings | action memo | confirm commitments with people |

---

## 4. The 5-step method

```mermaid
flowchart TD
    A["1. Define ONE goal for the notebook"] --> B["2. Curate trusted sources,<br/>remove the irrelevant"]
    B --> C["3. Ask targeted questions<br/>compare, find gaps, extract risks, find contradictions"]
    C --> D["4. Generate the output that fits the use"]
    D --> E["5. Human review and ship<br/>check citations, remove unsupported claims,<br/>finish design in a proper tool"]
```

**Beginner rule:** one question or goal per notebook. Avoid random uploads and vague questions.

---

## 5. The Studio outputs and their watch-outs

| Output | Best use | Watch-out | Review |
|---|---|---|---|
| Report | briefings, competitive analysis | can over-compress detail | check citations and assumptions |
| Slide Deck | reading or presenting | not fully editable design | rebuild in Slides, PowerPoint or Canva |
| Infographic | social or internal visuals | may not match your brand | verify facts |
| Mind Map | navigation, study maps | copies the source structure | ask for trade-offs and risks |
| Data Table | pricing, facts, trackers | can miss scattered details | spot-check rows |
| Audio Overview | commute learning, recaps | sounds confident even when oversimplified | not for final policy statements |
| Video Overview | explainers | slow to make | generate before a workshop |

---

## 6. Plans (as on the page, in rupees)

| Plan | Price | Notes |
|---|---|---|
| Standard (free) | ₹0 | enough for demos, grounded Q&A and basic Studio |
| Google AI Plus | ₹100 per month for 3 months, then ₹399 | 200 GB storage. Suggested entry paid plan |
| Google AI Pro | ₹489 per month for 3 months, then ₹1,950 | 5 TB storage. For power users and researchers |

Annual billing is said to save 16%, but check your own checkout. **Free is usually enough for a 90-minute session.** Confirm live pricing, region, offers, source limits and watermark rules first.

---

## 7. Limits

- **Large documents** may need splitting, and there are **source limits**.
- Chat **does not browse the live web** unless you add web sources.
- Slides are **drafts**. Creativity is weaker than Claude, ChatGPT or Gemini.
- Some premium outputs are restricted.
- **Privacy:** be careful with personal, confidential or regulated data. The page gives no detailed data-handling policy.
- **Review rule:** before client, public, legal, HR, finance, medical or executive use, check citations, freshness and unsupported claims.

---

## 8. How it compares

| Tool | Strength | Weakness | Choose when |
|---|---|---|---|
| **NotebookLM** | cited synthesis of trusted sources, many output formats | creativity, live browsing, polished slides | you already have documents you trust |
| **Perplexity** | fast web research with citations | private-document work | you need current public information |
| **ChatGPT with files** | writing, coding, ideas, broad analysis | strict source-only answers unless you constrain it | you need work beyond the sources |

**Teaching line:** NotebookLM is not for inventing ideas from nothing. It is for making sense of material you already trust.

---

## 9. Prompts (RCTFC)

**Role, Context, Task, Format, Checks.**

| Prompt | What it does |
|---|---|
| Client briefing document | executive brief for a client meeting, **only from the notebook**, every claim cited, under 900 words, with discovery questions |
| Competitor comparison table | columns for customer, promise, pricing, proof, gaps, opportunities. Writes "not found in sources" for gaps |
| Slide deck narrative | 10-slide outline, one message per slide, evidence, a suggested visual, speaker notes. Does not invent charts |
| Course learning pack | takeaways, common misconceptions, quiz, exercises, cheat sheet |
| Source quality and gap audit | judges reliability, freshness, bias, gaps and contradictions. Does not answer the question yet |

---

## 10. Demo flow (90 minutes)

1. Prepare a clean notebook with 3 to 5 sources and pre-generate slow outputs.
2. Explain: this is chat with **trusted sources**, not general chat.
3. Upload, ask, and **click the citations** to prove grounding.
4. Run a business workflow and turn the answer into a report.
5. Show one wow output: the **interactive Audio Overview** (play the hosts, then interrupt with a question).
6. Close with the limits: source limits, no live web, privacy, human review.

---

## Key takeaways

1. **NotebookLM answers only from your sources, with citations.**
2. **One notebook, many outputs:** report, podcast, slides, infographic, table, quiz, mind map.
3. Use it for **5 to 50 trusted sources**: sales prep, competitor research, study, transcripts.
4. Not for brainstorming from zero or live internet answers.
5. **Click the citations** and review before sharing.
6. Pair it with Perplexity (current web facts) and a writing AI (final polish).
