---
name: breakdown
description: Makes a 3D exploded-view animation for a reel. A phone floats on a dark studio backdrop, comes apart layer by layer (glass, screen, frame, board and battery, back), and each part gets a thin leader line and a label. Use when someone asks for an exploded view, a "what's inside" teardown or a labelled 3D breakdown of a device.
license: MIT
---

# Breakdown (phone teardown)

Full skill: `skills/breakdown/SKILL.md` — read it before building. It renders with
WebGL in headless Chrome via HyperFrames. One spec = one 4.2 s clip (1080×1920, 30 fps).

## Usage

1. Write a spec JSON (6 labels max, top layer first):
   `{"title": "Phone", "subtitle": "Exploded view", "labels": [["Cover glass", "toughened · 0.6 mm"], ["OLED display", "6.3 in · 120 Hz"], ["Titanium frame", "grade 5 · 7.8 mm"], ["Logic board", "3 nm chip · 8 GB"], ["Battery", "3,582 mAh"], ["Back glass", "matte · magnet ring"]], "time": "9:41", "date": "Saturday 1 November", "accent": "#F08A5D"}`
2. `python3 skills/breakdown/build.py <spec.json> [--snap 1.0,3.8]` → `<spec>.mp4` + `<spec>.sheet.jpg`.
3. Check the sheet: every label sits right of the phone, inside the red frame, numbers 01–06 top to bottom.

## VM notes (this machine, 17 Nov 2026 — read first)

- **Layout is upstream's:** `skills/breakdown/` (SKILL.md, build.py, template.html) + `kit/` (anim.py, fonts, setup.sh). `build.py` finds the kit as `skills/breakdown/../../kit` — do not flatten the layout.
- **One-time setup:** `cd kit && npm install --no-audit --no-fund` (three, playwright, fontsource) + `curl -fsSL https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js -o kit/vendor/gsap.min.js`. Do NOT run `kit/setup.sh` in full: it would `npx playwright install chromium` (we already have Playwright Chromium) and its `--voice` path downloads ~1 GB of models we don't need (we use avocado TTS + faster-whisper).
- **HyperFrames pin:** upstream `kit/anim.py` pinned `hyperframes@0.8.34`, but that binary **exits 1 silently on this VM** (verified 17 Nov 2026: `--version` prints nothing, exit 1). Patched in our copy to **`hyperframes@0.10.22`** (was 0.9.59; re-pinned 8 Dec 2026 after a verified end-to-end render: 126/126 frames, 2m49s, ~3x faster) — verified rendering the phone clip end-to-end. If a future version breaks, re-pin to the newest version that renders.
- **TMPDIR:** always run with `TMPDIR=$PWD/.tmp` — HyperFrames refuses the 512 MB /tmp tmpfs ("Low disk space, 0.5 GB free").
- **Permissions (17 Nov 2026; recurred after VM replacement, re-fixed 8 Dec 2026):** HyperFrames refuses group-writable cache parents, so `chmod go-w ~/.cache` and `chmod go-w /home/hatch` were applied (both were `2770`/`drwxrws`). Revert with `chmod g+w` if the platform ever complains. After the fix it downloaded its chrome-headless-shell (~339 MB) into `~/.cache/hyperframes` — a cache, re-downloadable after a VM replacement.
- **Render:** ~8.5 min for the 4.2 s phone clip on this CPU-only VM (software-GL capture dominates; the skill's "1.5 min" is for a fast machine). The `sub_timeline_readiness_timeout` warning is normal — the template has no `window.__timelines` registration. **Patched 17 Nov 2026:** `data-no-timeline` added to the root `<div>` in `skills/breakdown/template.html`, which skips the 45 s poll on every render. A `hyperframes lint` warning appears on the template — the render continues anyway.
- **Scope:** only flat, layered objects (phone, tablet, laptop lid, card wallet, smartwatch), max 6 labels. For another object, copy `template.html` next to the spec, add `"template": "template.html"` to the spec, and edit the `slab()` layers — see the "Another object" section in `skills/breakdown/SKILL.md`.
- **Audit (17 Nov 2026):** `build.py` + `kit/anim.py` are CLEAN (stdlib + ffmpeg + npx only, no network, no credentials, no eval). Network happens only in the documented one-time setup (npm, cdnjs GSAP, HyperFrames download).
- **Smoke test (this VM):** default phone spec rendered end-to-end — see `~/workspace/imagine_media/breakdown-test/phone.mp4` + `phone.sheet.jpg`.
