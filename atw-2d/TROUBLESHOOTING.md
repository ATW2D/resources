# Troubleshooting

These are problems we hit while making our Reels, and how we fixed them. If you're stuck, paste the error into Claude
Code and ask: *"What does this mean, and what's the smallest fix?"*

## Setup

| Problem | Likely cause | Fix |
|---|---|---|
| `command not found: node` (or `claude`, `git`) | The program isn't installed, or the terminal hasn't picked it up yet | Install it from its official page (Guide, Chapter 2), then close and reopen the terminal |
| `python3: command not found` on Windows | Windows calls it `python` | Use `python`, or reinstall Python with "Add python.exe to PATH" ticked |
| `npm install` fails part-way | Network trouble, or an old Node version | Check that `node --version` shows 20 or newer, then try again |
| A script can't find FFmpeg or Python on Windows | It was written with Mac folder names | Ask Claude Code: *"Make this work on Windows"* **(not tested by us)** |
| whisper.cpp model not found | whisper.cpp or its model isn't installed | Ask Claude Code to install it with the `base.en` model through `@remotion/install-whisper-cpp` |

## Voice

| Problem | Likely cause | Fix |
|---|---|---|
| Error 429 or "RESOURCE_EXHAUSTED" from Gemini | You've used the free daily allowance for that model | Wait until the next day, or try another text-to-speech model your key can use. Cache every result, so re-runs are free. |
| Error 400 or 403 from Gemini | The key is missing or wrong | Check the `GEMINI_API_KEY=` line in `.env`. Don't paste the key anywhere else. |
| A word is mispronounced | The voice misreads unusual words or names | Give the voice a phonetic spelling for that line, while the captions keep the real spelling. Or try another stock voice. Check it with a whisper transcript. |
| The voice sounds rushed | Too many words for the length | Cut words. Don't shorten the pauses or speed up the voice. For horror, aim for about 55–65 words. |
| Changing one line re-records the whole script | The whole script goes in one request | Re-voice just that line in its own request, with the same voice and description |

## Timing and sync

| Problem | Likely cause | Fix |
|---|---|---|
| Things in the first shot happen a moment early | The video starts with a silent lead-in, but the word times don't include it | Add the lead-in to word-based times in the first shot |
| A cue lands on the wrong word | The word appears more than once | Point to its occurrence: the 2nd "the", the 3rd "three" |
| The planner warns a cue is outside its shot | The cue time falls after the shot ends | Move the cue or the shot. Read every warning. |
| Some words "kept on estimates" | Whisper didn't hear a few words clearly | Usually fine. If a cut depends on one of those words, anchor it to a nearby word that was heard. |

## Animation

| Problem | Likely cause | Fix |
|---|---|---|
| "Unrecognized key" or "Invalid option" | A typo, or a setting that doesn't exist | Fix the spelling or use a listed value. The schema lists every problem and where it is. |
| Captions cover a face or an important object | The art sits in the caption area near the bottom-middle | Move the camera framing or the character up. Check stills before rendering. |
| A shot is shorter than 2 seconds and gets flagged | The cut comes too soon | Re-time it. If it's meant to be short, accept it in the review and give a reason. |
| A shot is flagged as camera-only | Nothing moves except the camera | Give a character or the place an action, such as a turn, a flicker or fog |
| Rendering is very slow | Heavy blur, fog or big zooms | Expect about 4.5 seconds of rendering per second of video, and up to about 9.5 with fog. Close other apps. |

## Quality checks

| Failing check | What it means | Fix |
|---|---|---|
| Duration | The video is too long or too short | Cut words, pauses or the tail. Don't change the limit. |
| Loudness or true peak | Too quiet, too loud, or clipping | Re-run the mixer and read its report |
| Audio sync | The video's sound doesn't match the mix | Redo the join step |
| Black frames | Frames are almost completely black | Don't fade too far; we keep darkness at 75% or less |
| Glitch jumps | A sudden jump in the picture away from a cut | Fix the animation. Declare moves that are meant to be fast **before** rendering. |
| Frozen or duplicate frames | Nothing on screen moves for a while | Add small constant motion: breathing, camera drift, flicker |
| The final render won't start | The creative review is missing or failing | Finish the review: every score, a decision for each score under 4, and an honest note for each warning |

**Golden rule:** never loosen a check to make a failure pass. Find and fix the cause.

## Housekeeping

| Problem | Fix |
|---|---|
| The computer slows down after a render | Make sure no leftover Python or Chrome processes are still running |
| Running out of disk space | Delete old previews and test renders. Keep the final videos. |
