# Muse Video changelog — condensed version history (detail)

Detail for `muse-video/references/upstream/metadata/CHANGELOG.md`: what each upstream
release (LuoJiangYong/muse-video-skill, 0.1.0–0.37.3, 2026-06-12 to 2026-12-09) added,
the case-library additions, document-verified audio adapters, arkcli traps, and deferred
items. Open when tracing when a feature/field/case appeared, checking an adapter's exact
endpoint or limits, or deciding whether something was ever built. Current rules live in
the changelog itself; this file is history, not instruction, and does not repeat them.

## Release history

- **0.1.0 (2026-06-12)** — Foundation: CONSTITUTION.md (5 design principles, directory
  layout, dataflow, forbidden patterns), SKILL.md router, project-state JSON Schema
  (50 fields, the six roles' only shared interface), case INDEX + _TEMPLATE + first case
  BR2049, metadata trio registry/fields/dependencies, CHANGELOG. Decisions: art direction
  + character design merged into "visual development"; sound designer added as a role;
  Creative Package JSON standardized; HTML (literary + storyboard) and Excel exports.
- **0.2.0** — Pipelines (default 7-stage then; fast-track merging stages), 6 role docs,
  4 scene docs (studio-ad, product-demo, sci-fi, logo-animation), media refs (image-gen
  guide, character consistency, tool matrix).
- **0.3.0** — Templates (script/storyboard/creative-pack Markdown; literary/storyboard
  HTML; Excel definition) and scripts: format_script, storyboard_grid (≤6 panels → 2×3,
  ≤9 → 3×3), prompt_assembler (Creative Pack + downstream tool configs), export_html,
  export_xlsx (openpyxl, optional), moodboard_compare.
- **0.4.0** — Two example projects, still the schema contract fixtures: studio-ad-full
  (5 scenes, 7 panels, subtraction lighting, 4 characters of narration) and sci-fi-short
  (8 scenes, 8 panels, character Kael whose face is fully shown in only 2 shots). All
  sections director-approved; each README regenerates its outputs.
- **0.5.0–0.8.0** — Case library built out (see Cases below): 5 → 8 → 12 → 16 cases.
- **0.8.1** — Docs: README scene table; image-gen guide adds ChatGPT Image, NanoBanana,
  Jimeng; tool matrix grows to 10 tools (LibTV, TAPNOW, Jimeng, happyhorse added).
- **0.9.0** — Phase gates: metadata/phase_gates.yaml (declarative entry conditions for
  Phases 2–7) + scripts/validate_state.py (exit 0 pass / 1 blocked; BLOCKERS / WARNINGS /
  INFO). Pipeline Phase 2–7 each gained a step-0 gate check.
- **0.10.0–0.24.0** — Case library expansion to a recorded 38 (see Cases; counts in the
  original jump inconsistently — 0.16 says 26, 0.18 adds 2, 0.19 says 27; 0.23 says 32,
  0.24 adds 4 and says 38; there is no 0.17 entry — `references/cases/INDEX.md` is the
  authoritative registry, not this history).
- **0.25.0 / 0.25.1 (2026-06-16/17)** — INDEX.md automated: case YAML frontmatter +
  scripts/build_index.py (`--check` / `--write` / `--diff`; naming-drift, duplicate-ID,
  required-field and scene-type validation; ~180 technique-similarity warnings, mostly
  cross-role false positives, left standing). migrate_to_frontmatter.py was the one-off
  migration (38 cases, 100% technique parse). Hand-editing INDEX.md banned from here.
- **0.26.0** — Architecture consistency: scene parameters sank from role docs into scene
  docs; SCENE_TYPES parsed dynamically from the SKILL.md routing tree (adding a scene
  went from 8 files to 2: scene doc + one routing line); scripts/inventory.py replaced
  registry.yaml (713 lines, deleted) and `build_index --check --deps` replaced
  dependencies.yaml (149 lines, deleted); fields.yaml kept with auto-generated enums.
- **0.26.1** — Art Director gains generic scene_composition[] (foreground/midground/
  background, core props, visual focus, depth strategy); world_building becomes a sci-fi
  overlay on it. Scene docs gain 7-dimension visual-strategy sections. Downstream
  consumption wired (phase gates warn, prompt_assembler expand_each + HyperFrames config
  spatial fields, DP reads visual focus before composing).
- **0.26.2 / 0.26.3** — Director Vision gains "core scene/location"; Writer/DP/Sound
  consume location and character design. Correction of principle: HOW detail (e.g.
  "tall → low angle") was removed from Agent Prompts and sank into role technique
  sections (character-driven dialogue; character material & lighting; body type &
  composition; character voice signature); prompts state WHAT only. has_characters
  (bool/null) is extracted by the pipeline, not the Director prompt.
- **0.27.0 / 0.27.1** — character_bible[] closes the identity loop: Phase 2 Writer defines
  identity + voice; Art Director translates identity → visual; Writer Phase 4 and Sound
  Phase 5 treat character_bible as authority instead of reverse-inferring from
  visual_profile. Deconstruction aggregation grows 5 → 6 dimensions (character added,
  color renamed color+scene). Director gains per-phase character checks; Phase 2 must not
  be approved with a generic identity.
- **0.28.0** — Reference-video deconstruction (Phase 1 step 2.5) and the pull-sheet layer
  for high-quality cases. First pull-sheet appendices: LJZ-COFFEE (14 shots) and
  PUDONG-CAT (28 shots, 13 scene groups). Per-frame vision verification corrected
  video_analyze repeatedly — 6 errors in LJZ-COFFEE (camera moves, landmarks, a portafilter
  read as a moka pot) and 9 of 28 in PUDONG-CAT (32%, including Disney castle, Shanghai
  Astronomy Museum and an Art Deco tower all misidentified). Fixed workflow: pull sheet →
  user confirmation → batch frame extraction → per-frame vision check. The sparse
  shot_index[] was deleted (the pull sheet in Project State is enough);
  pull-sheet-layer-design.md, pull-sheet-implementation.md and batch-index-update.md were
  deleted as fully absorbed by _TEMPLATE.md / case-study-workflow.md (slimmed 433 → 233
  lines).
- **0.29.0** — visual_cause anti-subjectivity rule for the Art Director (CHAI research:
  emotion adjectives don't constrain pixels; translate to light direction, colour
  temperature, intensity, atmosphere; mood kept, visual_cause additive). Phase 3.5
  conditional style sampling. SKILL.md slimmed 4,010 → 2,664 chars (later waived, 0.31.0);
  downstream-integration.md and verification-checklist.md (CRITICAL/SUGGESTION/NITPICK)
  split out; Director REVISE gains the three severity levels with loop-quota rules.
- **0.30.0** — Phase 7.5 model compiler (model-compiler.md): six-part prompt, three 5-slot
  allocation strategies (character/product/graphic), quality grades
  GOOD/DEGRADED/INSUFFICIENT, Narrative Anchor preservation, dry-run checklist. Decisions:
  fast-track excludes 7.5; prompt_trace stored in main JSON; Phase 7 confirmation
  auto-enters compilation; INSUFFICIENT pauses for the user; seedance-model-compiler.md
  deleted into model-compiler.md. Compiler is read-only, no network.
- **0.30.1–0.30.3** — Phase 6 explicitly asks about storyboard images (with skip fallback);
  Phase 7 HTML storyboard becomes the only final confirmation gate (4 options + 30s
  default pass); Phase 8 reserved for downstream guidance (guidance only, never executes;
  still unbuilt). Exports move after the gate with an explicit format choice. Cover
  generation declared: after the Phase 7 gate, user explicitly opts in, data from
  project.*/visual_dev.*/storyboard[], no model_compilation dependency, zero fee,
  suggest generating before publishing.
- **0.30.4** — Schema debt: director_notes.has_characters tri-state, style_direction,
  palette[].visual_cause + visual_dev.visual_cause dual-write, scene_composition subtree,
  world_building tolerant definition, rich characters[] (visual_profile object or array),
  palette[] dual swatch/scene-level styles; old names unified (color_palette → palette,
  mood_references → style_refs, character_design → characters; wardrobe.color_palette
  kept); prompt_assembler core_props dead-read fixed to key_props.
- **0.31.0** — Reference-image chain: top-level file_registry (old
  model_compilation.file_registry kept dual-track), free-image-sources.md (Wikimedia
  Commons keyless → Unsplash/Pexels/Pixabay session key → ask the user; credit and
  download-localize discipline), reference-image-over-text.md as authority (cite registry
  entries, never paraphrase reference images), model choice moved before compilation,
  compiled-preview HTML with second user confirmation, export_html --compilation.
  Upstream user waived the SKILL.md ≤3,000-char limit here (effect first).
- **0.32.0** — Image-gen routing decoupled (image-gen-routing.md; user picks the image
  model; unadapted model → read its official docs), top-level image_gen (target_model free
  string), storyboard[].refs_used provenance, shots[].panel_id as first-frame resolution
  key, validate_state Phase 7 soft warning for generated-but-unregistered panels.
  Measured arkcli channel facts are under Traps below.
- **0.32.1** — Schema script-section gaps closed (character_bible, synopsis, scene
  summary/emotional_curve/narrative_function, vfx.transitions[].to_scene nullable);
  naming unified to structure and scene_title/location/summary; stage count stated
  everywhere as "8 + 1 reserved". Not approved then and still open: video-side local
  channel live test, build_index G5 upgrade.
- **0.33.0** — Asset-ized reference/generated images: file_registry asset{asset_type
  character/product/key_shot/prop (reserved), asset_id char_/prod_/shot_/prop_,
  is_canonical ≤1 per asset, user photo outranks generated}; Phase 3.5 asset-generation
  gate (candidate list → user decides scope); validate_state asset soft check. Entries
  without an asset key resolve by legacy naming convention.
- **0.34.0** — Subtitles decoupled: top-level subtitles[] (panel primary mount, scene
  compatible; serif/sans, bottom/top/center, zh/en/bilingual; dialogue-derived default)
  plus model_compilation.subtitles[] burn-in spec. Rule: subtitles never enter the video
  prompt. SRT export left as a later option, still unbuilt. 0.36.1 added the
  validate_state subtitle-binding soft check (dangling panel_id, unbound count).
- **0.35.0 / 0.35.1** — Music/voice as optional decoupled routes: audio-gen-routing.md,
  routes R1 native / R2 external / R3 none / R4 mixed asked at end of Phase 5, top-level
  audio_gen, sound.narration object (8 parameters), asset_type audio; execution boundary
  is compile-instructions plus post-compile guidance only, with a commercial-licence
  line. Old sound names sfx_map / silence_strategy / reference_tracks abolished in docs
  (old test data not migrated). Adapter parameters below are document-verified, not
  live-tested.
- **0.36.0 / 0.36.1** — storyboard[].layout enum widened additively (extreme-wide,
  extreme-close-up, medium-close-up) to match the examples; validate_state gains the
  subtitle-binding soft check noted under 0.34.0.
- **0.36.2–0.36.7** — Repo surface: README rewritten bilingually (13 sections, 38 cases /
  6 roles / 8+1 phases), README.en.md added, MIT LICENSE © 2026 Jiang Yong Luo, GitHub
  About in Chinese｜English form; CI quality gate (.github/workflows/quality-gate.yml,
  Python 3.11: compileall, build_index --check --deps, example × schema Draft 2020-12
  with meta-schema self-check, deps pyyaml + jsonschema); project showcase gallery and
  self-contained previews under docs/preview/guangdong-slipper/ (storyboard, compilation
  preview, literary script, reference pull sheet, 3 rendered MP4s with GIF previews;
  rendered shots ordered before the showcase), .nojekyll, .gitignore exceptions for
  docs images/MP4s.
- **0.37.0 (2026-12-08)** — Downstream compiler rebuilt as three orthogonal layers
  (adapters × channels, thin hub; current shape in the main changelog), replacing the
  Seedance-2.0-hardcoded compiler. Added references/compilers/ and references/channels/,
  scripts validate_compilation.py and export_handoff.py, and export_html v0.5.0 as the
  interactive delivery console. Existing Seedance 2.0 projects needed no migration.
- **0.37.1** — Image-gen adapters updated from live use (Seedream 5.5 default, Nano Banana
  added; current facts in the main changelog); console × storyboard bidirectional
  linking and one-click copy payloads added; template {{#if}}/{{else}} duplication bug
  and renders/renders double-nesting fixed.
- **0.37.2** — Google Flow web rules measured and written back; google-flow-veo adapter
  raised to adapter_status measured (Web track measured, Veo API track document-verified).
  Facts in the main changelog.
- **0.37.3** — Flow S01 live render calibration: zero-question Flow chat instruction copy
  button beside the pure-English-prompt button, exact 3 credits/s billing, 3-attachment
  cap validation. Facts in the main changelog.

## Cases added, by release

One line each; the case files and INDEX.md hold the technique detail.

- Initial: BR2049 (Blade Runner 2049 — silence dialogue, single-source light, giant scale).
- 0.5.0: APPLE-WH (Welcome Home, space-warping single-shot illusion), NIKE-YCS (split-screen
  match geometry, 53 pairs), APPLE-DB (Don't Blink, density S-curve), COSMOS-L (natural-light
  CG revolution).
- 0.6.0: WKW-ML (In the Mood for Love — art film), WANDERING-E (Chinese hard sci-fi
  engineering aesthetic), PACIFIC-RIM (weight/inertia motion, Drift).
- 0.7.0: OLDSPICE-MAN (comedy, seamless verbal transitions), JOHNLEWIS-PENGUIN (90%
  accumulation → 5% release), SONY-BALLS (250k balls, zero CGI), VOLVO-SPLIT (product demo
  as performance).
- 0.8.0: HONDA-COG (84 parts, 606 takes, zero CGI), GUINNESS-SURFER (pure metaphor, black-
  and-white), APPLE-1984 (brand manifesto, one-time Super Bowl airing), IKEA-LAMP
  (anti-advertising reversal).
- 0.10.0: OKGO-TOM (music-video type opened; 4.2s stretched to 4min), PIPER (animation;
  no-dialogue growth, Foley as dialogue), KOYAANISQATSI (documentary; montage as argument).
  All 8 case types covered from here.
- 0.10.1: LOUVRE-MAP (cat ambassador, Paris→Shanghai dual-city, reflection/iris transitions;
  first case built from a downloaded video).
- 0.11.0: LJZ-COFFEE (miniature city, landmark symbolization, coffee colour system).
- 0.12.0: VOLCENGINE-FL (unbroken POV rollercoaster, cyber-guocháo).
- 0.13.0: BJIFF-SWIFT (film-within-film, swift POV over Beijing landmarks).
- 0.14.0: PUDONG-CAT (Wes Anderson symmetry, all-AI city-civility film, orange-cat POV).
- 0.15.0: IPHONE17PRO (manufacturing-process narrative, Unibody CGI, VP on camera).
- 0.16.0: MACBOOK-NEO (deconstruct-reassemble, price anchor, hands in ~40% of frame).
- 0.18.0: IPAD-AIR-M4 (product hidden inside scenes, occlusion transitions, purple anchor)
  and IPHONE-AIR (thinness as faith, levitation, chip-spotlight reveal) — a deliberate
  sacred-levitation vs lived-in contrast pair.
- 0.19.0: APPLE-FLASH (AirPods Pro 3 + MacBook Neo paired shorts merged into one case;
  music-driven, no narration, text overlay — the Apple "flash formula").
- 0.20.0: APPLE-EDUCATION (brand mission, product steps back, CGI parrots) and
  APPLE-EVENT-HIGHLIGHTS (pure information density, ~190 wpm, 46:1 compression) — a
  mission-vs-information contrast pair.
- 0.21.0: MACHINE-HALLUCINATION (experimental type; AI data sculpture, latent-space flight).
- 0.22.0: ACHROMA (AI full-pipeline narrative short; colour = hope metaphor).
- 0.23.0: NIO-10TH-LOGO (logo as narrative carrier, IO = 10).
- 0.24.0: CHANEL-NO5-FILM (first luxury case), COCA-COLA-HAPPINESS-FACTORY (first pure-CGI
  FMCG case), APPLE-EVENT-LOGO (logo as event brand, 17 style systems), PIXAR-LOGO (logo as
  character IP). Logo philosophy spectrum completed: NIO (narrative carrier) ↔ Apple
  (event brand) ↔ Pixar (character IP).

## Adapter specifics (0.37.0, beyond the main changelog)

- sand-magi2: native /v2/generations + /v1/assets, plus an Ark-compatible endpoint.
- kling: 2.5 / 3.0 / Omni / 4.0, camera_control as JSON.
- alibaba-wan: Wan 2.6 / 2.7+, I2V/R2V automatic sub-routing, characterN tags, Multi-Shot.
- minimax-hailuo: 15 official bracket camera-move terms, 1080P = 6s hard validation,
  S2V split.
- generic-agent: encodes measured WorkBuddy rules (motion-first prompts, priority
  channels).
- Example API commands in compiler docs use placeholder environment variables
  ($SAND_API_KEY etc.) — documentation only, not credentials.

## Audio adapters (0.35.1 — document-verified, not live-tested)

- MiniMax Music 3.0: POST https://api.minimax.cn/v1/music_generation, music-3.0 family
  (Token Plan / paid, RPM 120); prompt ≤2000 chars, lyrics with structure tags ≤3500
  (required unless instrumental), is_instrumental, lyrics_optimizer, audio_setting
  44100 / 256000 / mp3, output_format hex or url (24h). Availability warning recorded
  2026-09-29: from 2026-08-20 the paid API is closed to new users and the free interface
  stopped; alternatives are the MiniMax Audio product or the open MiniMax-Music3 model
  (Hugging Face / ModelScope).
- Volcano DoubaoVoice TTS: POST https://openspeech.bytedance.com/api/v3/tts/create,
  X-Api-Key auth, seed-audio-1.0 (16 languages, timeline control); text_prompt in three
  modes (plain text, reference audio @音频N ≤3, reference image ≤1); audio_config format /
  sample_rate / speech_rate / loudness_rate / pitch_rate / enable_subtitle (word-level
  timestamps); ≤120s per call; watermark and content-production info fields.

## Traps and measured quirks

- arkcli (Windows, v1.0.1, measured 2026-09-29, Seedream 4.5 era): reference images pass
  as `--input 'ref:file://D:/<forward-slash path>'` (two slashes + drive letter), single
  and dual reference verified. `@path` forms all fail (invalid port, unfixed in v1.0.1);
  `file:///` (three slashes) fails; `data:` fails. --size 2048x2048 floor ≈3.69M px;
  output is always named ark-gen.jpeg and must be renamed; the "AI生成" watermark cannot
  be removed (--watermark=false has no effect). Dry-run `validated: true` does not prove
  the command runs. `arkcli docs *` needs ARK_DOCS_MCP_URL configured. The video-side
  local channel was never live-tested.
- Paired shorts under a minute merge into one case efficiently (shared formula, not
  per-film repetition; 0.19.0). The H.264/AV1 and YouTube bot-check facts from the same
  release are in the main changelog.

## Deferred / never built

Phase 8, SRT export and the reserved prop asset_type are stated in the main changelog.
Also open:

- MiniMax Music and DoubaoVoice adapters: document-verified only, pending a live test
  before they can be marked measured.
- Veo API track of google-flow-veo: document-verified; only the Flow Web track is measured.
- build_index G5 upgrade and the video-side arkcli local-channel test: proposed, not
  approved (0.32.1).
- Whether "animation" becomes a scene type in SCENE_TYPES (distinct from the animation
  case type): undecided; PIXAR-LOGO's secondary_scene was set to studio-ad meanwhile
  (0.25.1).
