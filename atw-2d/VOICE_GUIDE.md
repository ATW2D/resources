# Voice guide: AI narration for your Reels, completely free

Want an AI voice for your Reels? This guide covers every voice tool we've used at @ATW_2D, which voices we use, and how
to set each one up for free. It's written in plain English, with separate steps for Mac and Windows.

**What you need for every option:** a computer, the free tools from the
[Production Guide, Chapter 2](ATW2D_Horror_Thriller_Production_Guide.md#chapter-2--setting-up-your-computer) (Node.js,
Python and Claude Code), and a script to read.

---

## The short version

| Tool | Runs on | Cost | Our verdict |
|---|---|---|---|
| **Gemini text-to-speech** | Google's servers (needs internet) | Free tier, daily limit | **What we use now.** It takes direction in plain English. |
| **Kokoro** | Your own computer | Free, open source | Our first voice. Fast and clean, but less dramatic. |
| **Chatterbox** | Your own computer | Free, open source | More expressive. Heavier on memory. |
| **Piper** | Your own computer | Free, but licences vary per voice | We compared six voices and didn't use them. |
| **Your own recording** | Your phone or a microphone | Free | We tested our own voice too. |

## The voices we've used

| Voice | Tool | Where we used it |
|---|---|---|
| **Kore** | Gemini | Our horror narrator: natural, neutral Indian English |
| **Gacrux** | Gemini | Our behind-the-scenes Reel. It was the clearest of five we compared. |
| Pulcherrima, Sulafat, Laomedeia | Gemini | Auditioned for the behind-the-scenes Reel |
| **Heart** (`af_heart`) | Kokoro | Our first history Reels |
| **George** | Chatterbox | Earlier Reels: a synthetic British male voice made from a Kokoro voice |
| **Our own voice** | Recorded on a phone | A test Reel |

Every AI voice we use is a ready-made **stock voice**. We never copy (clone) a real person's voice.

---

## Option 1: Gemini text-to-speech (what we use now)

**Why we like it:** you direct it the way you'd direct an actor. You describe who is speaking and how, and add a short
note to each line. For example:
- **Speaker:** *"A young Indian woman in her twenties, telling a friend what happened on a night drive, close to the
  microphone."*
- **One line's note:** *"A tense whisper; a beat before 'they smiled'."*

**Voices:** Gemini has 30 prebuilt voices, and it can voice a conversation between two speakers in one request (see
[Google's speech docs](https://ai.google.dev/gemini-api/docs/speech-generation)).

### Set it up (about 10 minutes)
1. Go to [Google AI Studio](https://aistudio.google.com/apikey), sign in with a Google account, and create a free API
   key.
2. In your project folder, make a file called `.env` containing `GEMINI_API_KEY=<your-key-here>`, and make sure `.env`
   is listed in `.gitignore`. Never paste the key into a chat or a shared file.
3. Start Claude Code in the folder (type `claude`) and ask:
   > Write a script that sends my whole script to Gemini text-to-speech in one request, with a speaker description, a
   > style note per line, and the voice Kore. Save a WAV file, and cache the result so the same script is never
   > requested twice. Read the key from .env and never print it.
4. Run it, then listen.

**Mac and Windows:** the steps are the same. The only difference is how you open the terminal: Terminal on a Mac,
PowerShell on Windows.

### Our tips
- **Send the whole script in one request.** The voice stays consistent from line to line, and your free daily limit
  lasts longer. (When we started, the free tier allowed about 10 requests per model per day. Check the current limits
  on [Google's rate-limits page](https://ai.google.dev/gemini-api/docs/rate-limits).)
- **Cache every result.** Re-running the same script should cost nothing.
- **Pick a voice by comparing.** Read the same script with 3–5 voices and listen to them side by side. We also run each
  take through [whisper.cpp](https://github.com/ggerganov/whisper.cpp): if the transcript gets the tricky words right,
  the voice is clear.
- **Changing one line?** Re-voice just that line in its own request, with the same voice and description, so you keep
  the takes you've already approved.
- **Too fast?** Cut words. Don't speed up the voice or shorten the pauses.

---

## Option 2: Kokoro (free, runs on your computer)

Kokoro is a small open-source voice model ([Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M), Apache-2.0). It
runs on an ordinary computer with no internet and no key. It comes with 54 voices, including some Hindi ones.

**Set it up:** ask Claude Code:
> Set up Kokoro with the kokoro-onnx package (https://github.com/thewh1teagle/kokoro-onnx). Download the v1.0 model
> and voice files from its releases page, and write a script that reads my lines with the voice af_heart and saves a
> WAV file.

**Good for:** clean, steady narration, such as explainers and history. **Less good for:** acting, like fear or
whispering.

## Option 3: Chatterbox (free, more expressive, runs on your computer)

[Chatterbox](https://github.com/resemble-ai/chatterbox) by Resemble AI (MIT) can sound more emotional. You control how
dramatic it is with a single number. It copies the *style* of a short reference clip. We only ever give it **synthetic**
reference clips, made with Kokoro voices, never a recording of a real person.

**Set it up:** ask Claude Code:
> Install chatterbox-tts in its own Python environment. Make a 12-second reference clip with the Kokoro voice
> bm_george, and write a script that reads my lines with that reference and a fixed seed, so results repeat.

**Heads-up:** it needs much more memory than Kokoro. We saw about 3.5 GB in use. Close other apps.

## Option 4: Piper (free, check each voice's licence)

[Piper](https://github.com/rhasspy/piper) is a fast voice engine with many voices. **Each voice has its own licence,
and several don't allow commercial use.** That's why we compared six and didn't use them. If you try Piper, read each
voice's model card first.

## Option 5: Record yourself

A human voice can be the most natural of all. We built a small tool for it:
1. Record the whole script on your phone, a few takes of each line.
2. Note the start and end times of the best take of each line.
3. The tool cuts those takes, cleans up background noise, trims the silences, and lines them up with the planned
   pauses, so the rest of the system (captions, timing, sound) works just like it does with an AI voice.

Ask Claude Code: *"Write a script that takes my phone recording and a list of start and end times for each line, cuts
and denoises each take, and joins them with my planned pauses into one WAV file."*

---

## After the voice: captions in sync
Whichever voice you choose, [whisper.cpp](https://github.com/ggerganov/whisper.cpp) can measure when each word is
spoken, on your own computer. Match its words to your script's words, so the captions keep your spelling and whisper
only supplies the timing. See the
[Production Guide, Chapter 7](ATW2D_Horror_Thriller_Production_Guide.md#chapter-7--voice-and-sound).

## House rules we follow
- Stock or synthetic voices only, or your own voice. **Never clone a real person's voice.**
- Keep keys in `.env`, out of chats and screenshots.
- Check each voice's licence before using it commercially.
