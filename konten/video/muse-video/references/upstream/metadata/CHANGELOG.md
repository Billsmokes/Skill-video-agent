# Changelog — 版本变更日志 (Muse Video upstream)

Current version **0.37.3 (2026-12-09)**: 38-case technique library × 6-role virtual crew ×
8+1-phase pre-production pipeline, with a three-layer downstream compiler (model dialect
adapters × delivery channels) and an interactive delivery console linked to the 3×3
storyboard.

This file is the curated current-state summary of the upstream changelog
(LuoJiangYong/muse-video-skill, MIT, releases 0.1.0–0.37.3, condensed 2026-12-14). It
states what is true now and the rules that still bind; per-release history, case
additions and document-verified adapter parameters live in the detail file listed at
the end. A future upstream refresh replaces `references/upstream/` verbatim and will
overwrite this curation — re-condense then, keeping the measured facts below. Upstream's own convention: every substantive commit
updates this file with motive, content, scope and migration, headed
`## [version] — YYYY-MM-DD`; SKILL.md, CONSTITUTION.md and this file carry the same
version number.

## Compatibility rule

Schema and pipeline evolution has been additive throughout: new fields are optional, old
projects need no migration, and legacy spellings keep dual-track reads —
`model_compilation.file_registry` (old) beside top-level `file_registry`;
`color_palette` / `mood_references` / `character_design` deprecated but readable
(`wardrobe.color_palette` kept); `arkcli_command` / `estimated_tokens` /
`estimated_cost_cny` retained beside the multi-target compilation fields; registry
entries without an `asset` key resolve by legacy naming convention. Two deliberate
exceptions: the old sound names `sfx_map` / `silence_strategy` / `reference_tracks` were
abolished in docs (old test data not migrated), and `registry.yaml` / `dependencies.yaml`
were deleted outright when metadata became tool-driven (0.26.0).

## Pipeline as it stands

8 phases + 1 reserved, with Director review gates between phases (pass → next; revise
≤2 rounds; reject → restart the phase). Fast-track merges Phases 2+3+4 into one pass and
excludes Phase 7.5.

- **Phase 1** — Requirements; step 2.5 deconstructs a user-supplied reference video
  (pull sheet in the case-template format, per-shot ffmpeg frames, 6 conditional
  aggregation dimensions: narrative / cinematography / color+scene / character / sound /
  vfx). Download failure means warn and ask for an alternative — never degrade or guess.
  `director_notes.has_characters` (bool/null) is extracted here by the pipeline.
- **Phase 2** — Writer produces story, scenes and `script.character_bible[]` (identity:
  archetype, personality, background, motivation, flaw, role_arc; voice: speech_style,
  pace, catchphrase, vocal_quality). The character bible is the authority every later
  role reads; nobody reverse-infers identity from `visual_profile` (auxiliary only, e.g.
  footstep Foley). The Director must not approve Phase 2 with a generic identity.
- **Phase 3** — Art Director: palette, style, generic `scene_composition[]` (foreground/
  midground/background, core props, visual focus, depth strategy; `world_building` is a
  sci-fi overlay on it), character visuals translated from the bible. Anti-subjectivity
  rule: every emotion label also gets a `visual_cause` (light direction, colour
  temperature, intensity, atmosphere) — adjectives alone don't constrain pixels.
- **Phase 3.5** — Conditional style sampling: 2–3 scene moodboards + 1–2 concept images
  per character; user confirms the look before script work locks it. Asset-generation
  gate here: candidate list first, user decides whether and how much to generate.
- **Phase 4** — Script: dialogue (driven by character_bible voice), camera language,
  action, duration. DP reads scene_composition's visual focus before composing.
- **Phase 5** — Sound direction; ends by asking the audio route (R1 native / R2 external /
  R3 none / R4 mixed). Execution boundary: compile instructions and post-compile
  guidance only, with a commercial-licence line.
- **Phase 6** — Storyboard (6/9 grid); explicitly ask whether to generate storyboard
  images, with the skip fallback stated. Optional real reference images via the
  free-image chain (Wikimedia Commons keyless → Unsplash/Pexels/Pixabay session key →
  ask the user; credit and download-localize always). Everything registers in top-level
  `file_registry`; reference images are cited by registry entry, never paraphrased.
- **Phase 7** — Assembly (`prompt_assembler.py` → Creative Pack) and the HTML storyboard
  confirmation gate: the only final gate, four options (confirm / edit in place /
  targeted regeneration / full rollback) + 30s default pass. Exports come after the gate
  and the format is asked (Excel tech table / literary HTML / cover; the storyboard HTML
  is not re-exported). Cover generation is an explicit user opt-in after the gate, uses
  `project.*` / `visual_dev.*` / `storyboard[]`, does not depend on Phase 7.5, costs
  nothing, and is best suggested before publishing.
