# Day 6 Notes: Mobile Application with Claude

**Session:** 7 June, Day 6: Cowork in action, then building an Android app
**Builds on:** Day 5 (skills, connectors, plugins, Cowork basics)

> **Note:** features, plan access and limits are as shown in the class and change often. Check claude.ai for current details.

---

## The big picture

```mermaid
flowchart LR
    A["Cowork<br/>works on your computer"] --> B["Tools it can use<br/>browser, schedule, phone, live artifacts"]
    B --> C["Plan the app<br/>write-spec PRD"]
    C --> D["Build the app<br/>Claude Code + Android Studio"]
    D --> E["Run on a virtual phone<br/>then publish"]
```

---

## 1. Claude Cowork vs. Claude Code

- **Same brain, different job.** Claude Code was built first. Cowork was then built using Claude Code.
- Think of **two students with the same ability.** One is sent to engineering, the other to an MBA. After 10 years one is a coder and the other a business person. The core is the same Claude. Only the **system instructions** differ.

| | Claude Code | Claude Cowork |
|---|---|---|
| Role | Developer. Writes code files | "Claude Code for non-developers". Everyday work |
| Output | Mostly code | Reports, files, research, browser tasks |
| Models | Haiku, Sonnet, Opus | Haiku, Sonnet, Opus |

**What is shared**
- Both live in the **Claude desktop app** (download from claude.com/download). They need a **paid plan.**
- In class, one **$20 Pro** subscription covered Chat, Cowork and Code.
- **Usage is shared** across Chat, Cowork and Code. If the quota runs out, none of them work.
- Skills, connectors, plugins, projects and artifacts work the same way in concept. Claude Code has its own slash commands.

**How Cowork works behind the scenes**
- Requests still go to **Claude's servers.** It does not work offline. File contents are shared with Claude.
- Claude replies with what to do ("create this file, read that file"), and Cowork does it on your machine.
- **Key line:** earlier you went to AI and uploaded your files. Now **AI comes to you.**

```mermaid
flowchart LR
    U["You"] --> CW["Cowork on your computer"]
    CW <--> S["Claude servers (the brain)"]
    CW --> F["Your selected folder<br/>read, create, edit"]
```

---

## 2. Permissions for Claude Cowork

- You **pick a folder.** Claude can only work inside folders you choose, and nowhere else. You can select more than one and remove them later.
- When you select a folder, a warning appears. In plain words: Claude can **read, edit and permanently delete** files in that folder and its subfolders, and **may share file contents with third-party tools it connects to.** Be careful with sensitive information.
- **Rule:** never share what you would not hand a colleague. (Class example: you would not give a co-worker your salary slip.)
- You also choose the **model** and **effort level** for each task.

**Demo: research report**
1. Selected a folder, then asked for a report on a topic (the class used "Trumponomics").
2. Cowork asked clarifying questions: goal of the report, which aspect, output format.
3. It split the job into **4 tasks** and did them one by one, showing progress.
4. It used web search, showed its sources, and **saved a Markdown report in the folder.**

**Chat vs. Cowork:** both can write the report. Only Cowork can **save it into your folder.** Same brain, but this one can act on your machine.

**Other demo:** with two folders selected, it compared them by listing what each contained. The takeaway: it can do anything you can do on your machine, including merge or delete, so be careful.

**Safety tips**
- Keep secrets (like `.env` key files) **out of the shared folder.**
- Your computer must be **on** for it to work.

---

## 3. How to access Amazon via Claude

- Cowork can **control a browser.** The demo prompt: "Go to Amazon.in and add the latest iPhone to the cart."
- Behind the scenes it opened Chrome (the class mentioned Playwright, a browser-control tool), scrolled the page, and took screenshots.
- It reported that the model asked for was no longer available, suggested the current Pro model, and **added it to the cart** after approval.

**Things to know**
- **Token use is high** because it reads screenshots, and images are heavy in tokens.
- It was not logged in. Payment is technically possible, but the instructor chose not to try it.
- It can continue working while you do something else.

---

## 4. Form filler using Claude

- Idea: filling a long form is tedious. Cowork can open the form in the browser and fill it in.
- In the demo the instructor deliberately did **not** use his own details, to avoid exposing personal or internal information.
- To do this it used the **Claude in Chrome** extension (next section).
- **Rule:** use dummy data when demonstrating. Do not feed personal or company information to a form you are only testing.

