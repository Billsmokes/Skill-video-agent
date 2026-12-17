---
name: open-peeps
description: Compose Open Peeps CC0 hand-drawn characters from a seed (deterministic mix-and-match heads, hair, faces, bodies, accessories). Use for character reference, mascot ideation, covers, stickers, avatars and brand illustrations — NOT for submitting raw kit characters to design contests.
license: MIT
---

# Open Peeps — CC0 hand-drawn character kit (seeded composition)

> **Installed 2026-11-17 (audit: CLEAN) — @dicebear/core 9.4.3 + @dicebear/open-peeps 9.4.3, pinned. Updated 2026-12-14: style 9.4.2 → 9.4.3 (now the npm `latest` tag — the 8 Dec tag anomaly resolved); 2026-12-08: core 9.0.1 → 9.4.3 (latest 9.x; core 11.x is NOT compatible — style peer-requires `@dicebear/core ^9.0.0`).**
> `npm install --save-exact @dicebear/core@9.4.3 @dicebear/open-peeps@9.4.3` in `~/workspace/custom-skills/desain/open-peeps/`.
> core integrity `sha512-9ITrQI57k3p5hKuU8HZJ1d0kPdrmTKEJDOdlKQ8CpaChbtmnD1R+dtWmNz5IesYThXM8F64pJ0ZvJ2rsY8Hciw==`; style `sha512-jv2hZPQ25/r+aFm0bf7omEUMFUy1JoSMr2luGdTnSBmefaIFD9vjCOxIyBjvY9f5SBTqwVgqhED/lJyo+n2NKQ==` (verified via `npm view`). Core 9.4.3 matches the style's peer requirement `@dicebear/core ^9.0.0` — do NOT mix with core 10.x/11.x.
> **Audit notes:** DiceBear core (MIT) + open-peeps style (MIT code; the artwork itself is CC0 1.0 by Pablo Stanley, https://www.openpeeps.com/). Pure local composition — a seed picks parts from the bundled SVG library, no network, no file access beyond the output path, no eval, no credential reads, no install scripts. The full library download lives on openpeeps.com (Gumroad); this install uses DiceBear's npm packaging of the same CC0 art. Safe.
> **Sources:** https://www.openpeeps.com/ · https://github.com/dicebear/dicebear

## What it is

Open Peeps is a hand-drawn vector character library that works like building blocks: heads, hair, faces, expressions, bodies, clothing and accessories mix and match into 584,688+ possible characters. Every character is **deterministic from its seed** — same seed = same character. The style is sketchy hand-drawn outlines, half-body, friendly and diverse.

## Usage

```bash
# one character, transparent background
node scripts/compose.mjs --seed Billsmoke --out peep-billsmoke.svg
# with a background colour (hex, no #)
node scripts/compose.mjs --seed AnakDesa --out peep-anak.svg --background FFF6E0
# render the SVG to PNG with the svg-design skill
node ../svg-design/scripts/render.mjs peep-billsmoke.svg peep-billsmoke.png --width 1024
```

Seeds are free text — use a meaningful name per character (e.g. the person's name or role) so the same character can be regenerated later. A different seed = a different random character; there is no direct "pick this hair" option in the CLI — if you need a specific part, edit the generated SVG by hand or use the full library from openpeeps.com in Figma. **Note: default background is BLACK** — always pass `--background FFF6E0` (or another light hex) for light-background use; `transparent` is not supported by the style, use a hex colour.

## Rules

- **NEVER submit a raw Open Peeps character to a design contest.** It is a public kit — judges will recognise it and it reads as unoriginal (and some briefs treat kit/template work as off-brief). Use it for **reference, ideation, and non-contest assets**: video covers, stickers, avatars, brand illustrations, storyboards, placeholder characters while a custom mascot is drawn.
- **Transform substantially if a kit part inspires a deliverable.** Redraw the idea in your own hand-written SVG (see `svg-design` skill) rather than shipping the kit part as-is.
- **CC0 means no attribution required** — you may copy, modify, distribute and use commercially without permission. Still, do not claim you drew the kit art yourself.
- Characters are half-body by design (head + torso). For full-body scenes, compose the character and draw the rest (legs, scene) around it in hand-written SVG.

## Smoke test, verified 2026-11-17

Seeds `Billsmoke` and `AnakDesa` composed to SVG and rendered to PNG; both visually verified (hand-drawn face + hair + body present, sketchy outline style intact). Proofs: `~/workspace/imagine_media/svg-design-test/peep-billsmoke.png`, `peep-anakdesa.png`.
