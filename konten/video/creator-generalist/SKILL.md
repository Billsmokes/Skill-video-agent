---
name: creator-generalist
description: 2D and 3D generalist studio for creators — Blender cutaways and story Shorts, Vox-style 2D explainers, game prototypes, style-copying from reference videos, and sound design. Use for "3D Short", "cutaway", "Vox style explainer", "make a game", "copy this video's style", "character rig", "sculpt", "sound design", "3d generalist", "2d generalist", "game generalist".
license: MIT
---

# Creator Generalist — 2D, 3D and game skills for creators

> **Installed 2026-11-17 (audit: CLEAN) — codepawl/creator-generalist, commit `81f3a437d9829ea0f18d865ef9dee4261712ebca`, MIT, 258 stars, created 6 Nov 2026, 58 commits.**
> Pack of 5 plugins / 21 skills (1,521 lines of SKILL.md + 93 Python + 20 .mjs + 14 .js + 4 shell scripts). No `curl | bash`, no install scripts, no exfiltration, no credential reads except two opt-in paid-service key files (ElevenLabs `ELEVENLABS_API_KEY` / `~/.config/elevenlabs/api_key.txt`, fal.ai `~/.config/fal/api_key.txt` — keys are read only when the user runs those scripts, never printed). Network calls in code are all documented asset fetches from legitimate hosts (Poly Haven, ambientCG, Objaverse, Openverse, freesound/opengameart, Hugging Face, archive.org, Wikimedia, ElevenLabs, fal.ai). One `exec()` in `build-house-from-plan/scripts/fetch_assets.py` only executes a `LIBRARY = ...` line read from the repo's own local `house_core.py` — benign config read, not remote code.
> Upstream copied verbatim to `references/upstream/` (SHA-256 of upstream `README.md` `12e0436974d64818…`). This file is the adaptation to our stack; the upstream SKILL.md files are the depth reference — read the relevant one before doing the work.
> **Repo:** https://github.com/codepawl/creator-generalist

## What it is

Three main generalists run an 8-step production spine (brief → reference → script and beats → prep and look gate → assets → build and animate → sound → QA with preview). Before building, the agent asks a few short questions, shows style frames A/B/C, gives a WIP demo of the first finished shot, and a 540p preview before any full-quality render. Nothing renders at full quality until the user approves — that matches our own "show in-progress work early" rule.

| Main skill | Ask for | You get |
|---|---|---|
| **3d-generalist** (`3dg`) | a 3D Short, cutaway build, story scene, world, rigged character, hero asset | Scripted animated 3D piece in Blender, three.js or Crucible, from real CC0/CC BY scans, QA-gated |
| **2d-generalist** (`2dg`) | a Vox / Johnny Harris style explainer graphic | Footage-led Vox look: flat paper cards, print-bordered real photos, highlighters, maps, charts, true-scale timelines |
| **game-generalist** (`gameg`) | a game prototype, small original game, game-jam entry, playtest | Playable greybox first, then a locked look, then an original game (web/Godot/Unity/Unreal) + bot playtest report |

### The 18 sub-skills (call any on its own)

| Skill | Upstream path | Use for |
|---|---|---|
| visualize-in-3d | `plugins/3d-generalist/skills/visualize-in-3d/` | A place, working system or event on real land, shown in 3D (live three.js app, film, lesson) |
| make-pixel-splats | `plugins/3d-generalist/skills/make-pixel-splats/` | Pixel-art dioramas from Gaussian splats, rendered in Crucible |
| build-house-from-plan | `plugins/3d-generalist/skills/build-house-from-plan/` | Floor plan / blueprint → real-looking Blender Cycles house |
| build-minecraft-model-from-image | `plugins/3d-generalist/skills/build-minecraft-model-from-image/` | Photo → Minecraft-style model, exported GLB |
| model-characters | `plugins/3d-generalist/skills/model-characters/` | 3D character from a drawing, turnaround or idea (low-poly, sculpt, base mesh, realistic) |
| sculpt-models | `plugins/3d-generalist/skills/sculpt-models/` | Sculpted head, creature, rock, cliff, worn prop (Blender 5.x sculpt tools) |
| animate-characters | `plugins/3d-generalist/skills/animate-characters/` | Character motion in 2D or 3D — 12 principles, walk/idle cycles, acting beats |
| rig-characters | `plugins/3d-generalist/skills/rig-characters/` | Rigs for character, face, prop, puppet (Rigify, IK, face rigs, export Unity/Godot/glTF) |
| use-3d-software | `plugins/3d-generalist/skills/use-3d-software/` | ~250 Blender recipes (5.x names), three.js loading/colour, Godot/Unity/Unreal guides, GLB/FBX export |
| draw-and-paint-art | `plugins/2d-generalist/skills/draw-and-paint-art/` | Drawing, painting, figure check; Krita/Grease Pencil, turnaround sheets |
| paint-stylized-backgrounds | `plugins/2d-generalist/skills/paint-stylized-backgrounds/` | Background in any style (Blender blockout + paint-over, time-of-day variants, parallax) |
| paint-with-code | `plugins/2d-generalist/skills/paint-with-code/` | Watercolour painting from a picture, filmed stroke by stroke |
| edit-video | `plugins/2d-generalist/skills/edit-video/` | Cutting craft for Shorts/YouTube (hook, pacing, beat sync, captions, safe zones, loudness), Resolve/CapCut/Premiere/Kdenlive/Shotcut/FFmpeg |
| watch-video | `plugins/watch-video/skills/watch-video/` | Watch a video, copy its style, turn a tutorial channel into a skill (frame sheets, transcripts, remake recipe) |
| design-sound | `plugins/design-sound/skills/design-sound/` | SFX, foley, music, mix (CLAP sound-library search, ElevenLabs fetch, local video-to-audio foley, mix to platform loudness) |
| 3dg / 2dg / gameg | `plugins/*/skills/{3dg,2dg,gameg}/` | Thin command aliases for the three main generalists |

