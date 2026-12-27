# Day 12: Image, Video and Audio AI (Multimedia Tools)

**4 July.** Revision notes in simple words, with real-world examples.

---

## The big picture

Until now the tools worked with **text**. Today we covered the three other kinds of content: **images, video and voice/music**. The idea is the same every time: you describe what you want, and an AI model makes it.

```mermaid
flowchart LR
    A["Idea"] --> B["Prompt<br/>(written by Claude)"]
    B --> C["Image<br/>ChatGPT, Gemini Nano Banana"]
    C --> D["Video<br/>Gemini Omni, Google Flow"]
    C --> E["Avatar video<br/>HeyGen"]
    F["Voice<br/>ElevenLabs"] --> E
    G["Music<br/>Suno"] --> D
```

**Three rules that hold for everything today**
1. **Don't write long prompts yourself.** Ask an AI (Claude, ChatGPT) to write them.
2. **Cost goes up as you go:** text is cheapest, then images, then audio, then video. Video tools are never really free.
3. **Don't keep reworking one output.** Start fresh and give a reference instead.

---

## 1. What is Higgsfield (higgsfield.ai)

**Higgsfield** is a platform that puts **many image and video models in one place**, so you can try different models without separate accounts.

- You get some free credits, then you **pay with credits** for each image or video.
- The site shows a **scrolling gallery** of generated images. Many look so real that you can't tell they are AI. The instructor showed that the last four photos in his editing view were all AI-made.
- Its image-model page gives a simple definition: **AI image models create or edit images from text.** There are two families:
  - **Diffusion models:** start with random noise and clean it up step by step into an image.
  - **Autoregressive models:** build the image piece by piece.
- **Leading models named there:** GPT Image, Imagen and Ideogram V3.
- **Video on Higgsfield costs far more.** The instructor mentioned a plan of about 800 credits for roughly 36 videos of one video model at around **31 USD**, which he worked out as about **₹100 per video**. (As said in class, so check the live price.)
- **His honest take:** he bought it once but doesn't use it every month. Since he needs these tools only now and then, a monthly plan didn't make sense for him. Credits you can buy as needed suit occasional use better.

**Real-world example:** a marketer who wants to compare how three different models draw the same product shot can try them all in one place.

---

## 2. ChatGPT images

- ChatGPT has **one image model** built in (called GPT Image). In a search shown in class, it was ranked the **top image generator in blind human tests**.
- **Free with limits.** You don't need a paid plan just to try it.
- **How to use it:** open a chat, choose **Create image** (or type `/`), and paste your prompt. You can also **attach an image** as a reference.
- **Best for:** realistic photos and ads. The instructor also suggested it for **LinkedIn-style headshots**.
- **Microsoft Copilot uses the same engine.** In Copilot: Library, then Images, then a new visual. You can pick a style (for example photorealistic) and shape, upload a reference, and even **erase** parts of the image. In the demo, Copilot's result was a clear step up. It is paid, and works well if your company already has Copilot.
- **Other names for image tools:** Midjourney, Firefly, Canva AI. They all do the same job.

---

## 3. The 2 main image models

Use these two first: **ChatGPT Images** and **Google Gemini (Nano Banana)**.

| | **ChatGPT Images** | **Gemini (Nano Banana)** |
|---|---|---|
| Models | one image model | several to pick from (a model picker; Pro is sometimes busy and switches to another model) |
| Speed (in the demo) | slower | quicker |
| Free? | yes, with limits | yes, with limits (it asks you to upgrade after a few images) |
| Takes a reference image? | yes | yes (both are multimodal) |

**Which is better? It is subjective.** In the coffee-shop test, the same prompt went into both, side by side, and the class compared the results. Run your own prompt in both and pick.

**Other points from a search done in class (verify live):**
- **GPT Image** was the top overall in blind human tests.
- **Imagen** (Google) has the most photo-real look and is fast.
- **Ideogram V3** is best when you need **accurate text inside the image**.
- **Best free option:** Nano Banana.

### How image models work (simple version)
Think of a painter who starts with a screen of **static noise** and gradually clears it up until a picture appears. That is a **diffusion model**.

```mermaid
flowchart LR
    A["Random noise"] --> B["Clean up<br/>a little"] --> C["Clean up<br/>more"] --> D["Final image"]
    E["Your text prompt"] --> B
    E --> C
```

- During training, the model learned how images turn into noise and back again. It uses that to make new images.
- It works in **steps**, so it takes more effort than text. That's why images cost more than text.
- Every image is a **fresh drawing**, not a copy of an earlier one. This is the reason for the "don't rework" rule in section 6.

