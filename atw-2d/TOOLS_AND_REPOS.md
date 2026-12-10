# Tools and repos that helped us

These are the open-source projects and free tools we actually used to build @ATW_2D's Reels, what each one did for us,
and its licence. Our own code stays private; these are the building blocks anyone can use.

Always check a project's licence before you use it, and keep its notice if you copy any of its code.

## The core

| Tool | What it did for us | Licence |
|---|---|---|
| [Claude Code](https://claude.com/claude-code) | The orchestrator: wrote the scripts and all the code, ran every tool, checked the results | Paid Claude plan |
| [Remotion](https://github.com/remotion-dev/remotion) | Turns React code into video. It draws every frame and ships its own FFmpeg | [Remotion License](https://www.remotion.dev/docs/license): free for individuals and teams of up to 3 |
| [React](https://github.com/facebook/react) | The way we describe each frame as shapes | MIT |
| [Zod](https://github.com/colinhacks/zod) | Checks every shot description for mistakes before rendering | MIT |

### Remotion add-ons we used
| Package | Use |
|---|---|
| `@remotion/transitions` | Ready-made transitions between shots |
| `@remotion/motion-blur` | Motion blur on fast moves |
| `@remotion/light-leaks` | Light-leak effects |
| `@remotion/captions` | Caption helpers |
| `@remotion/install-whisper-cpp` | Installs and runs whisper.cpp |
| `@remotion/zod-types` | Zod types made for Remotion |
| `@remotion/google-fonts` | Loads free fonts |

## Animation

| Repo | What it did for us | Licence |
|---|---|---|
| [kelano86/what-if-animation](https://github.com/kelano86/what-if-animation) | The starting point for our character skeleton, walk cycle, face technique, lighting and storyboard tools. We adapted it for vertical video. | MIT |
| [remotion-dev/skills](https://github.com/remotion-dev/skills) | Remotion's official best-practice notes for AI agents (transitions, captions, timing). We read them as a reference. | See repo |
| [remotion-dev/template-tiktok](https://github.com/remotion-dev/template-tiktok) | A reference for word-by-word captions with whisper.cpp | See repo |
| [lucide-icons/lucide](https://github.com/lucide-icons/lucide) | Simple prop icons | ISC |
| [game-icons.net](https://game-icons.net) | A few prop silhouettes, such as a candle, a key and a hooded figure | CC BY 3.0 (credit required) |

## Story and directing (skills for Claude)

| Repo | What it did for us | Licence |
|---|---|---|
| [jtydhr88/screenwriting-skills](https://github.com/jtydhr88/screenwriting-skills) | Premise, genre, story structure, scene craft and dialogue | MIT |
| [wuwangzhang1216/DirectorSKILL](https://github.com/wuwangzhang1216/DirectorSKILL) | Shot lists, camera moves and blocking | MIT |

We wrote our own "writers' room" skill on top of these. It turns a one-line idea into a script, a shot list and a
sound plan.

## Voice

| Tool | What it did for us | Licence |
|---|---|---|
| [Gemini text-to-speech](https://ai.google.dev/gemini-api/docs/speech-generation) | Our current narrator voices, directed in plain English | Google API terms; free tier |
| [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M), run with [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx) | Our first voice engine, running on our own computer | Apache-2.0 (weights), MIT (runtime) |
| [resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox) | A more expressive voice engine on our own computer, used for earlier horror Reels | MIT |
| [Piper](https://github.com/rhasspy/piper) voices | We downloaded six voices to compare. We didn't use them, partly because several voice licences don't allow commercial use | Varies by voice |
| [DanielSWolf/rhubarb-lip-sync](https://github.com/DanielSWolf/rhubarb-lip-sync) | Mouth shapes matched to speech, for a talking narrator character | MIT |

More on voices: [Voice guide](VOICE_GUIDE.md).

## Timing, sound and music

| Tool | What it did for us | Licence |
|---|---|---|
| [ggerganov/whisper.cpp](https://github.com/ggerganov/whisper.cpp) | Hears when each word is spoken, so captions and cuts land on time. Runs on our own computer. | MIT |
| [ace-step/ACE-Step-1.5](https://github.com/ace-step/ACE-Step-1.5) | Open-source music model. It made our slow horror dread theme, on our own computer. | MIT |
| [csteinmetz1/pyloudnorm](https://github.com/csteinmetz1/pyloudnorm) | Measures loudness, so every Reel is mastered to −14 LUFS | MIT |
| [NumPy](https://numpy.org) and [SciPy](https://scipy.org) | Generate our sound effects from maths | BSD |

## Posting

| Tool | What it did for us | Licence |
|---|---|---|
| [Instagram API, content publishing](https://developers.facebook.com/docs/instagram-platform/content-publishing/) | Posts approved Reels at their scheduled time | Free (Meta's terms) |
| [cloudflare/cloudflared](https://github.com/cloudflare/cloudflared) | A temporary link, so Instagram can fetch the video file at posting time | Apache-2.0 |

## What we looked at but didn't use
Before building, we reviewed 33 open-source projects. Some we left out for licence reasons, for example models whose
weights don't allow commercial use. Others duplicated what we already had, or were no longer maintained. Our rule of
thumb: **check the licence, check that the project is still active, and read the code before installing anything.**