All upstream paths are under `references/upstream/` in this folder. Each sub-skill's `SKILL.md` names the reference files it needs — load only those for the mode in use.

## When to use it

- A new 3D build where the character, rig, world or cutaway needs craft rules (not just a scene file): `3d-generalist` modes `cutaway` / `story` / `world`, plus `model-characters`, `rig-characters`, `animate-characters`.
- A Vox-style explainer (maps, charts, timelines, paper cards): `2d-generalist`.
- Copying the style of a reference video the user sends (How Come? reels, PDAM diorama, etc.): `watch-video` — frame sheets + remake recipe, then build with the matching generalist.
- A game idea, game-jam entry, or the make.fun best-game bounty: `game-generalist`.
- Sound for a video when Openverse/librosa don't cover it: `design-sound` (but see VM notes — paid paths are off).

## When NOT to use it

- Quick 3D scenes/thumbnails/establishing shots: the **67.js** skills (`build-67js-scene` / `render-67js-media`) are faster — recipe JSON over MCP, seconds per still. Creator-generalist is the Blender/craft path, not the quick path.
- The daily stickman series: **Remotion** + `video-studio` stays the pipeline; creator-generalist's character rules can inform acting, but do not rebuild the stickman workflow on it.
- Product anatomy exploded views: `product-anatomy` (Blender `explode_labels.py`) stays the default.
- SFX search: **Openverse** first (free, no key); `design-sound`'s ElevenLabs/fal paths need paid keys we do not have.

## VM notes (this machine, 17 Nov 2026 — read first)

- **Blender is 4.0.2, not 4.2+/5.x.** Upstream wants Blender 4.2 or later (5.x preferred); `sculpt-models` and some `use-3d-software` recipes name Blender 5.x tools that do not exist in 4.0.2. Binary: `~/workspace/blender-4.0.2-linux-x64/blender` (NOT on PATH — the upstream toolchain audit script will report Blender missing; it is not). Blender 5.3 is also installed (`~/workspace/blender-5.3/blender`) but its EEVEE is unusable on this CPU-only VM. **Render rule stands: 4.0.2 EEVEE at 540×960, then ffmpeg upscale to 1080×1920.**
- **Toolchain audit PASS (17 Nov):** `check_vox_toolchain.py` runs clean — FFmpeg 8.1.2, Node v24.22.1, Python 3.12.3 ready; stack A (code-driven 2D/3D: Remotion + Three.js + SVG/Canvas + Python/FFmpeg) READY. Stacks B (DaVinci Resolve) and C (Blender 5.2) report missing — expected, not blockers.
- **No ElevenLabs key, no fal.ai key** — `design-sound/scripts/generate_elevenlabs.py` and `fal_foley.py` exit with "no key" until the user provides one. Use avocado TTS for VO and Openverse + librosa for SFX/music. Never ask the user for these keys unless he orders a paid voice/foley job.
- **watch-video is docs-only until set up:** needs `yt-dlp` (not installed) + local Qwen ASR / speaker models (not installed, GPU-oriented). Do not install the model stack without checking disk/CPU cost first. `yt-dlp` alone is a small safe install if a style-copy job needs it.
- **`uv` is not installed** — scripts written as `uv run ...` should be run with system `python3` or `~/workspace/payeng-venv/bin/python` instead.
- **Crucible** (`crucible.codepawl.com`, used by `make-pixel-splats`) is codepawl's web service — check its terms/account requirement before sending it anything.
- DaVinci Resolve, Krita, Inkscape, GIMP, QGIS, OBS are not installed and not needed — svg-design, open-peeps and Tahoma2D cover the art side here.
- **Loudness target is ours, not upstream's:** keep finished mixes at mean ≈ −26.8 dB / peak ≈ −5.2 dB (ffmpeg `amix` always `normalize=0`), not the −14 LUFS the wider world uses.

## Overlap with existing skills — complements, does not duplicate

- **67.js** (`build-67js-scene`, `render-67js-media`): same author (codepawl), different tool — MCP recipe JSON vs Blender/three.js code. 67.js for speed, creator-generalist for craft.
- **blender / blender-mcp / blender-claymation / rokoko-retarget**: `use-3d-software` adds ~250 Blender recipes; blender-mcp is live scene control; rokoko is mocap retarget. Use together, not instead.
- **ffmpeg-skill / concat**: `edit-video` is cutting craft + NLE maps; ffmpeg-skill is the tool CLI, Concat the headless editor.
- **openverse / librosa**: `design-sound` overlaps SFX/music search — Openverse first for free SFX, librosa for beat maps.
- **motion-design / claude-animated-shorts rules (in video-studio)**: `animate-characters` covers the same 12 principles — where they disagree on numbers, the measured stickman rules win for the series.
- **New here, no existing equivalent:** `game-generalist`, `watch-video`, `build-house-from-plan`, `make-pixel-splats`, `build-minecraft-model-from-image`.