---

## 4. Create a skill to write prompts for image generation

**Idea:** you won't write great prompts by hand, and you don't have to. Make Claude do it, once, as a **skill**.

```mermaid
flowchart TD
    A["Ask Claude to create a skill<br/>using the skill creator"] --> B["Tell it: write image prompts<br/>for ChatGPT or Nano Banana,<br/>and say which one to use"]
    B --> C["Ask it to search best practices"]
    C --> D["Skill is created and saved"]
    D --> E["Describe your image in plain words"]
    E --> F["Claude asks a few questions"]
    F --> G["You get a ready prompt"]
```

**Example from class**
1. Ask Claude: *"Give me a prompt to create a very good, high-quality poster for my coffee shop, with a very retro feel, no text at all, purely visual, for Instagram."*
2. Claude asked clarifying questions (this is good, because you always forget details), then wrote the prompt.
3. Paste that prompt into ChatGPT and Gemini and compare.
4. Then ask for a second prompt, for a **realistic, photoshoot-style photo** of the shop, and test it the same way.

**Keep your brand look the same across all images**
- Put the guidelines inside the skill (for example, "pastel colours" or "add an orange tint to all images").
- Even better: **always give a reference image**. Text alone drifts, so attach a sample image each time.

---

## 5. BentoML (and running image models yourself)

This part of the class was about **open-source image models**, the ones you can run on your own computer instead of paying a company.

- **Yes, free local image models exist,** just like the local LLMs from earlier (Ollama, LM Studio). Searching "best open-source image model" brought up models such as **Flux 2**.
- **The catch is hardware.** In class, a quick search showed a typical need of an **NVIDIA GPU with at least 12 GB of video memory, 32 GB of system RAM and a lot of free storage** (the exact storage figure was cut off).
- **That's why companies charge** for image tools, or give only limited free use. They are paying for powerful GPUs.
- **BentoML:** the name is on the class outline, but the transcript did not capture it clearly. As general background (added for revision, not from class): BentoML is an open-source toolkit that packages an AI model so it can be served as an API. It is the kind of tool a developer uses to run an open-source image model like the ones above.

**Real-world rule of thumb:** if you only want pictures, use ChatGPT or Gemini. Running models yourself only makes sense if you have the hardware and a reason, such as privacy or very high volume.

---

## 6. Generating images in ChatGPT and Gemini

```mermaid
flowchart TD
    A["Describe what you want in plain words"] --> B["Claude writes the prompt<br/>(skill from section 4)"]
    B --> C["Paste into ChatGPT"]
    B --> D["Paste into Gemini"]
    C --> E["Compare results"]
    D --> E
    E --> F{"Good enough?"}
    F -->|"yes"| G["Download, then edit in Canva if needed"]
    F -->|"almost"| H["Small fix, 2 to 3 tries at most"]
    F -->|"no"| I["Start a NEW chat with a better prompt<br/>and a reference image"]
    H --> E
```

### Steps
1. Write the prompt with Claude.
2. Open ChatGPT and choose **Create image**. Open Gemini and choose **Create image** (pick a model if you like).
3. Paste the same prompt in both. The class used a **side-by-side window** to compare.
4. If you have a sample picture, **attach it** and say "make one like this, for an ad."
5. Download the result. To edit text or layout, bring it into Canva.

### The most important warning: don't rework the same image again and again
- The instructor showed a video where ChatGPT was asked to **recreate the same image 200 times** with no changes. Small errors built up each time, until the final image was a totally different picture.
- **Why:** the model doesn't copy pixels. Each image is a new drawing from what it has learned, so errors **stack up**. Researchers call a version of this **model collapse**.
- **What to do instead:**
  - **Rework at most 2 to 3 times.** Then stop.
  - **Start a new chat.** The earlier context doesn't help for images.
  - **Give the real reference image again** instead of relying on the model's memory.
- **A live example:** when the instructor asked ChatGPT to put two people into a new scene without re-attaching their photos, it lost track and got both wrong. After he attached the actual images again, the result was much better.

### More tips
- **Always give a reference image** for style or brand colours, not just words.
- **Free is fine to start:** you don't need a paid plan to generate images, only to go beyond the daily limits.
- **Can you tell if it's AI?** Google marks its images in a hidden way, but if someone strips the metadata, you often can't tell.
- **Why "free" won't last:** image generation uses a lot of power and money. The class mentioned the Ghibli-style trend, which put heavy load on servers. Companies give it away now because of the AI boom, so expect limits and prices to change.

---

## 7. Where AI image generation creates value

