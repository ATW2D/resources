# ATW 2D: how we make animated horror Reels with Claude Code

@ATW_2D is an Instagram page of short, animated, narrated horror and thriller stories. Nothing is filmed and no AI image
or video generator is used: every frame is drawn by code. Claude Code writes the stories and the code and runs every
step, and a person approves the script, the preview and the final video.

**It's a one-time setup.** After that, every Reel follows the same steps. And it costs nothing extra: every tool is
free, and only Claude needs a plan.

## Start here

| If you want to… | Read |
|---|---|
| Get set up fast: the 5 steps on one page | [Quick-start setup guide](SETUP_GUIDE.md) |
| Understand the whole process, step by step (plain English, Mac and Windows) | [Production Guide](ATW2D_Horror_Thriller_Production_Guide.md) |
| See how the system is built (for technical readers) | [How it's built](ARCHITECTURE.md) |
| Fix an error | [Troubleshooting](TROUBLESHOOTING.md) |
| Give your Reels an AI voice, for free | [Voice guide](VOICE_GUIDE.md) |
| See the open-source tools and repos we used | [Tools and repos that helped us](TOOLS_AND_REPOS.md) |
| Send your guides automatically when people comment a keyword | [Comment-to-DM guide](COMMENT_TO_DM_GUIDE.md) |

## The process in one picture

```
 Idea ─► Script ─► Voice ─► Word timing ─► Shots ─► Preview ─► Review ─► Render ─► Checks ─► Cover ─► Approval ─► Post
         Claude    Gemini    whisper.cpp    Claude   Remotion            Remotion   Python    Remotion   (you)
```

## What's in the Production Guide

1. **Introduction:** what ATW 2D is, the horror format, how the project started, and the tools and their costs
2. **Setting up your computer:** Mac and Windows, with checks to confirm it worked
3. **How the project is organised:** folders, files, and how the parts connect
4. **Writing the story:** our horror rules and the story plan
5. **From script to scenes:** shots, timing from the real voice, characters and validation
6. **Making the animation:** the scene engine, sets, camera, transitions and previews
7. **Voice and sound:** Gemini text-to-speech, caption timing, sound effects, music and the mix
8. **Rendering the video:** one command, the outputs, and what to expect
9. **Quality checks:** 15 automatic checks, plus a creative review
10. **Working with Claude Code:** house rules, skills, and prompts that work
11. **A full walkthrough:** from an idea to a finished Reel
12. **Ideas for the future** (recommendations, not current features)

## The tools we use

| Tool | Job | Link |
|---|---|---|
| Claude Code | Writes, codes, runs and checks everything | https://claude.com/claude-code |
| Gemini text-to-speech | Narrator voice | https://ai.google.dev/gemini-api/docs/speech-generation |
| Remotion | Animation and video | https://www.remotion.dev |
| whisper.cpp | Word timing for captions | https://github.com/ggerganov/whisper.cpp |
| ACE-Step 1.5 | Open-source music | https://github.com/ace-step/ACE-Step-1.5 |
| screenwriting-skills | Story craft for Claude | https://github.com/jtydhr88/screenwriting-skills |
| DirectorSKILL | Shot and camera craft for Claude | https://github.com/wuwangzhang1216/DirectorSKILL |
| what-if-animation | Character rig we adapted (MIT) | https://github.com/kelano86/what-if-animation |
| Instagram API | Posting | https://developers.facebook.com/docs/instagram-platform/content-publishing/ |

## House rules
- Fiction is labelled as fiction. Original stories and characters only.
- Stock voices only. We never clone anyone's voice.
- A person approves every script and every post.
- No passwords, no unofficial Instagram tools, no bought engagement.
- Keys stay in a private `.env` file and are never shared.

## A note on accuracy
Our own code is private. These guides explain the method, and how to ask Claude Code to build each part for you.
Everything we describe was checked against our real setup. Where something hasn't been tested by us (for example,
running on Windows), we say so. Tool prices and free limits change, so check the official pages.
