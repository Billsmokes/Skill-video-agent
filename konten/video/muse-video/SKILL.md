---
name: muse-video
description: Virtual film-crew pre-production for video — idea to script, storyboard, art direction and model-ready prompts; 6 roles, 8-stage pipeline with review gates, 38-case library. Pre-production only, no rendering; output feeds Remotion/Blender/HyperFrames or Muse video generation.
license: MIT
---

# Muse Video — virtual film crew (pre-production)

> **Installed 2026-11-19 (audit: CLEAN) — LuoJiangYong/muse-video-skill, MIT, 108 stars, 18 forks, created 2026-06-12, last push 2026-11-19.**
> 311 files, 42 MB (mostly reference images in `docs/` + `references/cases/assets/`). 11 Python scripts, stdlib only (`argparse`, `json`, `os`, `re`, `sys`, `yaml`, `pathlib`…) — grep of `scripts/` for `requests`, `urllib`, `socket`, `subprocess`, `os.system`, `eval`, `exec`, `API_KEY`, `password`, `getenv` returns nothing except local state-file token names in `validate_state.py` (it checks whether a local file-registry token string appears in a text blob — no network, no credential reads). No shell scripts, no install scripts, no `curl | bash`. The only `pip install` mentions are docs: `openpyxl` is optional, needed only for the Excel storyboard export. The `curl` hits in `references/` are example commands inside documentation (YouTube oEmbed fetch in a case-study workflow), not executed code. Nothing to pin, no integrity hashes apply.
> Upstream files copied verbatim to `references/upstream/` (SHA-256 of upstream `SKILL.md` `3a260612771b4e367a7dd722e84950f23db59ef97f1c1e91913ec9211380412d`). This file is the adaptation to our stack; the upstream text is the depth reference.
> **Update upstream 14 Des 2026 (0.36.7 → 0.37.3, HEAD `5eca3a09`):** seluruh `references/upstream/` diganti verbatim (277 → 311 file, 42 MB). Baru: arsitektur compiler tiga lapis (`references/compilers/` — Seedance/MAGI-2/Kling/Wan/MiniMax/Google Flow-Veo/generic-agent + INDEX), `references/channels/` (studio-runbook, api-bundle, agent-handoff), skrip baru `export_handoff.py` + `validate_compilation.py` (total 11 skrip; audit ulang: tanpa jaringan/kredensial/subprocess/eval — hanya file lokal), preview contoh peach-oolong. Contoh perintah API di docs compiler memakai placeholder env var (`$SAND_API_KEY` dll.) — dokumentasi saja, JANGAN jalankan/dipakai tanpa perintah user. Perilaku pipeline lokal tidak berubah.
> **Repo:** https://github.com/LuoJiangYong/muse-video-skill

## Why this exists here

Our stack renders locally (Remotion stickman, Blender 3D, HyperFrames) and generates clips with the Muse media tool. What it lacked was **structured pre-production**: turning an idea into a locked script, shot list, art direction and model-ready prompts *before* any render starts, with a director review gate at every stage. This skill is that layer. It does not render anything — it produces a Creative Package (script + storyboard + art direction + prompts) that downstream tools consume.

## When to use it

- Planning a new AI-video clip, 3D cover, product-anatomy film or HyperFrames short: run the pipeline first, then hand the Creative Package to the render tool.
- A video idea is vague ("make something about X") — use the routing tree and the 8-stage pipeline to pin down scene type, tone, shots and sound before writing anything.
- Shot design feels flat — match a case from the 38-case library (`references/upstream/references/cases/INDEX.md`) and borrow its technique, not its footage.
- You need a storyboard grid, a literary script (Courier format HTML) or an Excel shot table — the `scripts/` exporters do that from the project state.

## When NOT to use it

- The stickman series itself: episode scripts, karaoke, VO and the Remotion render stay under the video-studio skill. Use this skill only for the *pre-production* of an episode's new idea or for a one-off clip, never as a replacement for the stickman pipeline.
- Actual rendering, compositing, captions or audio mixing — this skill explicitly does not do those. Remotion / Blender / ffmpeg own them here.
- Quick single-shot generations — use the fast-track pipeline (stages 2+3+4 merged, one pass, director review skipped) or skip straight to `muse-video-prompt`.

## The pipeline (upstream, adapted)

Default pipeline — 8 stages + 1 reserved, each ends with a Director review (pass → next stage, revise ≤ 2 rounds, reject → restart the stage):

1. **Requirements (Director)** — aspect ratio, purpose, scene type, constraints.
2. **Content (Writer + Director)** — story, scenes, narrative structure.
3. **Visual development (Art Director + Director)** — palette, style, sets, character design. Includes the anti-subjectivity rule: emotion labels map to a `visual_cause` field.
4. **Script (Writer → DP → Director review)** — dialogue, camera language, action, duration.
5. **Sound direction (Sound Designer)** — music style, SFX, narration tone.
6. **Storyboard** — 6/9-grid storyboard + ask the user whether to generate storyboard images; optional real reference images (`references/upstream/references/free-image-sources.md`). Products are registered in the top-level `file_registry`.
7. **Assembly + tuning (Director)** — `prompt_assembler.py` outputs the Creative Pack → HTML storyboard confirmation gate (four options + default; the only final confirmation gate). Reference images are cited through `file_registry`, never paraphrased; confirmation locks them.
7.5. **Model compiler** — pick the model first, then compile the Creative Package into model call instructions (six-part prompt + multimodal references + CLI command + cost estimate), with a compiled-preview HTML for a second user confirmation. Upstream is compiled for Seedance 2.0 — **here, re-target this stage**: compile for the Muse media video tool (`muse-video-prompt` skill) or for a Remotion/Blender build brief instead.
8. **Downstream guidance (reserved)** — tool choice + cost estimate only, never executes.