- **Phase 7.5** — Model compiler (below). Model is chosen before compiling; the compiled
  preview HTML gets a second user confirmation. INSUFFICIENT quality pauses for the user.
- **Phase 8 (reserved)** — Downstream tool guidance and cost estimate only; never
  executes. Still unbuilt.

Director findings carry severity: CRITICAL (unfixed after 2 rounds → REJECT), SUGGESTION
(after 2 rounds → APPROVE with conditions), NITPICK (does not consume loop quota;
NITPICK-only → APPROVE).

Two authoring rules bind every role doc: scene-specific parameters live in scene docs,
never in role docs (adding a scene = scene doc + one SKILL.md routing-tree line); and
Agent Prompts state WHAT to read, while HOW detail lives in the role's technique
sections.

## Case library

38 cases across 8 types (film, commercial, short-film, music-video, animation,
documentary, experimental, logo-animation); `references/cases/INDEX.md` is generated by
`scripts/build_index.py` from case YAML frontmatter and is never hand-edited
(`--check` validates, `--write` regenerates, `--diff` previews). Validation covers
naming drift, duplicate IDs, required fields, and primary/secondary scene membership in
SCENE_TYPES, which is parsed from the SKILL.md routing tree as the single authority.
Roughly 180 technique-similarity warnings stand, mostly cross-role false positives.
Recorded case counts in the original changelog jump inconsistently (no 0.17 entry;
0.24 adds 4 cases and moves 32 → 38), so INDEX.md — not release history — is the
authoritative registry. New cases follow `references/cases/_TEMPLATE.md`, including the
optional pull-sheet appendix (per-shot technical parameters + keyframes, consumed per
role). Never trust `video_analyze` alone for landmarks, camera moves or colour:
per-frame vision verification corrected 6 items in LJZ-COFFEE and 9 of 28 in PUDONG-CAT;
the fixed order is pull sheet → user confirmation → batch frames → per-frame check.
`video_analyze` works on H.264 (AV1 causes 400/413); YouTube bot checks yield to
`--extractor-args "youtube:player_client=android"`.

## Project State and validation

Project State JSON is the only interface between roles; schema changes update
`metadata/fields.yaml` in the same step. Current surface beyond the original sections:
top-level `file_registry` (file_id / local_path / role / weight / source / credit /
origin_url, plus `asset{asset_type: character|product|key_shot|audio|prop(reserved),
asset_id: char_/prod_/shot_/prop_, is_canonical ≤1 per asset, user photo outranks
generated}` and `remote_refs`); `storyboard[].refs_used` records which references a
panel was generated from, and `model_compilation.shots[].panel_id` is the first-frame
resolution key; top-level `image_gen` and `audio_gen` (target_model is a free string, no
enum); top-level `subtitles[]` (panel primary mount, scene compatible; serif/sans,
bottom/top/center, zh/en/bilingual; dialogue-derived by default) with a burn-in spec in
`model_compilation.subtitles[]` — subtitles never enter the video prompt, and SRT export
is still unbuilt; `sound.narration` as an 8-parameter object; rich `characters[]`
(`visual_profile` object or array) and dual-style `palette[]` (swatch and scene-level);
`storyboard[].layout` includes extreme-wide / extreme-close-up / medium-close-up (the
generation gate depends only on wide/establishing); `vfx.transitions[].to_scene` may be
null; naming is `structure` (not narrative_structure) and scene_title/location/summary.

Metadata is tool-driven: `scripts/inventory.py` lists files dynamically,
`build_index.py --check --deps` checks dead links, `fields.yaml` enums are auto-generated,
and `metadata/phase_gates.yaml` declares the entry conditions `scripts/validate_state.py`
enforces at step 0 of Phases 2–7 (exit 0 pass / 1 blocked; BLOCKERS / WARNINGS / INFO).
Non-blocking soft checks: generated-but-unregistered storyboard panel (Phase 7), asset
registry enum/prefix/canonical-uniqueness, subtitle bindings (dangling panel_id, unbound
count), and a Phase 3 warning when a character reference (weight ≥0.8) is registered but
unreferenced. CI (`.github/workflows/quality-gate.yml`, Python 3.11) runs compileall,
build_index --check --deps, and both example projects against the schema (Draft 2020-12
with meta-schema self-check).

Scripts: format_script, storyboard_grid, prompt_assembler, export_html, export_xlsx
(openpyxl optional), moodboard_compare, validate_state, validate_compilation,
export_handoff, build_index, inventory.

## Downstream compiler and delivery