| Use | Example |
|---|---|
| Marketing campaigns | ad creatives, banners |
| Product mockups | show a product in different settings before it exists |
| Branding concepts | logo and mood-board ideas |
| Presentation design | custom pictures for slides |
| Social media content | Instagram posts, thumbnails |
| Learning and training | illustrations for courses and manuals |

**Return on investment:** faster content creation, lower design cost, more room to experiment, faster campaign launches, and more content produced.

**The big shift:** work that took a designer days can be explored in minutes. A realistic photo that once needed a photoshoot can come from a prompt, free.

**A sellable idea:** many small business owners know nothing about AI and would gladly pay for a polished poster, photo set or ad video.

---

## 8. fal.ai (and what AI media costs)

- **fal.ai** was shown as a place that **lists image and video models with their prices**. The instructor used a price page to show how much you get for **1 dollar** with different models (so many images, or only a few seconds of video).
- **Background (added, not from class):** fal.ai is a platform where developers can call many generative image and video models through one API.
- **The main lesson is cost:** the price list made clear that **video is far more expensive than image**.

**The cost ladder**

| Type | Cost | Why |
|---|---|---|
| Text | lowest | |
| Image | higher | many steps to draw each one |
| Audio and music | higher again | |
| **Video** | **highest** | "an image is worth a thousand words, a video is a thousand images" |

**Examples of video prices mentioned in class (verify live)**
- **Kling:** about **0.112 USD per second**, roughly ₹12 to 14 per second.
- **Higgsfield:** about ₹100 per video on the plan above.
- **For 1 dollar** on one price page you got only a few seconds of video from the top models.

**Because of this, no good video tool is completely free.** A free account may give you one or two clips at most. Offline video models need a very heavy GPU, so that is not an easy route either.

**For developers and automation:** you can call these models through an API too, but it can get very expensive, so watch usage.

---

## 9. Gemini Omni (video generation)

**Omni** is Google's newest video model, described in class as the **best one right now**, better than the earlier Veo 3 and Veo 3.1 versions (the Lite and Fast variants are cheaper versions). It can also generate **sound** with the video.

### How to use it
1. **You need a paid Google AI plan.** On free Gemini there was no "Create video" option. The instructor bought Google AI Pro (about ₹1,950 per month as said in class). He also said a certain mobile recharge plan in India gives Google AI Pro for 18 months, so check offers.
2. **Ask Claude for a video prompt.** Example: a prompt for a **video ad** for a product.
3. In Gemini choose **Create video**, then choose the model (**Flash** or **Pro**), the **landscape** shape, and optionally **add a reference image**.
4. Set the length (the demo used about 8 to 10 seconds). It takes **a few minutes**.
5. The video came with **audio**. Gemini adds a **watermark**, which you must edit out or remove with a paid option.

```mermaid
flowchart LR
    A["Prompt from Claude<br/>+ reference image"] --> B["Gemini Omni<br/>about 8 to 10 sec clip"]
    B --> C["Take the last scene<br/>of the clip"]
    C --> D["Use it as the start<br/>of the next prompt"]
    D --> E["Next 10 sec clip"]
```

### Making a longer video
- Clips are short. You **won't get a 1-minute video in one go.**
- To continue, give the **last scene** of the previous clip as the starting image and ask for the next 10 seconds.
- You **can't tweak just seconds 3 to 5** of a clip. Write the prompt **scene by scene** instead, and make it detailed.

### Google Flow (more control)
- **Flow** is Google's project-style workspace for video. It is a more advanced playground than the Gemini app.
- You can add **reference images and videos** and use the **last frame** to keep scenes consistent.
- Each video costs **credits** (12 for one video in the demo). Credits come with a paid plan.
- It asks you to confirm you have the rights to anything you upload.
- Consistency was good because the prompt was good.

### Other video tools (all work the same way: prompt in, video out)
- **Kling** (including **motion control**, where you give a reference image and a motion video so it copies the movement), **Midjourney**, **Grok** (not truly free), and others.
- **Sora** was named as discontinued.
- **Dance videos** are hard for any AI because of the fast body movement, and costly. Motion control tools are the practical route.

### Rules
- **You can't use photos of famous people** (for example business leaders). The tool refuses.
- **Don't upload video you don't have rights to.**
- Spend time on the prompt, and let Claude write it.

---

## 10. HeyGen (avatars)

**HeyGen** makes **avatar videos**. An avatar is a digital version of you (or a made-up person) that speaks any script you give it. It is the most practical tool of today because you can make many videos without filming each time.

> In the class quiz, a set of videos looked real, but **all of them were AI**.

