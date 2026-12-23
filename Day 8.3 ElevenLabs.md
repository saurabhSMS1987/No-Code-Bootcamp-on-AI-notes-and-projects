# Day 8.3: ElevenLabs

Revision notes on ElevenLabs, a companion to Day 8 (AI Tools 1). Written in simple words with real-world examples.

> **Source:** the course's companion page for ElevenLabs (https://elevenlabs-ai.netlify.app/). Prices and limits are **as stated on that page** and described there as a planning snapshot. Check the live pricing page before you buy.

---

## 1. What is ElevenLabs? (in one minute)

**ElevenLabs is an AI audio studio in your browser.** It can turn a script into spoken narration, copy an approved voice, dub a video into other languages, clean noisy recordings, write transcripts, and make music and sound effects.

**Simple picture:** it replaces a whole chain of people and tools: a recording studio, a voice artist, audio-editing software and translators.

```mermaid
flowchart TD
    E["ElevenLabs"] --> V["VOICE<br/>Text-to-speech, voice design,<br/>speech-to-speech, cloning"]
    E --> L["LANGUAGE<br/>Dubbing into other languages"]
    E --> C["CLEANUP<br/>Voice Isolator, Scribe transcripts"]
    E --> M["EXTRAS<br/>Music, sound effects, Studio editor"]
```

**Key numbers on the page:** Eleven v3 text-to-speech supports **70+ languages**. The Dubbing API supports **32 languages**.

**Important boundary:** faster does not mean final. Translations, legal wording, claims, voice permissions and facts still need a human to approve.

---

## 2. Before AI vs after AI

| Situation | Before | After |
|---|---|---|
| Training narration | re-record the whole thing for every update | edit the script and replace only the changed parts |
| Video for many countries | hire voice talent per language and sync by hand | upload, pick languages, review the dubs |
| Noisy interview | live with bad audio or use specialist software | Voice Isolator, compare, re-record only if needed |
| Meeting notes | listen again and type | Scribe transcript, then pull out actions and confirm doubtful parts |
| Background music | license stock tracks and edit | generate music and effects, keep them subtle, check licensing |

---

## 3. Core features

| Feature | Plain explanation | Real-world example |
|---|---|---|
| **Text-to-Speech (TTS)** | type a script, get a voice. Eleven v3 adds audio tags like whisper, laugh, excited | A 90-second welcome message for new employees, with no recording session |
| **Voice Cloning** | copy a voice. **Instant** needs about 1 minute of clean audio. **Professional** needs 30+ minutes of higher quality | An approved trainer's voice used across 50 lessons |
| **Dubbing** | makes versions in other languages keeping the speaker's voice, timing and background sound (32 languages) | One product demo reaching Hindi, Tamil, Spanish and German viewers |
| **Voice Isolator** | removes background noise from a voice. The page notes limits up to 500 MB and one hour | A 20-minute office interview recorded next to a busy street |
| **Scribe** | speech to text with speaker labels and timestamps | A recorded team call turned into minutes |
| **Music and Sound Effects** | made from a text description | A soft background track for a 60-second explainer |
| **ElevenCreative Studio** | a browser timeline for narration, video, captions, music and effects | A monthly training video from script to export |
| **Productions** | AI output checked by a human team, for high-volume or high-stakes localisation | A company-wide announcement in many languages |

---

## 4. Plans and price (as on the page, verify live)

| Plan | Price on the page | What you get | Best for |
|---|---|---|---|
| Free | $0/month | text-to-speech, speech-to-text, sound effects, voice design, music | testing |
| Starter | $6/month | everything in Free, plus commercial license, Instant Voice Cloning, 20 Studio projects, music for commercial use | individuals and small teams |
| Creator | $22 for the first month (50% off), then $11/month. Marked "Popular" | everything in Starter, plus Professional Voice Cloning and more credits | regular creators |
| Pro | $99/month | everything in Creator, plus 44.1 kHz PCM output through the API and 192 kbps audio | API use and high volume |