---

## 5. Claude for Chrome extension and how to use it

- **Claude in Chrome** is a normal Chrome **extension.** It lets Claude act inside your Chrome browser.
- Cowork asks for it when a browser task needs it. Install it when prompted.
- You may need **both** Cowork and the extension for these tasks.
- If Claude has Chrome access, it can open pages you are logged into, such as webmail or messaging sites. **Only allow what you are comfortable with.**
- Note: it only controls **Chrome,** not other browsers.

---

## 6. Create a scheduled task

Like a co-worker you ask: "Reach the office at 9 every day and run this for me."

**Steps in the demo**
1. Open **Scheduled** and create a new task.
2. **Name:** Daily AI updates.
3. **Description:** go through the internet and search for the daily AI and big tech updates, then create a summary meeting.
4. **Model:** Haiku (it is a simple task, so a cheap model is enough).
5. **Frequency:** daily, with a time.
6. **Ask:** create a calendar meeting with the summary for 9 AM the next morning.
7. Save, or use **Run now** to test.

```mermaid
flowchart LR
    A["Name + description"] --> B["Pick model<br/>Haiku for simple jobs"]
    B --> C["Set frequency and time"]
    C --> D["Save"]
    D --> E["Runs automatically<br/>if the computer is on"]
```

**Things to know**
- **"Act without asking"** is risky (it was in beta). Claude uses connectors without pausing for approval, which can put data at risk.
- The app warns about **peak hours** (per the in-app notice, 5 to 11 AM Pacific), when your session usage drains faster.
- **Be specific.** Say "tomorrow at 9 AM," not just "9 AM."
- It created the event in the primary calendar (the demo meeting was "AI and Big Tech," 9 to 10 AM).
- **Scheduled task vs. skill:** a skill is only instructions. A schedule **runs by itself.** (It works like Task Scheduler on Windows, an agent that runs on a timer.)
- It only runs if the **computer is on** and the **plan is active.**
- Delete tasks you no longer need.

---

## 7. Dispatch to Claude

**Dispatch = control Cowork on your computer from your phone.** You can be anywhere.

**Setup:** same Claude account on the desktop and on the phone.

**Demos from the phone**
- "Get the latest file from my Downloads folder."
- "Go to my Claude Cowork folder on the desktop and start researching..." (it asked for permission: *Allow once*).
- "Go to Test Folder 2 and create an analysis of titanic.csv."
- "Add a MacBook to my Amazon cart." It asked for colour and size, then added it.

```mermaid
flowchart LR
    P["Your phone<br/>Claude app, same account"] --> I["Internet"]
    I --> D["Your computer<br/>on, awake, online"]
    D --> T["Cowork does the work<br/>in your folders"]
    T --> P
```

**Things to know**
- The computer must be **on, awake and online.** If it is closed, asleep or offline, it does not work.
- Phone and computer **do not need to be on the same network.**
- It is the same chat, just remote. Think of a friend sitting at your desk typing what you tell him.
- Only your signed-in phone is linked. **Never share your account.**
- You can ask it what is in your folders, so you do not need to remember file names.

---

## 8. Adding apps that we deny access for Claude

- In the **Cowork / computer-use settings** you choose what Claude may touch.
- You can **block specific apps.** The demo blocked a messaging app (WhatsApp) and a browser (Vivaldi).
- Rule shown in the app: any request to access those apps is **automatically rejected.** Claude may still affect them **indirectly** through other allowed apps.
- You can also turn off browser use or computer use altogether.

| Allow | Deny |
|---|---|
| The one project folder | Personal chat apps |
| Browser, if needed | Banking or private browsers |
| Connectors you need | Anything with sensitive data |

---

## 9. Customize in Claude

- **Customize** in Cowork is the same panel as in Chat: **Skills, Plugins, Connectors.**
- Skills and plugins you set up in Chat show up here too.
- You can **install, update, uninstall and customize** plugins. Example: customize the engineering plugin to fit your company.
- Cowork also shows extra **local connectors** that only exist on a desktop (see Day 5).

---

## 10. Live artifacts in Claude

**Normal artifact:** a static page that lives on Claude's server. It does not update by itself. You must ask again.

**Live artifact:** a page saved on **your computer** that can **pull fresh data** from your connected apps.

