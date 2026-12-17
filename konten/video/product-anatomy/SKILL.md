---
name: product-anatomy
description: "Product anatomy videos — show what's inside an object and what it's made of (exploded view, cutaway/cross-section, X-ray ghost shell, leader-line labels). Three tools, pick by look: Blender explode_labels for the clean-3D reference style, Anatomy Reveal for ink-on-paper isometric, Breakdown for a dark-studio phone teardown. Use when someone asks for a product video, a teardown, \"what's inside\", or an anatomy/exploded view of an object."
license: MIT
---

# Product Anatomy

## Reference style (Bisa Otomotif TV, "Cara Kerja Karburator", analysed 17 Nov 2026)

Clean 3D render, light-grey studio background, exploded view + leader-line
labels, transparent cross-section, colour-coded flows (blue = air, orange =
fuel), animated gauges, one everyday analogy per hard idea (straw in a glass,
toilet float). ~2 min, ~11 beats, 25.3K likes. This is the house style for
product videos: **real 3D, not a slideshow; every part named; every flow
coloured; one analogy per idea.**

First demo: shoe anatomy ("Anatomi Sepatu").

## Pick the tool by look

| Look | Tool | When |
|---|---|---|
| Clean 3D, light-grey studio, exploded + labels, ghost shell | `tools/product-anatomy/explode_labels.py` (Blender 4.0.2 EEVEE) | Default for product videos — matches the reference style exactly |
| Ink-on-paper isometric figure, white paper bg, interactive page + film | `anatomy-reveal` skill | Crafted/drawn look; any object rebuilt from real dimensions; silent film (add VO in finishing) |
| Dark studio, 3D phone, 6 labelled layers, lock-screen detail | `breakdown` skill | Flat layered devices only (phone/tablet/laptop lid/wallet/smartwatch) |

## Blender path (default) — `tools/product-anatomy/explode_labels.py`

Own code (17 Nov 2026), pure bpy, no network. Import it in a build script:

```python
import sys; sys.path.append("/home/hatch/workspace/tools/product-anatomy")
from explode_labels import explode, ghost, add_label, studio_setup, solid_material
```

- `studio_setup(target=(0,0,0.5))` — light-grey world, sun + fill, 9:16 camera 540×960, EEVEE 16 samples, soft shadows/GTAO/SSR/bloom off.
- `explode(parts, direction='Z', distance=1.2, start=24, span=48, stagger=6, directions=None)` — keyframed, staggered, eased (smoothstep via BEZIER keys). `directions` overrides per-part vectors. `'RADIAL'` spreads away from the centroid on XY.
- `ghost(obj, opacity=0.15)` — transparent shell (X-ray) revealing internals.
- `add_label(part, text, side='R'|'L')` — leader line from the part's side surface + text in a side column. **Call it after `frame_set()` to the exploded frame** — it reads the part's evaluated position, so labels track the exploded pose.
- `solid_material(name, rgb, roughness=0.55)` — flat colour-coded parts.

**9:16 camera lesson (learned the hard way, 17 Nov):** portrait renders narrow
the horizontal FOV (sensor fit AUTO), so a 50 mm lens crops the side label
columns. `studio_setup` uses a **28 mm lens** and a mild 3/4 angle
(`cam_dist*0.3, -cam_dist, 1.6`) with labels at x=±1.05, size 0.16 — all four
labels fit. Do not "fix" it back to 50 mm.

**Cutaway / cross-section (no add-on needed):** for a true section, either
`ghost()` the shell (X-ray, keeps everything), or bisect in a build script:
`bpy.ops.mesh.bisect(plane_co=(0,0,0), plane_no=(1,0,0), use_fill=True,
clear_inner=True)` — the free add-ons found (Cut Plane, Section Cut) are
interactive-only and need Blender 4.5+, so script the bisect instead.
Colour-code flows with distinct materials (blue air / orange fuel) and animate
a small emissive sphere along a curve for the flow.

**Smoke test:** `~/workspace/imagine_media/product-anatomy-test/explode-frame.png`
— 4-part stack (OUTSOLE/MIDSOLE/UPPER/INSOLE), exploded at frame 60, all labels
visible. Re-run: `blender -b --python tools/product-anatomy/explode_labels.py -- --test --frame 60 --out <png>`.
If it fails with `Couldn't open libEGL.so.1`, reinstall:
`apt-get install -y libegl1 libgl1 libglx-mesa0 libegl-mesa0` (VM replacements
wipe it; EGL warnings during the render are benign).

## Anatomy Reveal path — `anatomy-reveal` skill

Read `~/workspace/custom-skills/anatomy-reveal/SKILL.md` (VM notes at the top).
Object = many small convex parts built from real dimensions; film = 9:16 MP4,
3–60 s, 30 fps, motion blur, white paper look. **Costs:** a Hero object is
2–4 h of agent modelling + ~1 h film; render ~2 min per second of film — run
in background with `nice -n 10`. Needs `CHROME_PATH` (Playwright Chromium) and
`MAGICK=convert`. Film is silent — add VO + music in ffmpeg finishing
(`amix normalize=0`, mean ≈ −26.8 dB / peak ≈ −5.2 dB).

## Breakdown path — `breakdown` skill

Read `~/workspace/custom-skills/video/breakdown/SKILL.md`. Spec JSON → 4.2 s phone
clip (1080×1920) via `python3 skills/breakdown/build.py <spec.json>`.
Max 6 labels, flat layered objects only. Render ~1.5 min; HyperFrames pinned
at 0.8.34 by the kit — do not upgrade the pin.

## Video assembly (all three paths)

The tools above make the **visuals only**. Finish like any other short:
VO (avocado; Indonesian Shorts = `vg_id_m22`, long-form = `vg_id_m27`) +
full karaoke captions (KaraokeTrack) + Scott Buckley CC-BY bed 0.22–0.25 +
`amix normalize=0`. QA with the ffmpeg-skill (`check.py --platform shorts
--lufs -24`, `look.py` contact sheet, xcorr 0.000 s for sync).
