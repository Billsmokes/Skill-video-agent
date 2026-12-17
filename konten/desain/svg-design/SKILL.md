---
name: svg-design
description: "Hand-craft vector logos, mascots and brand assets as SVG code (no AI image generation), optimize with SVGO, render to PNG with resvg, and use Lucide icons. Use for Sribu contest entries, covers, brand assets, and whenever a logo, mascot or illustration is needed as clean vector. Contest-safe: designs are hand-written code, not generated images."
license: MIT
---

# SVG Design — hand-crafted vector (logo / mascot / brand)

> **Installed 2026-11-17 (audit: CLEAN) — svgo 4.1.0 + @resvg/resvg-js 2.6.2 + lucide-static 1.91.0, pinned. Updated 2026-12-14: lucide-static 1.88.0 → 1.91.0 (2,506 → 2,509 icons); 2026-12-08: 1.74.0 → 1.88.0; svgo + resvg-js still latest, unchanged.**
> `npm install --save-exact svgo@4.1.0 @resvg/resvg-js@2.6.2 lucide-static@1.91.0` in `~/workspace/custom-skills/desain/svg-design/`.
> svgo integrity `sha512-bkxnTg1kSU0guhIBmibA6UUhrQmPVA1XsQLN+ylCd+UWzbnLkySOcXpyk1mrl05f+pcaCx2eHb+sp6BgMZWX+Q==`; resvg-js `sha512-xBaJish5OeGmniDj9cW5PRa/PtmuVU3ziqrbr5xJj901ZDN4TosrVaNZpEiLZAxdfnhAe7uQ7QFWfjPe9d9K2Q==`; lucide-static `sha512-yAqxh8H5ZiXzJunysLy+DlCrzblmbtZEd/B2dGhgE//LKKpv1DO7FmyOdypiDYoNQjlqao1fY781tFzZsiBIzg==` (all verified via `npm view`).
> **Audit notes:** svgo (svg/svgo, 22.8k stars, MIT) is a pure SVG optimizer — parses SVG, applies plugins, no network, no file access beyond the input/output paths you pass. @resvg/resvg-js (Rust resvg renderer, MPL-2.0) loads only its local native `.node` binary — no network, no credential reads. lucide-static (lucide-icons/lucide, ~25k stars, ISC + some MIT Feather icons) is 2,509 raw SVG icon files — no code at all. None of the three has install scripts (no postinstall/preinstall). No eval, no `curl | bash`, no remote code. Safe.
> **Repos:** https://github.com/svg/svgo · https://github.com/RazrFalcon/resvg (resvg-js: https://github.com/thx/resvg-js) · https://github.com/lucide-icons/lucide

## Why this exists

Sribu design contests explicitly **ban AI-generated designs** (elimination). The only contest-safe way for an agent to design is to **write the SVG by hand** — every path, shape and colour chosen deliberately, like a designer in Illustrator, except the tool is code. This skill is the toolchain for that: author → optimize → render → view → fix.

## Workflow

1. **Write** the SVG by hand (see rules below). Keep a `viewBox` (e.g. `viewBox="0 0 512 512"`), use flat shapes, 2–4 colours.
2. **Optimize** (optional, for the master file): `node scripts/optimize.mjs design.svg` — keeps `viewBox`, prints before/after bytes.
3. **Render** to PNG for viewing/submission: `node scripts/render.mjs design.svg design.png --width 1024` (add `--background #FFFFFF` for a white-bg export; default is transparent).
4. **View** the PNG yourself (`muse.read` on the file) and fix flaws — overlaps, broken paths, unreadable text — before calling it done. Never submit an unseen render.

## Scripts — `~/workspace/custom-skills/desain/svg-design/scripts/`

- `render.mjs in.svg out.png [--width N] [--background #RRGGBB|transparent]` — SVG → PNG via resvg-js. Text renders with system fonts (Noto Sans/Serif on this VM).
- `optimize.mjs in.svg [out.svg] [--multipass]` — SVGO `preset-default` (in SVGO v4 this preset does **not** strip `viewBox`, so the master keeps it; do not add a `removeViewBox` override — v4 warns).

## Lucide icons — `node_modules/lucide-static/icons/*.svg` (2,509 files)

- Browse by name: `ls node_modules/lucide-static/icons/ | grep -i sun` (e.g. `sun.svg`, `leaf.svg`, `cup-soda.svg`).
- To inline an icon into a logo: open the icon SVG, copy its inner `<path>`/`<circle>` elements into your SVG, set `stroke`/`fill` to your palette colour. Lucide icons are 24×24, 2px stroke, `stroke="currentColor"` — replace `currentColor` with a hex colour.
- **No brand logos in Lucide** (removed in v1 for trademark reasons). For brand marks use Simple Icons (CC0, `simple-icons` on npm) instead.
- Keep the ISC licence notice if you redistribute the icon files themselves; inlining a path into your own design is normal use.

## Rules

- **Hand-write every path.** No AI image generator, no stock, no clip-art, no tracing of someone else's logo. If a shape is hard, simplify it — a clean simple mark beats a messy ambitious one.
- **Flat first.** Solid fills, 2–4 colours, no gradients in the primary mark (gradients break at small sizes and in 1-colour use). A gradient may appear only as a secondary background variant.
- **Test at 3 sizes:** render at 1024px (detail), 256px (app icon), 64px (favicon). If it is unreadable at 64px, simplify.
- **1-colour test:** render a version with every fill set to black on white. If the mark still reads, it is a real logo.
- **Text:** spell brand names letter-by-letter and re-read them before rendering (typo = elimination on Sribu). Prefer converting wordmark text to paths for final deliverables; `<text>` is fine for previews (renders in Noto Sans).
- **Keep the master SVG.** The `.svg` is the deliverable; PNG is just the preview/export. Optimize the master, never the export.
- **Never claim a design is "AI-generated" and never submit AI-generated images to a contest that bans them.** This skill is the contest-safe path.

## Palettes (proven starters — full recipes in `references/logo-mascot-checklist.md`)

- Premium beverage: deep green `#1B4332` + cream `#FFF8E7` + gold `#C9A227`.
- Agriculture / fertilizer: leaf `#2F6F4F` + soil `#8B5E3C` + sun `#FFC93C`.
- Desa Seblak warm: paper `#FFF6E0` + ink `#111111` + orange `#E8590C` + navy `#2B4C7E`.

## Smoke test, verified 2026-11-17

Test mark (sun over a cup + "BIGDAY" text): `optimize.mjs` + `render.mjs --width 1024` both ran clean; PNG visually verified (sun, cup, wordmark all present and readable). Proofs: `~/workspace/imagine_media/svg-design-test/test-mark.png` (+ `test-mark.svg` before/after optimize).