| | Normal artifact | Live artifact |
|---|---|---|
| Lives on | Claude's server | Your machine |
| Updates | No, must be recreated | Yes, on reload |
| Data | Fixed when created | Pulled from connectors |

**Demo**
1. Asked: "Create a week-at-a-glance page from my calendar with a short summary for each day."
2. Then: "Make it a live artifact and add a Refresh button."
3. It was saved locally (the app offers **Show in folder**).
4. **Reloading** the page fetched the latest calendar events through the Calendar connector. (In the demo, the page's own Refresh button did not reload data, but the reload did.)

**Why "live":** a file on your own machine can be changed any time. Something on another machine can be switched off.

**Notes:** it uses tokens. Deploying it daily to Netlify is possible but was not tried. For data that changes a lot, a database is the better design.

---

## 11. HeyGen demo

- A short **preview** of AI video tools covered later in the course.
- Shown: AI-made videos of the instructor, including a "funny version of me," and the **same clip in different languages** (audio clips in several Indian languages).
- The point: such tools can turn text and a script into talking-head videos, and translate or dub them.
- A related tool preview: **Perplexity Finance** for a stock watchlist.
- The class will master these tools later. Nothing was built here.

---

## 12. Android Studio

**What it is:** the official tool (IDE) from Google for building **Android** apps. For iPhone apps the equivalent is **Xcode** (from Apple, runs on Mac).

**Analogy:** to play or test a PS5 game you need a PS5. To test an Android app you need Android Studio.

**Why you still need it with Claude:** Claude writes the code, but Android Studio **builds the app and runs it** on a test phone.

**Key pieces**
- **New Project > Empty Activity** for phone and tablet (other choices are watch, TV, car and XR).
- It generates **boilerplate code** (a basic starter that every app has). The language here is Kotlin, similar to Java. You do not need to read it.
- **Device Manager** creates a **virtual phone** (emulator) such as a Pixel or tablet. It boots like a real Android phone.
- **Why an emulator:** you may not own an Android phone, you keep your own phone free, and you can test older Android versions.
- The emulator uses a lot of memory. Stop it when you are done.
- **Run button (play):** builds the app and installs it on the virtual phone.
- Java must be installed on your computer.
- Publishing to the Play Store is covered at the end of the demo.

---

## 13. Write spec plugin

**PRD (Product Requirements Document):** a document that says what to build, which features are in, and what is out. You can share it with a developer or with Claude.

- **/write-spec** is a skill from Claude's **Product Management plugin.** (It is provided by Claude, not by the instructor.)
- Find it by searching the plugins, make it active, then type **/write-spec** in the chat.

**Prompt used:** plan a new, basic but fun Android app, an **expense tracker plus splitter.** Research the internet to make it better. Create a complete PRD that can be shared with a developer.

**Claude asked clarifying questions. The answers chosen:**
- Who uses it: all of the above.
- Angle: fun and unique (memes after adding an expense).
- Must **work offline.** No internet, no API, no database, no AI. This keeps it simple.
- Include a **Bollywood meme library.**
- Monetization: free. No payment integration. Just track who owes what.
- Easy to use, not advanced, quick to develop.

**The PRD it produced had:** problem statement, goals, non-goals, competitive landscape, features and next steps (such as streak badges, WhatsApp export and a meme library).

**Best practice:** make the PRD first. Going straight to code also works, but the PRD gives a better result.

---

## 14. Android app demo (step by step)

**Goal:** build a fun expense-splitting app and run it on a virtual Android phone.
**Result:** an offline app with groups, members, expenses, splitting and **a random meme after each expense.**

### The three tools and their jobs

| Tool | Job |
|---|---|
| **Cowork /write-spec** | Plans the app and writes the PRD |
| **Claude Code** (in the desktop app) | Writes and changes the app's code |
| **Android Studio** | Builds the app and runs it on the virtual phone |

> **Key idea:** Claude and Android Studio are **not connected.** They both work on the **same project folder.** (Class analogy: two people editing the same shared Google Sheet without knowing each other. Each sees the other's changes.)

```mermaid
flowchart TD
    A["1. Install Android Studio"] --> B["2. New project<br/>Empty Activity, phone and tablet"]
    B --> C["3. Create a virtual phone<br/>Device Manager"]
    C --> D["4. Plan: /write-spec<br/>creates the PRD"]
    D --> E["5. Open Claude Code<br/>select the SAME project folder"]
    E --> F["6. Ask Claude to build the app<br/>from the PRD"]
    F --> G["7. Fix build errors<br/>Claude proposes the fix"]
    G --> H["8. Add features<br/>meme library"]
    H --> I["9. Sync and Run<br/>in Android Studio"]
    I --> J["10. Test on the virtual phone"]
    J --> K["11. Build an APK"]
    K --> L["12. Publish<br/>Google Play Console"]
```

### Phase A: Set up the tools (Android Studio)
1. Install **Android Studio** (works on Mac and Windows).
2. **New Project > Empty Activity** (phone and tablet). Pick a name and a folder, for example "my third app."
3. Open **Device Manager** and create a **virtual phone** (a medium phone).
4. First check: press **Run** on the starter project. It builds the empty starter app and installs it on the virtual phone. (In class this first run showed an SDK-version build error. Errors like this are fixed with Claude's help, see Phase D.)

### Phase B: Plan the app (PRD)
1. Open a Claude chat in the desktop app.
2. Use **/write-spec** with the expense tracker and splitter idea. Ask it to research online.
3. Answer its questions (offline, fun angle, free, quick to develop).
4. Result: a **PRD.** Save it to the project folder.

### Phase C: Build the app with Claude Code
1. Switch to **Claude Code** in the desktop app.
2. **Select the same project folder** that Android Studio uses. This is the step that links the two.
3. Prompt: create the app from the PRD, keep the development **quick and basic.**
4. Claude Code first **reads the project:** it checks the language (Kotlin) and the structure of the files, then opens only the files it needs.
5. Approve its requests (for example, permission to build and debug the app).

### Phase D: Fix errors
- A build error appeared: a library needed to be changed to match the SDK version.
- Claude Code suggested and applied the fix, such as using a library version compatible with the SDK.
- You do not have to understand the code. Report the error and let Claude fix it.

### Phase E: Add a feature (meme library)
1. Ask Claude to add the Bollywood meme library.
2. Copy meme images directly into the project folder.
3. If Claude asks to search for recent images, you can deny and tell it: "I have added the images to the project folder."
4. Ask for a **clean build.**

### Phase F: Run and test
1. In Android Studio, click **Sync Now** so it picks up Claude's changes.
2. Start the virtual phone and press **Run.**
3. The app installs ("Installed successfully") and opens.

**What the demo app did**
- Create a **group** and add **members.**
- Add an **expense** (for example, a pizza).
- After adding an expense, a **random meme pops up.**
- Tracks who paid and who owes whom.
- All data stays **on the phone** (offline).

### Phase G: Other apps shown
- An earlier **expense and splitting app** with the same idea.
- A **Hand Cricket game:** toss, pick numbers 1 to 6 against the CPU, chase a target score.
- Android Studio can **build an APK** (the installable Android app file).

### Phase H: Publish to the Play Store
1. Create a **Google Play Console** account. It is a **one-time $25 fee.**
2. Create the app. It asks for app name, package name, app or game, free or paid, and declarations. Claude can help fill these in.
3. Upload the app and set up **closed testing:** invite testers with an access code.
4. Wait for review. It can take from a few hours to about a week.
5. For updates later, create new **versions** (the demo app was on version 2).

> The full publishing process will be covered later. The instructor noted that the one live app he showed was built with about 11 to 12 skills made with a friend.

### Quick recap

| Step | Tool | Output |
|---|---|---|
| Plan | /write-spec | PRD |
| Code | Claude Code | App code in the project folder |
| Build and test | Android Studio | App running on a virtual phone |
| Release | Play Console | App on the Play Store |

---

## Key takeaways

1. **Cowork = Claude Code for non-developers.** Same brain, different instructions.
2. **Permissions matter.** Share only the folders you need, and keep secrets out.
3. **Cowork can use your browser** (with the Chrome extension) to shop, fill forms and research.
4. **Scheduled tasks** run on their own but need your computer on. Be specific about dates and times.
5. **Dispatch** lets you send tasks from your phone to your computer.
6. **Deny apps** you do not want Claude to touch.
7. **Live artifacts** stay on your machine and refresh with new data.
8. **/write-spec** turns an idea into a PRD.
9. **Android Studio runs the app; Claude writes it.** They share the same folder.
10. **App building flow:** plan, code, fix errors, add features, sync, run, publish.