Three orthogonal layers: a thin hub (`references/model-compiler.md` — semantic IR,
model/channel routing, validation entry; read-only, no upstream mutation, no network)
× model dialect adapters (`references/compilers/`: seedance 2.0/2.5, sand-magi2, kling,
alibaba-wan, minimax-hailuo, google-flow-veo, generic-agent, plus _TEMPLATE and a
generated INDEX) × delivery channels (`references/channels/`: api-bundle, studio-runbook,
agent-handoff). `model_compilation.target_model` is a free string with provider,
delivery_channel, adapter_status, project_root, batch_groups and multi-target
`compilations`; shots carry panel_ids, shot_intent, prompt_mode (motion_first /
full_visual), sub_model, negative_prompt, camera_control, ordered_assets, execution and
cost_estimate. The six-part prompt, 5-slot allocation (character/product/graphic),
quality grades GOOD/DEGRADED/INSUFFICIENT and Narrative Anchor preservation carry over
from the original Seedance-only compiler; its hardcoding (single enum, CNY, arkcli) is
gone. `prompt_trace` is stored in the main Project State JSON for traceability, and the
reference images the user confirmed at Phase 7 reach the model by registry `file_id`,
unchanged. `scripts/validate_compilation.py` checks adapter frontmatter bounds, local path
existence, duration/resolution/ratio/slot hard limits, native-audio conflicts, JSON
syntax and subtitle mounting. `scripts/export_handoff.py` emits WorkBuddy per-scene/full
Markdown packs with absolute local paths, Google Flow web cards and API manifests
(output-root resolution prevents `renders/renders` nesting). `scripts/export_html.py`
(v0.6.1) emits a single-file interactive delivery console: three tabs, root-path rewrite,
one-click copy of prompts/paths/API calls/scene packs (whole-film master-bundle and
all-paths payloads, per-shot packs), asset reference-count badges, and bidirectional
anchors with the storyboard page (`storyboard.html#panel-N` ↔ `#shot-S0N` / `#studio-S0N`)
sharing done-state via localStorage `muse_video_done::<title>`.

## Measured model facts — Google Flow (2026-12-09)

The google-flow-veo adapter is `adapter_status: measured` for the Flow Web track; the Veo
API track is document-verified only. Measured on a real project (S01, storyboard frame +
Flow character card, reference-to-video): default model Omni 1.2 Flash
(`google-flow-omni1.2-flash` / `gemini-omni-1.2-flash`), native 720p/360p only, 1080p via
the UI upscale; the 4s clip downloaded as 1920×1080, 24fps, 9.96 Mbps, AAC 48kHz stereo
with the built-in 1080p upscale applied, and cost exactly 12 credits — **3 credits per
second**. Reference-to-video held near-1:1 composition fidelity with character-card
binding. Hard constraints: first-frame image-to-video and reference (Ingredients) modes
are mutually exclusive; at most 3 attachments per generation (storyboard frame + up to 2
character/product references); the web sandbox cannot read local disk paths. Working
order: Step 0 batch-drag `frames/` into the Flow library; prefer single first-frame
image-to-video at 720p + 1080p upscale; shots that drift fall back to reference-to-video.
A bare English prompt makes the Flow assistant ask mode/parameter questions, so the
console's default copy button emits a zero-question Flow chat instruction (mode, Omni 1.2
Flash, first-frame composition lock, duration, ratio, 720p, count 1, then the English
prompt — paste and press enter); a pure-English-prompt copy button remains. The first
confirmation may use "approve for this project".

## Measured model facts — image generation

Image-model choice is decoupled and asked first (no enum; an unadapted model means read
its official docs). Default is Seedream 5.5 (`doubao-seedream-5-5-261028`; measured
`--size 2560x1440`, lossless PNG `ark-gen.png`, multi-reference direct paths; 5.0-lite/4.5
are fallbacks). Google Nano Banana (Antigravity image-generator / Gemini
`gemini-nano-banana-2.1`) is measured for high-fidelity Chinese packaging layout with no
watermark. Hybrid workflow: Nano Banana for anchor assets, Seedream 5.5 for batch
multi-reference first frames. Older arkcli channel traps (reference-image path syntax,
irremovable watermark, unreliable dry-run) are in the detail file.

## Detail Files

- `~/workspace/custom-skills/video/muse-video-changelog-history-detail.md` — condensed
  per-release history 0.1.0–0.37.3, case additions by release, adapter specifics
  (MAGI-2/Kling/Wan/Hailuo), document-verified MiniMax Music 3.0 and DoubaoVoice TTS
  parameters (not live-tested; MiniMax paid API closed to new users from 2026-08-20),
  arkcli traps, and deferred/unbuilt items (Phase 8, SRT export, prop assets). Open with
  `muse.read` when tracing when something appeared or checking an exact endpoint/limit.
