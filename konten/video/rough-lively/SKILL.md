---
name: rough-lively
description: Make Remotion stickman scenes feel hand-drawn and alive with rough.js sketch strokes and perfect-freehand tapered strokes. Use when a scene looks too clean/vector-stiff, for props, signs, ground, sun, books, speed lines, hair and cloth, and whenever the user says characters or scenes feel "kaku" (stiff). Also for "garis tangan", "boil", "sketsa", "lively", "hirup". Complements the existing feTurbulence boil filter (BoilDefs) — that wobbles character lines, this gives the same treatment to environment and props. Do NOT use for the character rig itself (TukangBase stays as-is).
license: MIT
---

# Rough + Lively — hand-drawn sketch strokes for Desa Seblak

> **Installed 2026-11-17 (audit: CLEAN) — roughjs 4.6.6 + perfect-freehand 1.2.3, pinned.**
> `npm install --save-exact roughjs@4.6.6 perfect-freehand@1.2.3` in `~/workspace/stickman-story/`.
> roughjs integrity `sha512-ZUz/69+SYpFN/g/lUlo2FXcIjRkSu3nDarreVdGGndHEBJ6cXPdKguS8JGxwj5HA5xIbVKSmLgr5b3AWxtRfvQ==` (verified via `npm view`); perfect-freehand integrity `sha512-bHZSfqDHGNlPpgH2yxXgPHlQSPpEbo+qg7li0M78J9vNAi2yjwLeA4x79BEQhX44lEWpCLSFCeRZwpw0niiXPA==` (verified via `npm view`).
> **Audit notes:** both are pure geometry libraries — zero dependencies, no network, no file/credential access, no eval, no remote code. rough.js (rough-stuff/rough, 21,389 stars, MIT) draws deterministic sketch strokes from a seed; perfect-freehand (steveruizok, MIT, the stroke engine behind tldraw) turns point lists into tapered stroke polygons. No installers, no postinstall scripts. Safe.
> **Repo:** https://github.com/rough-stuff/rough · https://github.com/steveruizok/perfect-freehand

## Why this exists

Our rig lines are mathematically perfect, which reads as stiff and "vector-clean". Alan Becker's stickmen feel alive partly because every line is a hand-drawn brush stroke with slight wobble. rough.js gives us that wobble **deterministically**: same seed + same frame = same pixels, so renders are reproducible and there is no flicker. A stroke whose seed steps every 3 frames "boils" exactly like hand-drawn animation — the same convention the project already uses for the character boil filter (`BoilDefs` in `src/components/survival/defs.tsx`, feTurbulence seed steps every 3 frames).

## Components — `src/components/lively/RoughStroke.tsx` (new files only, no existing file touched)

- `RoughLine / RoughCircle / RoughEllipse / RoughRect / RoughPolyline` — sketchy strokes. Props: coordinates + `seed`, `stroke`, `strokeWidth`, `roughness` (default 1), `bowing`, `fill`, `fillStyle` (`hachure` | `solid` | `cross-hatch` | `dots` | `zigzag` | `sunburst`), `fillWeight`, `hachureGap`, `opacity`.
- `FreehandStroke` — tapered pressure stroke from a point list. Props: `points` ([x,y] or [x,y,pressure]), `size`, `thinning`, `smoothing`, `streamline`, `fill`, `opacity`. Use for hair strands, cloth folds, speed lines, motion smears, dust trails.
- `boilSeed(frame, every = 3)` — `Math.floor(frame / every)`. Pass `seed={boilSeed(frame)}` to boil a stroke; pass a FIXED seed for a stroke that must stay still.
- `opsToPath(sets)` — converts rough.js ops to an SVG path `d` (move/lineTo/bcurveTo). The components use `RoughGenerator` directly (DOM-free, works in `remotion still` / Lambda) — never `rough.svg()`, which needs a DOM element.

```tsx
import {boilSeed, RoughCircle, RoughLine, RoughRect, FreehandStroke} from "../lively/RoughStroke";
const frame = useCurrentFrame();
// boiling sun (seed steps every 3 frames) + still sign frame (fixed seed)
<RoughCircle cx={880} cy={300} d={170} seed={boilSeed(frame)} stroke="#B7791F" strokeWidth={5}
  fill="#FFC93C" fillStyle="hachure" hachureGap={10} />
<RoughRect x={190} y={560} w={700} h={170} seed={11} stroke="#111" strokeWidth={6} fill="#FFFDF5" />
// tapered speed lines trailing a walker
<FreehandStroke points={[[x-90, 1290], [x-210, 1280], [x-320, 1292]]} size={14} fill="#8A8378" />
```

