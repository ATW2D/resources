# One setup, every Reel: the step-by-step guide

This is how @ATW_2D makes its Reels. You set it up once. After that, every Reel goes through the same five steps:
Claude writes it, Gemini voices it, Remotion animates and edits it, open-source AI adds music and captions, and the Instagram API posts it.

**What it costs:** zero extra. Every tool below is free; only Claude needs a plan.
- Claude: Claude Code comes with a paid Claude plan (Pro and up): https://claude.com/pricing
- Gemini TTS: free tier, with a daily request limit. That's plenty for a Reel a day if you keep each script to one request.
- Remotion: free for individuals and teams of up to 3.
- ACE-Step, whisper.cpp: free and open source.
- Instagram Graph API: free.

**What you need:** a Mac or PC with Node.js 20+ and Python 3.11+, a Claude subscription with Claude Code, a free Google AI Studio account, and an Instagram professional account.

---

## Step 0: Install Claude Code (5 min)
Claude is the orchestrator: it writes the scripts and the code and runs every other step for you.
1. Install Claude Code: https://claude.com/claude-code
2. Make a project folder (for example `reels-studio/`) and open Claude Code in it.
3. From here on, you can ask Claude to do each step below. Paste in this guide and say "set this up with me, step by step".

## Step 1: Script (Claude): no setup
Ask Claude for a 30–35 s script: a hook line, 6–8 short lines, and one clear ask at the end.
Optional, free: screenwriting and directing skills for Claude:
- https://github.com/jtydhr88/screenwriting-skills
- https://github.com/wuwangzhang1216/DirectorSKILL

## Step 2: Voice (Gemini TTS) (5 min)
1. Get a free API key at Google AI Studio and keep it in a `.env` file. Never paste it into a chat or commit it.
2. Ask Claude for a small script that sends your lines to Gemini text-to-speech and saves a WAV file. Docs: https://ai.google.dev/gemini-api/docs/speech-generation
3. Try 3–4 of the stock voices on the same script and keep the clearest one. Our horror narrator is "Kore"; our behind-the-scenes Reel uses "Gacrux".
   Delivery notes in plain English, like "brisk and confident", steer the read.

## Step 3: Animation and editing (Remotion) (15 min)
1. Ask Claude to scaffold a Remotion project: `npx create-video@latest`. Docs: https://www.remotion.dev
2. Each Reel is a React composition at 1080 x 1920 and 30 fps. Claude writes the scenes, the camera moves and the transitions, and lines them up with the voice.
3. Render with `npx remotion render`.
Licence: Remotion is free for individuals and teams of up to 3. Companies need a licence: https://www.remotion.dev/docs/license

## Step 4: Music and captions (10 min)
- **Music:** ACE-Step 1.5 is an open-source music model under the MIT licence. https://github.com/ace-step/ACE-Step-1.5
  Ask Claude to install it and generate a 30–40 s bed for your mood. A royalty-free track also works.
- **Captions:** whisper.cpp runs speech-to-text on your own machine. https://github.com/ggerganov/whisper.cpp
  It gives every word a timestamp, so the captions highlight in sync with the voice.

## Step 5: Posting (Instagram Graph API) (15–20 min)
1. Switch your Instagram account to a professional (Business or Creator) account.
2. Create an app at https://developers.facebook.com, add the Instagram API, and generate an access token. Keep it in `.env` only.
3. Use the content-publishing endpoints: create a Reel container from a public `video_url`, wait until it finishes processing, then publish. Docs: https://developers.facebook.com/docs/instagram-platform/content-publishing/
4. Ask Claude for a small scheduler that posts only the Reels you have approved, at the time you pick.

---

## Your first Reel, end to end
1. Give Claude a one-line idea and ask for a script.
2. Approve the script.
3. Ask Claude to voice it, animate it, add the music and captions, and render it.
4. Watch it. Ask for changes.
5. Approve it, and the scheduler posts it.

**House rules that keep this honest:** you approve every script and every post, voices are stock (never clone a real person's voice), and you don't buy engagement.

Follow @ATW_2D for the next one.