**Before buying:** confirm plan details, commercial rights, **voice-cloning consent rules** and API needs, because terms can change.

---

## 5. How teams use it

| Team | Problem | AI workflow | Who reviews |
|---|---|---|---|
| HR and training | outdated courses, slow regional versions | clone an approved instructor, update scripts, dub modules | HR and legal |
| Marketing | localisation is expensive | voiceovers, voice tests, dubbing, subtle background audio | brand and language |
| Sales | need local-language pitch material | audio briefings, dubbed demos with approved voices | consent and claims |
| Customer support | help content is all text | audio versions of articles, multilingual clips | support lead |
| Operations | SOP videos are hard to maintain | edit text to update narration, clean field recordings | operations owner |
| Leadership | messages hard to adapt | voice messages, dubbed town halls | communications owner |
| Product | frequent feature updates | regenerate only changed segments, dub explainers | product manager |
| Technology | slow demo narration | developer narration, clean demo audio, transcripts | engineer checks terms |

---

## 6. Best workflow (5 steps)

```mermaid
flowchart LR
    A["1. Prepare the source<br/>clean script, check facts,<br/>mark names and terms"] --> B["2. Pick the tool<br/>TTS, cloning, dubbing, isolator,<br/>Scribe, music, Studio"]
    B --> C["3. Make a short sample<br/>check voice, pace, tone,<br/>pronunciation"]
    C --> D["4. Review like a publisher<br/>facts, audio, consent, brand,<br/>translation, accessibility"]
    D --> E["5. Finalise and document<br/>script version, voice, date,<br/>language, reviewer"]
```

**Starter pilots:** beginner, a 60-second narration. Team, replace one segment in an existing video. Advanced, dub one video into one extra language and compare cost, speed and review effort.

---

## 7. Writing the script for the ear

Prompts follow Role, Context, Task, Format, Constraints. Sample prompts on the page (in my words):

- **Executive narration:** a calm 90-second update with audio tags and a fact-check note.
- **Update an old lesson:** replacement narration under 250 words, with pace notes and a review checklist.
- **Localise a demo:** a dubbing prep table (script cleanup, speaker names, language choice, pronunciation, post-dub review).
- **Clean a noisy recording:** step-by-step Voice Isolator workflow plus a warning that very noisy audio may never sound like a studio.
- **Meeting notes with Scribe:** summary, decisions, actions, risks, owners. Uncertain items marked "Needs confirmation".
- **Background audio brief:** music and effect prompts that stay under the voice, with licensing review.
- **Safe voice policy:** allowed use, banned use, consent, review, storage and escalation. Bans impersonation and unreviewed publishing.

**Tip for writing spoken scripts:** short sentences, fewer commas, clear spoken transitions. Write for the ear, not the eye.

---

## 8. Common mistakes and checks

| Mistake | Fix |
|---|---|
| Poor audio used for cloning | use clean, consented audio and denoise first |
| Trusting dubs without review | have a fluent reviewer check meaning, pronunciation, tone and timing |
| Writing for the eye | shorten sentences and use clear transitions |
| **Publishing a clone without consent** | get explicit permission and define allowed uses |
| Too many dramatic audio tags | use them sparingly |
| No version tracking | log date, voice, model, language, reviewer, file name |

**Final review list:** natural voice, comfortable pace, correct names, faithful translation, accurate claims, documented consent, clearly labelled final file.

---

## Key takeaways

1. ElevenLabs is a **browser audio studio**: voice, dubbing, cleanup, transcripts, music.
2. It shines when you **update often** or need **many languages**, because you change the script and not the whole recording.
3. Start with **one existing script or recording**.
4. **Consent is non-negotiable** for any cloned voice.
5. **Never skip human review** for public, legal, training, customer or leadership content.
6. Do not use it for impersonation, unauthorised cloning or unchecked translations.
