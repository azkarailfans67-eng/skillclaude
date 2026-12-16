---
name: 3d-motion
description: Generates vertical (1080x1920) procedural 3D motion stories and character skits locally from a user-supplied narasi.mp3 and naskah.txt using Three.js, toon/cel shading, forced-alignment timestamps, Playwright, and ffmpeg.
---

# Procedural 3D Motion & Character Story Generator (`3d-motion`)

## Overview

This skill generates short-form vertical (`9:16`, `1080x1920`, `30 fps`) procedural 3D motion animations and expressive character skits from **two mandatory user inputs**: `narasi.mp3` (the voiceover audio) and `naskah.txt` (the narration script/transcript).

Instead of generating TTS audio from scratch, `3d-motion` locks shot pacing, stylized 3D character poses/expressions, camera framing, foreground props, and bold word-by-word captions directly to the provided `narasi.mp3` and `naskah.txt`, using clean cel-shaded / toon 3D storytelling with expressive block/stylized figures, warm indoor/ambient lighting, foreground framing elements, and high-contrast subtitle overlays.

## Required Inputs

Every invocation of `3d-motion` requires two input files (or paths to them):

1. **`narasi.mp3`** — The audio track driving total duration, emotional pacing, pauses, and word-by-word caption timing.
2. **`naskah.txt`** — The script/text corresponding to `narasi.mp3`, used to align spoken words, split narrative beats/shots, and choose matching 3D character expressions, actions, props, and environments.

> **Missing Input Rule:** If either `narasi.mp3` or `naskah.txt` is missing or unreadable, stop immediately and ask the user to provide both files before proceeding.

## Architecture & File Structure

```text
3d-motion/
├── SKILL.md                  # Instructions, input contract, workflow, and visual rules
├── template.html             # Three.js toon/cel-shaded 3D stage, character rig & shot timeline
├── build.py                  # Audio duration/alignment, Playwright capture & ffmpeg muxer
└── engine/
    ├── character.js          # Procedural stylized/block 3D character builder, poses & facial expressions
    ├── sets_and_props.js     # Procedural rooms, doorways, lighting, foreground & background props
    ├── motion.js             # Idle breathing, head/eye/arm micro-motions, camera cuts & easing
    └── captions.js           # Word-by-word synced caption layout & safe-area placement
```

## Step-by-Step Execution Workflow

### 1. Validate & Inspect Inputs (`narasi.mp3` & `naskah.txt`)
* Verify that both `narasi.mp3` and `naskah.txt` exist and are non-empty.
* Read `naskah.txt` to extract the full script, speaker tone, scene cues, and narrative beats.
* Inspect `narasi.mp3` duration and audio energy envelope using `ffprobe` / Python so total video length matches the audio track accurately.

### 2. Align Script to Audio & Build `spec.json`
* Align words and phrases from `naskah.txt` to `narasi.mp3` timestamps (using local forced alignment / speech timestamp estimation such as `sherpa-onnx`, Whisper, or energy-weighted syllable alignment when available, with deterministic fallback timing across the exact audio duration).
* Segment the script into **shots/beats** based on sentences, pauses, or shifts in emotion/action.
* Write `spec.json` containing:
  * **`audio_file`**: Path/reference to `narasi.mp3`.
  * **`transcript_file`**: Path/reference to `naskah.txt`.
  * **`duration_sec`**: Exact duration derived from `narasi.mp3`.
  * **`shots[]`**: Each shot defines time range (`start`, `end`), environment/room setup, camera framing (`medium_shot`, `doorway_wide`, `over_shoulder`, `close_reaction`), character pose & facial expression (`deadpan`, `annoyed`, `surprised`, `focused`, `smirk`), foreground/background props, and subtle motion cues.
  * **`words[]`**: Word-level timeline (`word`, `start`, `end`) for synced on-screen captions.

### 3. Render 3D Motion Frames Locally (`build.py`)
* Load `spec.json`, `narasi.mp3`, and `template.html` in `build.py`.
* Render frames deterministically at **`1080x1920` (`9:16`)** and **`30 fps`** via headless Chrome + Playwright (`requestAnimationFrame` / deterministic frame stepping).
* Mux the rendered frames with the original **`narasi.mp3`** using `ffmpeg` (H.264 video + AAC/copied audio) into the final `.mp4` output so the voiceover stays crisp and untouched.

### 4. Safe-Area & Readability Verification
* Generate a keyframe **contact sheet** across shots overlaid with vertical short-form UI safe-zone guides (top corner/header zones, right-side action buttons, and bottom UI chrome).
* Verify that:
  * Primary 3D characters and key action stay clear of top/right/bottom UI obstructions.
  * Foreground objects add depth without blocking the character's face or main action.
  * Word-by-word captions remain bold, high-contrast, legible, and positioned cleanly in the lower-center safe caption band.
* If framing or caption placement collides with a blocked zone, adjust camera position/FOV or caption vertical offset in `spec.json` and re-render.

## 3D Motion & Visual Rules

1. **100% Procedural 3D Assets:** Build stylized/blocky characters, outfits, rooms, doorways, tables, and props procedurally in `three.js` using clean primitives, bevels/extrudes, and toon/cel shading (`MeshToonMaterial` + subtle outlines, rim light, and directional warm/cool lighting)—no external `.glb`/`.fbx` asset downloads required.
2. **Audio-Driven Pacing:** Every cut, expression shift, head turn, or prop accent must be anchored to `narasi.mp3` timestamps and `naskah.txt` phrasing rather than arbitrary timing.
3. **Expressive Micro-Motion:** Keep characters alive even during stillness with subtle breathing, blinking, head tilts, hand/arm shifts, and gentle camera breathing/push-ins.
4. **Layered Depth & Framing:** Use architectural framing (such as doorways, halls, or table/counter edges in the foreground) and warm rim lighting to create strong 3D depth on a vertical screen.
5. **Caption Legibility & Safe Zone:** Display punchy 2–4 word uppercase chunks synced to `narasi.mp3` with thick dark outlines/drop shadows, centered at ~72%–76% vertical height so they never collide with Shorts/Reels/TikTok UI overlays.