### Plans (as said in class, verify live)
- **Free:** you can make an avatar and about **3 videos a month** (up to 1 minute) with a **watermark**.
- **Paid:** the instructor pays about **29 USD per month**. It gives credits, better avatars, more languages and a custom digital twin.
- **Everything costs credits:** rendering one scene cost about 2 credits, and a bigger scene about 6 credits. Higher resolution (like 4K) costs more.

### Create your avatar
1. Go to **Avatar, then New avatar, then Clone a real person** (or make a virtual character).
2. Record yourself by **webcam or phone**, for **about 3 minutes**. A good camera, good light and a clean voice give a better result.
3. HeyGen asks you to **read a short consent script** to prove it is you. This **protects identity**. You can't make an avatar of someone else, and laws on this will get stricter.
4. Wait while it builds your avatar.

### Make a video
```mermaid
flowchart TD
    A["Avatar ready"] --> B["Add the script<br/>(type it, or upload your recorded voice)"]
    B --> C["Render the scene<br/>(costs credits)"]
    C --> D["Edit like a video editor"]
    D --> E["Export<br/>(720p or higher)"]
    E --> F["Share link or download"]
```

- **Voice:** the avatar can **try to clone your voice**, but the result may not sound like you. The better option is to **record your own audio** (or train your voice with ElevenLabs, section 12) and use that. In the demo, the video that used his real recorded voice sounded much better.
- **Editing:** it works like a simple video editor. You can **remove the background**, add images or video, **music**, **captions**, a **screen recording**, move **layers** (put your avatar in front or behind), **zoom**, and use **radius** to crop the avatar into a circle. You can have many scenes.
- **Length:** there is no limit on length. The limit is your **credits**.

### Apps inside HeyGen
| App | What it does |
|---|---|
| **PDF or PPT to video** | upload a document, pick an avatar, and it writes a script for each page (about 4 scenes in the demo) and makes the video |
| **Translate video** | pick a video and a language (for example Hindi). It changes the audio and re-syncs the lips. About 5 credits per minute, and a "precision" mode costs about 2 times more |
| **Avatar shorts, video podcast, live avatar, AI studio** | other formats |

- **Translating the script** also worked for Gujarati and Marathi in the demo, so one avatar can speak many languages.
- **How lip-sync works:** your avatar is the base picture. When you give it audio, it changes the **lip movements and expressions** to match. That is all.
- **Real voice cloning needs hours of recording** (the instructor said around 3 to 4 hours for a close match), so don't expect a perfect copy from a few seconds.