**Fast-track pipeline** — merges stages 2+3+4 into one pass, skips multi-round Director review. Simple requests only (1–2 scenes, no characters, user in a hurry).

**Roles** — load on demand from `references/upstream/references/roles/<name>.md`, never all at once: Director, Writer, DP (cinematographer), Art Director, VFX, Sound Designer.

**Project State JSON** is the only interface between roles. Roles read from it and write to it; they never call each other directly. Schema changes must update `metadata/fields.yaml` in the same step.

## Case library (38 cases)

`references/upstream/references/cases/INDEX.md` — match by keyword, then load the case file. Highlights: APPLE-1984, SONY-BALLS (bouncing balls), HONDA-COG (chain reaction), VOLVO-SPLIT (Van Damme split), PIXAR-LOGO, GUINNESS-SURFER, IKEA-LAMP, OLDSPICE-MAN, BR2049, KOYAANISQATSI. New cases go through `references/upstream/references/cases/_TEMPLATE.md`; the index is generated by `scripts/build_index.py` — never edit `INDEX.md` by hand (`--check` validates, `--write` regenerates).

## Scripts (local only, stdlib)

Under `references/upstream/scripts/` — run with system python3:

- `format_script.py` — format scripts.
- `prompt_assembler.py` — assemble the Creative Pack from project state.
- `storyboard_grid.py` — build the storyboard grid.
- `export_html.py` — literary script HTML / storyboard HTML / compilation preview (`--literary` / `--storyboard` / `--compilation`).
- `export_xlsx.py` — Excel shot table (needs `openpyxl`, optional — install only if the user asks for an .xlsx export).
- `validate_state.py` — validate project state against the registry.
- `build_index.py` — generate/validate the case index.
- `inventory.py`, `moodboard_compare.py` — supporting tools.

## Stack mapping (ours, not upstream's)

| Upstream downstream | Our equivalent |
|---|---|
| HyperFrames / ComfyUI / Kling / Volcano | HyperFrames (shorts), ComfyUI not installed — skip |
| Seedance 2.0 model compiler | Muse media video tool via `muse-video-prompt`; or a Remotion/Blender build brief |
| image_gen for moodboards / storyboard art | 67.js scene renders, Blender stills, or the media image tool |
| Volcano arkcli commands | Do not use — no Volcano account, no keys |

## Limits — honest

- **Upstream is Chinese.** `SKILL.md`, the role files, the case files and the docs are written in Simplified Chinese. The workflow, tables and file names transfer directly; read the upstream files with that in mind and write all output in the user's language (Bahasa Indonesia). The 6-role structure and the review gates are language-independent.
- **Pre-production only.** It writes no Remotion code, no Blender scenes and no video files. A Creative Package is not a finished video — the render step is still ours.
- **Big repo, mostly images.** 28 MB of the 39 MB is `docs/` preview images. If disk ever matters, the text core (`SKILL.md`, `CONSTITUTION.md`, `references/`, `scripts/`, `metadata/`) is under 2 MB; the images are reference moodboards, not code.
- **Model compiler targets Seedance/Volcano.** Re-target stage 7.5 as described above; do not follow the upstream `arkcli` commands (no account, no keys, not our stack).
- **Review gates are strict by design.** Max 2 revision rounds per stage, then the stage restarts. For a quick one-off clip, use fast-track instead of fighting the gates.

## References — upstream files

All under `references/upstream/` (verbatim LuoJiangYong, MIT):

- `SKILL.md` — routing tree, both pipelines, export formats, downstream integration.
- `CONSTITUTION.md` — the 5 design principles (high cohesion, low coupling, extensible, metadata governance, verification) + the file-registry rules.
- `references/roles/` — the 6 role files, loaded on demand.
- `references/scenes/` — scene-type templates (studio-ad, logo-animation, product-demo, sci-fi, custom).
- `references/pipelines/` — pipeline definitions.
- `references/cases/` — 38 case files + `_TEMPLATE.md` + `INDEX.md` (generated).
- `references/` (top) — `audio-gen-routing.md`, `cover-design-guide.md`, `downstream-integration.md`, `free-image-sources.md`, `image-gen-routing.md`, `volcano-engine-integration.md`, `media/case-study-workflow.md`.
- `metadata/` — `fields.yaml` (field-level metadata), `CHANGELOG.md`, project-state schema.
- `scripts/` — the 9 local Python tools listed above.
- `docs/` — preview images; `assets/` — supporting assets.

## Smoke test, verified 2026-11-19

- Upstream tree verified byte-identical to the repo tarball (SHA-256 of upstream `SKILL.md` matches above).
- All 9 scripts pass `python3 -m py_compile` (stdlib only, no third-party imports).
- Routing proof: the SKILL.md routing tree covers the three entry points (edit existing video → not this skill; generate a video/image → route to a generation tool; plan/design a video → activate pipeline), and the 8-stage pipeline maps cleanly onto our pre-production needs with stage 7.5 re-targeted to `muse-video-prompt` / Remotion / Blender.
- Case index proof: `references/upstream/references/cases/INDEX.md` lists 38 cases + template; spot-checked APPLE-1984, SONY-BALLS and HONDA-COG files exist and are non-empty.
