# How the ATW 2D system is built

This is the technical view, for readers who want to build something similar. Our code is private, so this page
describes the design and the reasons behind it, not our files. For the plain-English version, read the
[Production Guide](ATW2D_Horror_Thriller_Production_Guide.md).

## 1. Design principles

| Principle | What it means | Why |
|---|---|---|
| **Files between steps** | Every tool reads files and writes files. No tool calls another directly. | Each step can be inspected, cached and re-run on its own. |
| **One timing source** | A single timing plan holds every shot, caption chunk, cue and sound event, in frames. | The picture and the sound read the same frames, so they can't drift apart. |
| **Deterministic frames** | A shot is a pure function of its frame number: no true randomness, no clock time, no stored state. Randomness is seeded. | The same frame always renders the same, so renders are repeatable and fixes are testable. |
| **Validate before rendering** | Shot descriptions are checked against Zod schemas before any frame is drawn. | Errors are cheap to catch early and expensive after a long render. |
| **Measured, not guessed** | Timing comes from the measured voice (whisper.cpp word times). | Re-voicing re-times the whole Reel automatically. |
| **Human gates** | A person approves the script, the animatic and the final video, and every post. | The AI prepares; a person decides. |

## 2. The pipeline

```
 story plan (spec, beats, script) ── completeness check
          │
 episode settings (voice, lines + delivery notes, shots, sounds, length limits, cover)
          │
 ┌────────┴────────────── one incremental runner ─────────────────────────────────────┐
 │ voice    Gemini TTS, one request per script, cached       → narration + line times │
 │ align    whisper.cpp, matched to the script's own words   → per-word times         │
 │ plan     anchors resolved to frames                       → the timing plan        │
 │ mix      SFX + beds + ducking + mastering (−14 LUFS)      → the finished mix        │
 │ picture  Remotion renders frames, silent                  (waits for the review)   │
 │ mux      bundled FFmpeg joins the picture and the mix     → MP4 (H.264 + AAC)      │
 │ qa       15 technical checks                              → report + contact sheet │
 │ cover    a chosen frame + a 2–3 line headline             → cover + grid preview   │
 └────────────────────────────────────────────────────────────────────────────────────┘
```

### Incremental runs
- Each stage keeps an **input fingerprint**: a SHA-256 hash over the settings it uses, the content of upstream
  outputs, its own code and the tool versions.
- A stage is skipped when its fingerprint matches and its outputs still exist unchanged. An upstream re-run that
  produces identical bytes doesn't trigger the stages after it.
- Progress is written to a manifest after each stage. A stage is marked "running" before it starts, so an interrupted
  run is never mistaken for a finished one.
- When the creative review is required, the review file is part of the picture stage's fingerprint, and that stage
  refuses to run until the review passes.

### Resource-aware runner (our machine)
A wrapper runs one job at a time under a lock. Before each stage it checks free disk space and memory pressure, and
it monitors the voice stage while it runs. It also tracks every child process, including the headless browser Remotion
starts, and cleans them up at the end. Limits can be raised but never lowered.

## 3. Timing anchors

Cues, sounds and music can be pinned to:
- a shot start, or a transition;
- a line's start or end;
- a spoken word, or its *n*th occurrence;
- another cue;

with an offset of plus or minus a few frames. The planner turns every anchor into an exact frame, and warns when a cue
lands outside its shot.

**A pitfall we hit:** the first shot starts at frame 0, but the voice starts after a short lead-in. Word anchors in
the first shot must add the lead-in, or they fire early.

## 4. The picture engine (built on Remotion and React)

| Part | Job |
|---|---|
| **Shot registry** | A Zod-validated list of shot types. Horror Reels use the `scene` type; simpler types (titles, cards, charts, phone screens) cover explainers. |
| **Scene shot** | Camera track (zoom in log space, handheld drift, impact shake), characters, the place's state, titles, darkness and glare. |
| **Characters** | Actions turned into rig poses, blended over 9 frames; pallor; silhouettes; appear and vanish. |
| **Places ("sets")** | About 14 layered places, each with named camera framings and depth layers. |
| **Rig** | A two-segment joint skeleton with inverse kinematics (arms reach targets by themselves), a walk cycle, faces and expressions, and costumes. Adapted from [what-if-animation](https://github.com/kelano86/what-if-animation) (MIT). |
| **Camera and depth** | A vertical camera, with each layer's movement scaled by its distance (parallax). |
| **Lighting** | Rim lighting, glows, veils, dust and a finishing colour grade. |
| **Captions** | Word-by-word highlighted captions, kept inside Instagram's safe zone. |
| **Transitions** | Cut, fade, wipe, zoom and whip (with motion blur). |
| **Covers** | A frame plus a headline, with a preview of the 3:4 profile-grid crop. |

## 5. Audio

- **Voice engines** all produce the same narration layout, so the later steps don't care which engine ran. Details
  are in the [Voice guide](VOICE_GUIDE.md).
- **Alignment:** whisper.cpp transcribes the narration locally. Its words are matched to the script by longest
  common subsequence, so the script supplies the spelling and whisper only supplies the time. Unheard words are
  interpolated between their neighbours.
- **Sound library:** over 100 effects and beds generated by our own code. Each one records its tags, its attack offset
  and its licence. One music bed was generated locally with [ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5).
- **The mixer:**
  - places each effect by its attack, so the hit lands on the frame;
  - crossfades the background beds and adjusts their level over time;
  - ducks the beds 6 dB under the voice;
  - compresses the narration gently;
  - masters to −14 LUFS integrated ([pyloudnorm](https://github.com/csteinmetz1/pyloudnorm), ITU-R BS.1770);
  - limits peaks with a look-ahead limiter, to ≤ −1.0 dBTP;
  - reports where effects crowd the voice.

## 6. Rendering details

- Remotion renders the picture **muted**, and its bundled FFmpeg then joins the AAC sound. Remotion's own AAC path
  measured 42.7 ms late (encoder priming without an edit list); the separate join measures 0.0 ms.
- Colour is set explicitly to BT.709 `yuv420p`.
- Some FFmpeg filters are missing from Remotion's bundled build, so the checks measure black and frozen frames
  themselves.
- **Platform:** we run on Apple Silicon macOS. Remotion ships a separate FFmpeg package per platform (Mac, Windows,
  Linux), so scripts should find the right one rather than hard-coding the Mac one **(Windows not tested by us)**.

## 7. Quality gates

| Gate | Blocks on |
|---|---|
| Story-plan check | Missing fields, a hook not at second 0, late context, gaps between beats |
| Schema validation (Zod) | Unknown keys, invalid options, out-of-range values |
| Length gate | Planned or rendered length outside the Reel's limits |
| Creative review | Missing scores; scores under 4 without a decision; weak story scores; warnings not acknowledged |
| Technical checks (15) | Format, loudness, sync, black, frozen or duplicate frames, glitch jumps |
| Human approval | Script, animatic, final video, exact post |

## 8. Posting (a separate session)

A second Claude session owns posting, through Instagram's official API only:
- An approval is a SHA-256 hash of the exact post: video, caption, cover, time slot and pinned comment. Any change
  voids it.
- A scheduler checks every 5 minutes. A late item is marked missed and never posted late.
- At posting time, the video is served for Meta to fetch through a temporary
  [Cloudflare quick tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/do-more-with-tunnels/trycloudflare/).
  The tunnel serves only that one file, and the copy is deleted afterwards. (Meta's direct upload rejected our
  full-length Reels; the video-link route works.)

The open-source projects behind all of this are listed in [Tools and repos that helped us](TOOLS_AND_REPOS.md).