### Real-world uses
- Short videos for social media (about 80% of the instructor's channel is AI-assisted, but he still writes the script and records the voice).
- Training and report videos made from a PDF.
- Same message in many languages.
- Being "in many places at once" for your team.

**Honest limit:** the more you regenerate, the more the face drifts. Good input (camera and audio) gives the best result.

---

## 11. Suno AI (music)

**Suno** generates **songs** from a text description.

- **Basic use:** type what you want ("a funny song about tariffs and politics") and it creates a full song with vocals. In class, the first songs were ready in a couple of minutes, and the results were catchy.
- **Hindi works too:** a request for a funny Hindi song produced one.
- **Advanced mode** gives more control:
  - **Lyrics:** write your own, or ask ChatGPT to write them and paste them in.
  - **Style** (for example "hard bass" or "Hindi pop folk, breezy mid-tempo"), **vocal gender**, **weirdness**, **style influence**, **song title**.
- **Paid features** (as shown): use **your own recorded voice**, **Inspo** (use songs as inspiration), a **studio** for editing, and better models.
- **Limits:** the instructor expected it to refuse a request to copy a real singer's voice (there are checks), but did not show it.

**Real-world uses:** background music for videos and reels, funny songs, jingles.

**Copyright (as explained in class, and it keeps changing, so read the terms):**
- On **paid** plans, you own the song and can use it commercially. On the **free** plan, it is for **personal use only**.
- Under current US and international laws, **music made 100% by AI can't be copyrighted**, because a human author is needed.

---

## 12. ElevenLabs (voice)

**ElevenLabs** is the leading tool for **AI voices**. It turns text into natural speech, and it powers many other tools (for example voice agents like Vapi).

- **A library of trained voices**, including Indian-accent voices and English character voices. You can search for an Indian voice and pick one.
- **Text to speech:** choose a voice, type text, and generate. You can adjust **speed, stability, similarity and style**. Changing these changes how expressive or steady it sounds.
- **Making your own voice:**

| Option | Audio needed | Plan |
|---|---|---|
| **Voice design** | none, you describe the voice (under a minute) | |
| **Instant voice clone** | about 2 minutes | |
| **Professional voice clone** | about 30 minutes of clean audio | needs a higher plan (Creator tier) |

- **The instructor's own trained voice** (made from about 2 hours of audio) came out around **80% like him**.
- **Hindi words** were not pronounced well. The voice is only as good as the audio you train it with. **If you want good Hindi, train it with a lot of Hindi.**
- **Free limits:** limited credits, and each text can be regenerated only about 3 times. A low-priced plan is about 5 dollars a month, and using your own voice needs the Creator plan, around 20 dollars (as said in class, so verify). The instructor stopped paying because he wasn't using it daily.

**Real-world uses:** narration for videos, audiobooks, voice agents, accessibility, language dubbing.

**How these tools fit together:** ElevenLabs makes the voice, HeyGen puts it on a face, and Suno adds the music.

---

## Also covered in class (not on the outline)

### Website builders recap (Day 11)
- **Lovable, Bolt, v0 by Vercel, Replit, Firebase Studio, Base44 and others** all do the same thing: you describe the site, and AI writes the code behind the scenes. Pick the one that gives you the most free credits (Lovable was the most common).
- **v0 example shown:** a free plan with about 5 dollars of monthly credits, deploy to Vercel, a visual design mode, GitHub sync and a daily message limit.
- You can ask any of them for a **light or dark mode** in plain words.
- **Post your project on LinkedIn with a short story**, not just a link.

### Making presentations with Claude costs a lot of tokens
- **Question:** a marketer on the free Claude plan used a project with brand guidelines and a slide template, but Claude re-read the template every time and used up the limit.
- **Answer from class:**
  - Slides are built by **writing code**, which is always expensive.
  - **Free plans give very little usage.** The Pro plan (about 20 dollars) gives much more.
  - Try making a **skill that stores the template inside it**, so Claude doesn't re-read everything. It will still read the template each time, but it may save effort.
  - A slide tool (like **Gamma**, coming in the automation part) can be easier for decks.

### Vapi: sharing a public link can drain your credits (follow-up from Day 11)
- A voice agent on a public page spends **your** credits for every visitor. Limiting call length does not stop someone from opening the page again in a private window.
- **A fix suggested in class:** in Vapi's API keys, a public key can be limited to **allowed URLs (origins)**, so only your website can use it. The instructor had not tested this, so try it and check.
- Otherwise, **add credits**, or move to your own setup later.

### What comes next
- **The next classes are on automation:** n8n and Claude first, plus Make, Zapier and Power Automate. The instructor will teach it from first principles, including **RAG and MCP**.
- **Why automation matters here:** pressing buttons in each tool by hand never scales. Things like auto-replying to comments or auto-posting content need an automation behind them.
- **After that: building products** (vibe coding, database, backend, front end, hosting) as the final part.
- **The course is planned to finish in August**, and some classes may run up to 3 hours.

---

## Which tool for what

| Need | Tool |
|---|---|
| Write image or video prompts | **Claude** (a skill) |
| Realistic photo or ad, free | **ChatGPT Images** or **Gemini Nano Banana** |
| Text inside the image must be exact | **Ideogram V3** |
| Try many models in one place | **Higgsfield** |
| Short video clip with sound | **Gemini Omni** (paid) or **Google Flow** |
| Move a person like a reference video | **Kling motion control** |
| A talking video of you, without filming | **HeyGen** |
| Same video in another language | **HeyGen Translate** |
| A song or background music | **Suno** |
| Realistic voice, cloned voice | **ElevenLabs** |
| Run image models on your own PC | **Open-source models such as Flux 2** (needs a strong GPU) |

---

## Key takeaways

1. **Same recipe everywhere:** describe it, the model makes it. Let Claude write the prompt.
2. **Use ChatGPT Images and Gemini Nano Banana first.** Both are free to try.
3. **Always give a reference image** to keep a style or brand look.
4. **Don't rework one image again and again.** Rework 2 to 3 times at most, then start a new chat.
5. **Video is the most expensive.** Don't expect free video tools. Check prices before committing.
6. **Clips are short.** Chain them by reusing the last scene, and write scene-by-scene prompts.
7. **HeyGen needs a good recording and your real voice** for a believable avatar. Never clone another person.
8. **Suno and ElevenLabs** give music and voices. Read the terms, since AI-only music may not be copyrightable.
9. **Open-source image models are free but need a heavy GPU.**
10. **Next: automation.** That is where all these tools get connected so the work runs by itself.
