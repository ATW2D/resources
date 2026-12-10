# The ATW 2D Production Guide: how we make animated horror and thriller Reels with Claude Code

This guide explains, in plain English, how the Instagram page **@ATW_2D** makes its short animated horror and thriller
Reels, and how you can set up something similar yourself. You don't need to be a programmer. Wherever we use a
technical word, we explain it the first time.

**How to read this guide**
- Each chapter stands on its own, so you can jump to the one you need.
- **"How we do it"** describes our own setup. Our code is private, so this guide explains the method, not our files.
- **"Build your own"** gives you the exact words to ask Claude Code, so it can build the same piece for you.
- Anything we haven't tested is marked **(not tested by us)**.
- Commands go in grey boxes. You type them into a *terminal*, the text window where you give your computer commands. On
  a Mac it's the **Terminal** app; on Windows it's **PowerShell**.

---

## Contents

1. [Introduction](#chapter-1--introduction)
2. [Setting up your computer](#chapter-2--setting-up-your-computer)
3. [How the system is organised](#chapter-3--how-the-system-is-organised)
4. [Writing the story](#chapter-4--writing-the-story)
5. [From script to scenes](#chapter-5--from-script-to-scenes)
6. [Making the animation](#chapter-6--making-the-animation)
7. [Voice and sound](#chapter-7--voice-and-sound)
8. [Rendering the video](#chapter-8--rendering-the-video)
9. [Quality checks](#chapter-9--quality-checks)
10. [Working with Claude Code](#chapter-10--working-with-claude-code)
11. [A full walkthrough, from idea to finished Reel](#chapter-11--a-full-walkthrough-from-idea-to-finished-reel)
12. [Ideas for the future](#chapter-12--ideas-for-the-future)

Also see: [Tools and repos that helped us](TOOLS_AND_REPOS.md) · [Voice guide](VOICE_GUIDE.md) ·
[Comment-to-DM guide](COMMENT_TO_DM_GUIDE.md) · [Quick-start setup](SETUP_GUIDE.md)

---

## Chapter 1 — Introduction

### What ATW 2D is
ATW 2D is a "faceless" Instagram page: nobody appears on camera. Every Reel is a short 2D cartoon with a narrator's
voice, captions, sound effects and music. The video is vertical (1080 × 1920 pixels, 30 frames a second), which is the
shape Instagram Reels use.

Nothing is filmed, and no AI picture or video generator is used. **Every frame is drawn by code.** The characters,
rooms, lights and camera moves are all written as code, and a free tool called Remotion turns that code into a video.

### The horror and thriller format
Our main series is **Rules After Dark**: original, made-up horror stories, each 25–35 seconds long, always labelled as
fiction. A typical one goes like this:

- **The first picture** (frame 0) shows the creepiest image in the story, so people stop scrolling.
- **The first few seconds** set the place and the "rule": *"Never eat at that dhaba at night."*
- **The middle** breaks the rule, and the tension builds one step at a time.
- **The end** has a twist, and a last line that makes the viewer think of one friend to send it to.

Our stories are set in everyday Indian places: a highway dhaba, a lift, a bedroom, an apartment terrace. Familiar
places are scarier.

### What the system does
It takes **one line of story idea** and turns it into a finished, checked video, ready for a person to approve:

```
 Idea  ─►  Script  ─►  Voice  ─►  Timing  ─►  Animation  ─►  Sound mix  ─►  Video  ─►  Checks  ─►  Cover
 (you)    (Claude)   (Gemini)   (Whisper)    (Remotion)    (our code)    (Remotion)  (our code)  (Remotion)
```

A person approves the work three times: the script, a rough preview (called an *animatic*), and the final video.
Nothing is posted without that last approval.

### How it started
1. **Instagram first.** The page began as a home for narrated, animated stories. The first Reels were history
   stories.
2. **Research.** Before building anything, we studied what other animation pages did, and which free and
   open-source tools existed and were allowed. We looked at 33 open-source projects, and noted which to use, which
   to adapt, which to watch, and which to reject, and why.
3. **Claude as the orchestrator.** The key idea was to use **Claude Code** (Anthropic's AI coding assistant, which
   works inside a folder on your computer) as the "orchestrator". It writes the scripts and the animation code, runs
   every other tool in the right order, and checks the results. A person stays in charge of every decision.
4. **Two Claude sessions working side by side.**
   - The **Studio** makes the videos: script, voice, animation, sound, checks and covers. It never posts.
   - The **Social Engine** handles Instagram: research, captions, hashtags, scheduling, posting through Instagram's
     official API, and reading the results.
   Each one keeps to its own job, and the owner approves every post.
5. **The move to horror.** After history and everyday-life topics, the page moved to horror and mystery. This guide
   describes that horror setup.

### The tools, and what each costs
| Job | Tool | Cost |
|---|---|---|
| Writes scripts and code, runs everything | [Claude Code](https://claude.com/claude-code) | Needs a paid Claude plan (Pro or higher) |
| Narrator voice | [Gemini text-to-speech](https://ai.google.dev/gemini-api/docs/speech-generation) | Free tier, with a daily limit |
| Animation and video | [Remotion](https://www.remotion.dev) | Free for individuals and teams of up to 3 ([licence](https://www.remotion.dev/docs/license)) |
| Word timing for captions | [whisper.cpp](https://github.com/ggerganov/whisper.cpp) | Free, open source |
| Music | Our own code, plus [ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5) | Free, open source |
| Story-writing helpers for Claude | [screenwriting-skills](https://github.com/jtydhr88/screenwriting-skills), [DirectorSKILL](https://github.com/wuwangzhang1216/DirectorSKILL) | Free |
| Posting | [Instagram API](https://developers.facebook.com/docs/instagram-platform/content-publishing/) | Free |

That's **zero extra cost**: every tool is free, and only Claude needs a plan. The full list of open-source projects
that helped us is in [Tools and repos that helped us](TOOLS_AND_REPOS.md).

---

## Chapter 2 — Setting up your computer

This takes most people less than an hour.

### What you need
- A computer:
  - **Mac:** we built and tested everything on an Apple Silicon Mac (M1 or newer).
  - **Windows 10 or 11:** every tool here supports Windows, but we haven't run our own setup on it **(not tested by
    us)**.
- About 15 GB of free disk space, and 8 GB of memory or more.
- An internet connection.
- A paid Claude plan, for Claude Code.
- A free Google account, for the Gemini voice.
- An Instagram professional (Business or Creator) account, only if you want to post automatically.

### Step 1: Install the basic software
Install each one from its official page. Each page has separate steps for Mac and Windows; follow the one for your
computer.

| Software | What it's for | Official install page |
|---|---|---|
| **Node.js** (version 20 or newer) | Runs Remotion | https://nodejs.org/en/download |
| **Python** (3.11 or newer) | Runs the sound and checking tools | https://www.python.org/downloads/ |
| **Git** | Downloads and tracks project files | https://git-scm.com/downloads |
| **Claude Code** | The AI assistant that runs everything | https://claude.com/claude-code |

**On a Mac**
- Open Terminal: press **Cmd + Space**, type *Terminal*, and press Return.
- If the Mac offers to install "command line developer tools", say yes.

**On Windows**
- Open **PowerShell** from the Start menu.
- In the Python installer, tick **"Add python.exe to PATH"**.
- Close and reopen PowerShell after each install, so it can find the new program.

**Check it worked.** Type each line and press Return. Each one should print a version number:

```bash
node --version
python3 --version      # on Windows: python --version
git --version
claude --version
```

### Step 2: Make a project folder and start Claude Code
1. Make a new, empty folder, for example `my-reels`.
2. Open a terminal in that folder:
   - **Mac:** in Terminal, type `cd ` (with a space), drag the folder onto the window, and press Return.
   - **Windows:** open the folder in File Explorer, click the address bar, type `powershell`, and press Enter.
3. Type `claude` and press Return. Claude Code starts and can now see that folder.
4. Paste in this guide and say: *"Help me set up a project like this, step by step. Explain each step simply, and
   ask before installing anything."*

### Step 3: Set up Remotion
Ask Claude Code: *"Create a Remotion project here for vertical 1080 × 1920 videos at 30 fps, and show me the preview."*
It runs Remotion's own starter (`npx create-video@latest`; see [Remotion's docs](https://www.remotion.dev/docs/)) and
opens a live preview in your browser. Remotion brings its own copy of FFmpeg (the tool that writes video files), so
you don't need to install FFmpeg yourself.

### Step 4: Add your Gemini key (keep it secret)
A *key* is a password that lets a program use an online service.
1. Go to [Google AI Studio](https://aistudio.google.com/apikey) and create a free API key.
2. Ask Claude Code to create a file named `.env` in your project and to add `.env` to `.gitignore`. That stops Git
   from ever uploading it.
3. Open `.env` yourself and add this line, with your own key:
   ```
   GEMINI_API_KEY=<your-key-here>
   ```
4. **Never** paste your key into a chat, a screenshot or a shared file.

If you'll post through the Instagram API later, the same file also holds your Instagram token and user ID.

### Step 5: Install whisper.cpp (for caption timing)
whisper.cpp listens to the narration on your own computer and works out when each word is spoken, so the captions can
light up in sync. Ask Claude Code: *"Install whisper.cpp with the base.en model using Remotion's
@remotion/install-whisper-cpp package."* That's how we installed ours.

### Step 6: Check everything works
Ask Claude Code: *"Make a 5-second test video with one line of text and a sound, render it, and tell me where the file
is."* If you can play that video, you're set up.

### A note for Windows users (not tested by us)
Scripts written on a Mac sometimes use Mac-only folder names: for example the Python location (`.venv/bin/python` on a
Mac, `.venv\Scripts\python.exe` on Windows), or Remotion's built-in FFmpeg folder, which differs per system. If
something fails on Windows, paste the error into Claude Code and ask: *"Make this work on Windows."*

---

## Chapter 3 — How the system is organised

You don't need all of this to make a Reel, but it helps to know the parts.

### The parts
| Part | What it does |
|---|---|
| **Story folder** | One per Reel. It holds the story plan, the shot plan and the review notes. |
| **Episode settings** | The file the computer reads for each Reel: voice settings, lines, shots and sound. Mostly generated. |
| **Scene engine** | The code that draws the places, the characters, their movements and the camera. |
| **Building blocks** | Reusable pieces: the character skeleton, faces, lighting, captions, transitions and cover designs. |
| **Tools** | Small programs that each do one job: voice, timing, sound, rendering and checks. |
| **Sound library** | Our sound effects and music, with a list of where each one came from. |
| **Results folder** | The finished video, cover, check reports and previews for each Reel. |
| **Skills** | Written instructions that teach Claude Code how we write stories and plan shots. |

### How the parts talk to each other
The tools never call each other directly. Each one reads files and writes new ones, and the next tool picks those up.
That makes every step easy to check and easy to redo.

```
 story plan ─► episode settings
                    │
        voice tool ─┴─► narration audio + line times
                              │
             timing tool ─────┴─► the time of every spoken word
                                        │
                         planner ───────┴─► master timing plan (every shot, caption and sound, by frame)
                            │                         │
               sound mixer ─┘                         └─► Remotion draws the picture
                    │                                          │
                    └─► finished sound ──► join picture + sound ◄┘ ──► video ──► checks ──► cover
```

**The most important idea: one timing plan.** A single master plan says which frame everything happens on. The picture
and the sound both read that same plan, so a door slam always lands on the same frame as its sound.

More detail: [How the system is built](ARCHITECTURE.md).

---

## Chapter 4 — Writing the story

### Where ideas come from
An idea starts as one line: *"Two friends eat at a highway dhaba at night, and it keeps them."* Claude grows that line
into a full story.

### How Claude writes it
We gave Claude a **skill**: a set of written instructions it follows (Chapter 10 explains skills). Ours works like a
writers' room:
1. **Three loglines** (one-sentence versions of the story), then pick the strongest.
2. **Genre beats:** the moments a horror story needs.
3. **The script:** short lines for the narrator, each with a voice note.
4. **A shot list:** what the camera shows on each line.
5. **A sound plan:** effects and music for each moment.

It builds on free, open-source writing skills: [screenwriting-skills](https://github.com/jtydhr88/screenwriting-skills)
(premise, genre, structure, scenes, dialogue) and [DirectorSKILL](https://github.com/wuwangzhang1216/DirectorSKILL)
(shots and camera).

### Our horror rules
- **Fiction, labelled as fiction.** Original stories and characters, no real people, no "true story" claims.
- **Length:** 25–30 seconds, 35 at most, which is about 55–65 spoken words.
- **The scariest image at frame 0,** to stop the scroll.
- **Context by about second 6.** The viewer must know *where* we are and *what the rule is* early on. A hook alone isn't
  a story.
- **Horror = something withheld + a safe place turning unsafe.** A rule is given, it gets broken, and it costs
  someone.
- **Escalate in steps.** Each moment is worse than the last.
- **A twist that changes the story.** In *Never Eat at That Dhaba*, the friends run to their car. In the mirror, they're
  still sitting at the table, smiling.
- **A "send it" ending.** The last line names one kind of friend: *"Send this to the friend who'll eat anywhere."*
- **The last frame echoes the first,** so the Reel loops smoothly.

### The story plan
Before any animation, every story gets a written plan with:
- **the basics:** premise, genre, emotion, place, main character, incident, escalation, climax, reveal and ending;
- **the context deadline:** what the viewer must know, and by which second;
- **beats:** one story moment every 3–5 seconds, each with its type (hook, context, escalation, reveal, ending) and
  what the viewer should feel;
- **the script:** the narrator's lines, each with a pause after it.

A small checking tool confirms the plan is complete. It flags a hook that isn't at second 0, context that comes too
late, and a predicted length that's too long.

**Build your own:** *"Create a story-plan template with those fields, and a script that checks a plan is complete and
predicts its spoken length."*

**A person approves the script before anything is produced.**

---

## Chapter 5 — From script to scenes

### Lines and shots
- A **line** is a sentence or two the narrator says.
- A **shot** is one continuous view. Each shot belongs to a line and can start part-way through it.

### Timing comes from the real voice
We never guess timings. The voice is recorded first (Chapter 7). whisper.cpp then measures when every word is spoken,
and the shot plan uses those measurements. "Cut to the mirror on the word *mirror*" is written as a lookup of that
word's time, so if the voice is re-recorded, every cut moves with it automatically.

### What each shot describes
- **its size:** wide, medium, close, or insert (a detail);
- **the line it belongs to,** with an optional offset in seconds;
- **a note** in plain words: start → main subject → action → reaction → camera → end;
- **the scene:** which place, the camera framings over time, the characters, what each one does and when, and their
  faces.

### Characters, actions and expressions
- **Actions** include sit, stand, walk, run, turn, reach, recoil, read, type, slump, drop, collapse, pray, shield,
  appear and vanish. Each one blends smoothly into the next.
- **Expressions** include neutral, happy, sad, worried, surprised, scared, tired, curious, vacant, horrified, grin and
  devil (a long, wrong smile). They change with a blink.
- **The threat** is a black, faceless figure, drawn big and clear, never cute.

### Catching mistakes before rendering
Every shot is checked against a strict list of what's allowed, called a **schema**. We use a library called
[Zod](https://zod.dev) for this. A typo or an out-of-range value is rejected, with every problem listed, before any
time is spent rendering.

A **planner** then turns everything into the master timing plan. It prints each shot's start and length, and checks
the total length (for example 26–36 seconds). It warns about anything odd, such as a cue that falls outside its shot.

**Build your own:** *"Write a planner that reads my script's measured word times and my shot list, and outputs one
timing plan in frames. Validate every shot with Zod first."*

---

## Chapter 6 — Making the animation

### How the picture is drawn
Everything is drawn as **SVG**, a way of describing pictures as shapes (circles, lines, curves) instead of pixels.
Shapes stay sharp at any zoom, and code can move them frame by frame. Remotion draws each frame in a hidden browser and
saves it into the video.

**Every frame depends only on its time.** Frame 412 always looks exactly the same: no true randomness, and no memory of
the frame before. Things that look random, like dust, flicker or a crowd, use a *seeded* random number, which gives the
same result every time. That makes renders repeatable and easy to fix.

### The scene engine
Our horror Reels use one kind of shot, a **scene**. A scene has:
- **A place (a "set"),** drawn in layers. We have about 14: a dhaba, a bedroom, a bathroom, a lift, a terrace, flats, a
  street, a church, a churchyard, a snowy village, a newsroom and more.
- **A camera** with named framings for each place (like *wide*, *table*, *mirror*), and moves between them. It can
  zoom, drift like a handheld camera, and shake on an impact.
- **Depth.** Each layer sits at a different distance, so a camera move shows *parallax*: near things move more than far
  things. That makes a flat drawing feel deep.
- **Characters** built on one shared **rig**, a skeleton of joints (head, arms, legs), dressed in different costumes.
  Arms can reach for a point by themselves.
- **Effects:** fog, darkness, flickering lights, glare, and fades toward black.

Our character rig started from the open-source [what-if-animation](https://github.com/kelano86/what-if-animation)
project (MIT licence), which we adapted for vertical video.

### Transitions
Our horror Reels mostly use straight **cuts**, which feel tense and abrupt. The engine also has **fade**, **wipe**,
**zoom** and **whip** (a fast swish with motion blur). Remotion's own
[transitions](https://www.remotion.dev/docs/transitions) and
[motion blur](https://www.remotion.dev/docs/motion-blur) packages are free to use.

### A new place
A new place is a one-off job for Claude Code, roughly 200–300 lines of code. Ask: *"Make a new set: a hospital
corridor at night, in layers for parallax, with camera framings called wide, door and bed."*

### Previews before the full render
- **The live preview** in your browser (Remotion Studio): scrub through the video frame by frame.
- **Stills:** single frames saved as pictures, for a quick look.
- **The animatic:** a low-quality moving preview with the sound, at about a tenth of the cost of a full render.

**A person watches the animatic and approves it** before the final render.

---

## Chapter 7 — Voice and sound

For everything about voices (every engine we've tried, the voices we use, and how to set them up for free), see the
[Voice guide](VOICE_GUIDE.md). In short:

### The narrator
- **Our horror narrator is "Kore",** a stock voice from Gemini text-to-speech, speaking natural Indian English.
- We describe the speaker in plain English (*"a young Indian woman in her twenties, telling a friend what happened"*),
  and add a short delivery note to each line (*"a tense whisper; a beat before 'they smiled'"*).
- The whole script goes in **one request**, so the voice stays consistent and the free daily allowance lasts.
- Each result is saved (*cached*), so running the same script again costs nothing.
- We never copy (clone) a real person's voice.

### Lining up voice and picture
whisper.cpp transcribes the narration on your own computer. Its words are matched against the **script's** words, so
the captions always show your spelling; whisper only supplies the times.

A tip from experience: a video often starts with a short silence before the narrator speaks (the *lead-in*). Anything
timed to a word in the first shot must add that silence, or it happens too early.

### Sound effects and music
- **Sound effects are made by code.** Small programs generate footsteps, creaks, impacts, drones, a distant cry and
  more from maths. We own them outright, and the library holds over 100.
- **Music:** most of our music beds are also made by code. One horror theme, a slow dread bed, was made with the
  open-source music model **[ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5)** on our own computer, and it's
  reused across several horror Reels.
- Each effect is pinned to a moment (a word, a shot or an action), never to a hand-typed frame number.

### The final mix
The mixer:
- places each effect so its hit lands on its frame;
- lowers the background under the voice (this is called *ducking*);
- sets the loudness to **−14 LUFS**, a standard level for social media;
- keeps peaks under **−1 dB**, so nothing distorts on phone speakers.

**Build your own:** *"Write a Python mixer that places sound effects at given frames, ducks the background under the
voice, and masters to −14 LUFS with true peaks under −1 dB, using pyloudnorm."*

---

## Chapter 8 — Rendering the video

*Rendering* means turning the code into a real video file.

### How we do it
One command runs every step in order: **voice → word timing → plan → sound mix → picture → join → checks → cover**.
It's smart about repeats: each step keeps a fingerprint of its inputs, and if nothing changed, the step is skipped. So
changing one sound effect re-mixes the sound but doesn't re-record the voice or redraw the picture.

A careful version of the runner also refuses to start when the computer is short of memory or disk space, and cleans
up every background process when it finishes.

### Why the sound is joined separately
Remotion draws the picture without sound, and then the finished mix is joined in. When we let Remotion add the sound
itself, it came out about 43 thousandths of a second late. Joining it separately measured exactly zero.

### What you get
- the video: MP4, H.264, 1080 × 1920, 30 fps, AAC sound;
- a cover image, plus a preview of how it looks cropped on the profile grid;
- a check report and a contact sheet of frames.

### How long it takes
On our Mac, a scene-heavy horror Reel takes about 4.5 seconds of rendering per second of video, and up to about 9.5
with heavy fog. Close other apps while rendering.

**Build your own:** *"Make one command that runs all my steps in order, skips any step whose inputs haven't changed,
and renders the picture silently before joining the sound with Remotion's built-in FFmpeg."*

---

## Chapter 9 — Quality checks

A video that plays isn't the same as a video that works, so we check both.

### 15 automatic technical checks
After every render, a checking tool confirms:
- the size, frame rate, video format, container and frame count;
- that the length is within limits;
- one AAC sound track;
- loudness (−14 LUFS ±1) and peaks (≤ −1 dB);
- that the sound in the video matches the mix exactly;
- sound in every second;
- no black frames, no sudden glitches away from cuts, no frozen stretches and no duplicate frames.

### Creative checks: does the story work?
Before the final render, a reviewer scores the **story**, the **voice**, the **animation** and the **sound** from 1
to 5:
- Any score below 4 needs a decision: fix it, or accept it with a reason.
- Automatic warnings must be answered honestly: speech too fast, words the transcriber couldn't hear, shots shorter
  than 2 seconds, shots where only the camera moves, not enough quiet.
- Until the review passes, the final render won't start.

### Rules we never break
- **Never loosen a check after it fails.** Fix the cause instead. Moves that are meant to be fast are declared before
  the render, and then checked by eye.
- **At most two rounds of fixes** before the final render: name the problem and its cause, make the smallest fix,
  redo only the affected steps, and look again.
- **A person watches the final video.** No check can tell whether it's scary or whether the voice sounds right.

Common problems and fixes: [Troubleshooting](TROUBLESHOOTING.md).

---

## Chapter 10 — Working with Claude Code

### What Claude Code is
Claude Code is an AI assistant that works **inside a folder on your computer**. It can read files, write code, run
commands and look at the results, including pictures such as frames from your video. You talk to it in plain English.
Start it by opening a terminal in your project folder and typing `claude`.

### Give it house rules
Claude Code reads a file called `CLAUDE.md` in your project folder at the start of every session. Put your standing
rules there, for example:
- "No paid services without asking me."
- "Never print the keys in .env."
- "Never post anything. I approve every post."
- "Run the checks after every render."

### Teach it your craft with skills
A *skill* is a folder of written instructions (a `SKILL.md` file) inside your project's `.claude/skills/` folder.
Claude uses it whenever a task fits. Our writers'-room skill teaches the story method from Chapter 4. The free skills
we built on are listed in [Tools and repos that helped us](TOOLS_AND_REPOS.md).

### Prompts that work
**A new story:**
> Idea: "A girl hears her mother call her from the kitchen, but her mother texted that she's working late." Give me
> three loglines, pick one, and write a 25–30 second script with a voice note per line. Don't produce anything until I
> approve the script.

**The shots:**
> The script is approved. Plan the shots in the bedroom set. Put the creepiest image at frame 0, and time each cut to
> the measured words.

**Fixing a problem:**
> The checks found a glitch jump at frames 410–415. Find the cause and fix the animation. Don't loosen the check.

**A review:**
> Save stills at frames 0, 150, 300 and 600, and look at them. Do the captions hide anything? Is the threat readable on
> a phone?

### Reviewing its work
- **Look at the pictures.** Ask for stills or the animatic, and watch them yourself.
- **Listen to the voice.** Claude can measure speed and loudness, but only you can judge whether it sounds right.
- **Ask for proof:** "Show me the check report" beats "it's done".
- **Back up** before big changes; ask Claude to make the backup.

### Watch out for
- Claude can be confidently wrong about facts like prices or limits. Ask it to check the official page.
- Keep keys out of the chat. Claude reads them from `.env`.
- You're the approver: Claude prepares, you decide.

---

## Chapter 11 — A full walkthrough, from idea to finished Reel

This follows our real process. *Never Eat at That Dhaba* was made exactly this way. Timings vary by computer.

| # | Step | You do | Claude and the tools do | You get |
|---|---|---|---|---|
| 1 | Idea | Write one line | | the idea |
| 2 | Script | Read and approve it | Write three loglines, the script with voice notes, and the story plan; check the plan | an approved script |
| 3 | Voice | Listen | Voice the script in one request | the narration |
| 4 | Timing | | whisper.cpp measures every word | word times |
| 5 | Shots | Read the shot list | Write the shots, timed to the words; plan every frame | the timing plan |
| 6 | Preview | Watch the animatic | Make stills and a rough moving preview | the animatic |
| 7 | Review | Agree the scores | Score story, voice, animation and sound | a pass |
| 8 | Render | | Mix the sound, draw the picture, join them, run the checks, make the cover | the video and cover |
| 9 | Final look | Watch it on a phone | | your approval |
| 10 | Post | Approve the exact post | Publish at the chosen time | it's live |

### Posting: how ours works
Posting runs in a separate Claude session, and only for items the owner has approved:
- An approval is tied to a fingerprint of the exact video, caption and time. Change anything and it no longer counts.
- At the posting time, the video is shared for a few minutes at a temporary web link (we use a free Cloudflare quick
  tunnel), so Instagram can fetch it. Then the link closes.
- Instagram's [content publishing guide](https://developers.facebook.com/docs/instagram-platform/content-publishing/)
  describes the steps: create a Reel container from a video link, wait until it's processed, then publish.

We never use passwords, unofficial Instagram tools or bought engagement.

**Sending guides by DM:** when viewers comment a keyword, Meta Business Suite's built-in automation sends them a
private message with a link. See the [Comment-to-DM guide](COMMENT_TO_DM_GUIDE.md).

---

## Chapter 12 — Ideas for the future

These are **recommendations**, not things we do today.

1. **A richer drawing style:** shaded characters with more detailed faces, for scarier close-ups.
2. **More transitions in horror Reels,** using Remotion's transitions package.
3. **Two voices in one Reel:** Gemini can voice a two-person conversation in one request, which suits dialogue scenes.
4. **Music on demand:** a fresh ACE-Step score for every Reel, generated as part of the one-command run.
5. **Windows support:** detect the system automatically instead of using Mac folder names.
6. **A shared kit of doors, windows and furniture,** to make new places faster.
7. **A one-step setup script** that installs everything and checks the `.env` file.
8. **More automatic creative checks:** whether the threat is visible in frame 0, or whether captions cover a face.