## QA composition — `src/components/lively/LivelyTest.tsx` (registered as `LivelyTest` in Root.tsx)

90 frames, 1080×1920: walking TukangBase (helmet, happy → determined at f45) + boiling rough sun/sign/ground + still clouds/books + freehand speed lines. **Smoke test, verified 2026-11-17:** `npx remotion still src/index.ts LivelyTest --frame=45 --output <png>` renders 1080×1920; frame 45 visually verified (sketch sun with hachure fill, sign, books, walker, speed lines all present). Boil proof (frame 45 vs 48, seeds 15 vs 16): ground line 956/8000 px changed, sun 5,973 px changed, sign border 2,555 px changed — while the fixed-seed cloud control changed **exactly 0 px**. Deterministic where it must be, boiling where it should be. Proofs: `~/workspace/imagine_media/lively-test/lively-test-frame45.png`, `lively-test-frame48.png`. `npm run typecheck` clean.

## Rules

- **Boil only what should move.** Ground, sun, sign frames, props: `boilSeed(frame)`. Anything the eye tracks as "still" (clouds, books, furniture): fixed seed — a boiling bookshelf reads as a bug, not life.
- **One boil rhythm per scene.** Default every 3 frames (matches BoilDefs). Do not mix 2f and 3f boils in one scene.
- **Roughness is a spice, not the meal.** Default roughness 1; go above 1.5 only for deliberately messy props (cracked wall, old wood). Character-adjacent props stay ≤ 1 so the rig still reads as the hero.
- **Keep fills flat + warm.** Desa Seblak palette: paper `#FFF6E0`, ink `#111111`, sun `#FFC93C`, orange `#E8590C`, brick `#C65D3A`, leaf `#2F6F4F`, navy `#2B4C7E`. Hachure fill for the sun and highlights; solid for the rest.
- **Never draw the character with rough.js.** The rig (TukangBase) keeps its clean thick lines + BoilDefs filter. Rough strokes are for everything AROUND the character.

## ATM — Amati, Tiru, Modifikasi (from the 2026-11-17 study)

**AMATI — references observed:**
- **Alan Becker (Animator vs. Animation):** pose-to-pose with 3 frames per pose + in-betweens; squash & stretch through the WHOLE pose (knees bend, back curls, arms pull in — never a single limb in isolation); anticipation = small opposite move first, hold the wind-up a few frames; follow-through/overlapping action (limbs settle after the body stops); every line is a brush stroke with visible wobble — the wobble is part of the charm, not a defect.
- **Evan Kennedy walk-cycle playbook:** swap rig (draw parts once, code picks/places/turns — never redraws); feet LOCKED (planted shoe pivots heel→toe, never slides); hip bob + slight lean + head nod; far arm lags 3 frames and bows half as much; gloves flop (follow the arm, lean 1/3, lag a few frames); far limbs are pre-darkened copies; face = 3/4 head, mouth edits pasted on the nose-aligned region only; blinks are code-drawn eyelids over eye whites. Measured: eye-white area spread ≤1%, knee/wrist swap pop ≤7 px, limb stretch 0.94–1.05, shoe sink 0.
- **How Come? / Gimana Kalau (3D + motion-graphics explainers):** the liveliness is not the character alone — it is depth: a warm lit background, a darker foreground edge, dust/particles drifting, rim light on the character, and the camera ALWAYS creeping (never a locked frame).

**TIRU — techniques adopted (not raw copies):**
- Line boil via seeded wobble (rough.js here; feTurbulence BoilDefs on the rig) — the hand-drawn feel.
- Tapered secondary-motion strokes (perfect-freehand) — speed lines, hair, cloth.
- Planted feet + bob + lean + far-limb lag (already in `tukangWalkPose` + video-studio rules; this skill adds the visual layer around it).
- Layered depth: foreground / midground / background with parallax (`Camera2D` + `Layer depth`), contact shadow under feet (already in TukangBase), rim light via a lighter stroke on the lit side.

**MODIFIKASI — Desa Seblak adaptations:**
- Palette stays warm village paper (`#FFF6E0` sky, `#E8D9B0` earth) with the tukang orange `#E8590C` as the hero colour — no Becker white-void, no How Come? dark studio.
- Props are village objects: library sign, books, warung crates, sawah fences — sketched with RoughRect/RoughLine, never imported clip-art.
- Atmosphere = morning light + drifting dust + birds as two-stroke freehand marks; evening scenes shift the sky gradient to dusk `#5C4033` and warm the sun to `#FF8C1A`.
- Prove on **Ep 20 Perpustakaan Desa** first: library exterior with the rough sign + books + walking tukang, then decide whether to roll the treatment into every episode.
