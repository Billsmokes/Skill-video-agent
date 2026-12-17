---
name: blender
description: Drive Blender directly from an agent through the MCP for Blender server (inspect a live scene, change objects/materials/lights/cameras, run Blender Python, take viewport screenshots) and render headless with blender -b (Blender 4.0.2 EEVEE, fast on this CPU-only VM). Use when building 3D scenes, character animation, or rendered video, or in any project that mentions Blender. Also for "kontrol Blender langsung", "cek scene Blender", "perbaiki scene 3D", "Blender MCP". Final renders still go through blender -b scripts; MCP is the iteration loop. Do NOT use generate_3d, generate_gaussian_world, generate_image or generate_video (paid API keys / Premium credits).
license: GPL-3.0-or-later
---

# Blender — MCP live control + headless render

Blender (blender/blender, GPL-2.0-or-later, ~22.0k stars on the official mirror) — free and open-source 3D creation suite: modeling, rigging, animation, simulation, rendering (EEVEE/Cycles), video editing. Repo (official mirror): https://github.com/blender/blender — site: https://www.blender.org

> **Installed 2026-11-17 (audit: CLEAN) — mcp-for-blender 2.5.0, pinned (upgraded 8 Dec 2026, audit CLEAN).**
> PyPI wheel `mcp_for_blender-2.5.0-py3-none-any.whl`, sha256 `920a31d3b734cd33bfe61c2c69a1b9e608e7722099af7840ad4c6d3de25dd757` (verified against the PyPI registry JSON; uploaded 4 Dec 2026). Venv `~/workspace/blender-mcp-venv` (Python 3.12, `mcp 1.30.0`, `httpx 0.28.1` — deps unchanged, no rebuild needed). Addon `~/.config/blender/4.0/scripts/addons/blender_mcp.py` (+ 5.3 copy, both protocol 18). License **GPL-3.0-or-later** (from 2.4.0; private use unaffected). Protocol **18** — server 2.5.0 will not talk to the old 2.3.0 addon. Audit: `~/workspace/custom-skills-update-2026-12-08-blender-audit.md`.
> **Audit notes:** telemetry is opt-in and consent-gated; `DISABLE_TELEMETRY=true` kills even the minimal anonymous ping. Safe mode `BLENDER_MCP_SAFE_MODE=1` validates executed code and blocks file, network and subprocess access; normal `bpy` modelling still works (verified). The addon only talks to third-party APIs (Poly Haven, Sketchfab, Poly Pizza, Meshy, Tripo, Hyper3D, World Labs, fal.ai) when those tools are invoked, and only with API keys you set; we set none. It runs arbitrary Python sent by the MCP client inside Blender by design, so keep the socket on localhost and keep safe mode on. Safe mode tightened in 2.5.0 (blocks `use_scripts=True` on file-load operators, refuses `read_factory_settings`). New `premium_machine_id()` (SHA-256 of OS machine-id) is dormant — only sent on Premium activation, and we hold no Premium license. The addon checks api.github.com for updates 5 s after start; harmless. Never run its `curl | bash` one-line installer; the pip install above is the install.

## Versi & render — baca dulu, ini yang paling sering salah

- **ALREADY INSTALLED — do NOT reinstall. Do NOT clone the Blender repo (huge);** download releases from blender.org if a newer version is ever needed.
- **Jalur render yang dipakai: `~/workspace/blender-4.0.2-linux-x64/blender` (Blender 4.0.2, EEVEE).** Juga ada `~/workspace/blender-5.3/blender` (5.3.0).
- **Catatan versi EEVEE (diukur di VM CPU-only ini):**
  - **Blender 5.3 EEVEE SANGAT lambat — JANGAN dipakai untuk render EEVEE:** 13+ menit/frame pada 1080x1920 (satu frame pun tidak pernah selesai); ~44 detik/frame pada 540x960. Nama engine di 5.3 tetap `BLENDER_EEVEE` (nama `BLENDER_EEVEE_NEXT` sudah dihapus; 5.3 hanya punya `BLENDER_EEVEE`, `BLENDER_WORKBENCH`, `CYCLES`). API 5.3 berbeda (tidak ada `use_soft_shadows`, tidak ada `action.fcurves`) — lindungi dengan hasattr/try-except bila skrip harus jalan di 5.3.
  - **Blender 4.0.2 EEVEE yang dipakai render — cepat:** ~4–5 detik/frame pada 540x960 dengan `taa_render_samples=16`, `use_soft_shadows=False`, `use_gtao=False`, `use_ssr=False`, `use_bloom=False`. Render pada setengah resolusi (540x960) lalu upscale ke 1080x1920 dengan ffmpeg.
- **Jika EEVEE gagal dengan `Couldn't open libEGL.so.1`:** install ulang via apt: `libegl1 libgl1 libglx-mesa0 libegl-mesa0` (bila `apt-get update` macet >10 menit pada mirror `mirror.cogentco.com` di `/etc/apt/sources.list.d/ubuntu.sources`, hapus URI cogentco itu dan sisakan arsip azure — lihat `~/AGENTS.md`). libEGL bawaan Chromium TIDAK bisa dipakai (tidak ada `eglGetDisplay`).
- **Aturan rig:** parent semua bagian ke sebuah empty yang TIDAK di-scale sebagai rig root; jangan pernah parent pivot/empty ke mesh yang di-scale (scale parent mendistorsi posisi child). Jangan menimpa scale radius dengan `obj.scale = (1.0, 1.0, 0.75)` — kalikan dengan radius, mis. `(r, r, r*0.75)`.
- Untuk gaya animasi lain di mesin ini, lihat `blender-claymation` (tampilan claymation) dan skill `video-studio`.

## `blender -b` — render headless via command line

MCP hanya untuk inspeksi dan perbaikan; scene yang sudah jadi selalu di-render dengan cara ini (bukan lewat MCP):

```bash
# Render satu frame
~/workspace/blender-4.0.2-linux-x64/blender -b file.blend -o /path/out -f 1
# Render rentang frame
~/workspace/blender-4.0.2-linux-x64/blender -b file.blend -o /path/out -s 1 -e 192 -a
# Render dengan skrip Python (setting scene, EEVEE, kamera, dsb.)
~/workspace/blender-4.0.2-linux-x64/blender -b --python render_scene.py
```

- Selalu pakai Blender **4.0.2** untuk render EEVEE (lihat catatan versi di atas — 5.3 terlalu lambat di VM ini).
- Setting EEVEE cepat (540x960, terukur ~4–5 detik/frame): `taa_render_samples=16`, `use_soft_shadows=False`, `use_gtao=False`, `use_ssr=False`, `use_bloom=False`. Render di 540x960, lalu upscale ke 1080x1920 dengan ffmpeg.
- Detail lengkap setting render ada di `~/AGENTS.md` (§ Blender).

## VM quirks (MCP) — read first, they will bite you

- **Blender 4.0.2 lives at `~/workspace/blender-4.0.2-linux-x64/blender`.** `mcp-for-blender install-addon` discovers the **5.3** config dir, not 4.0. The addon was copied by hand to `~/.config/blender/4.0/scripts/addons/blender_mcp.py`. If you reinstall, copy it again. (2.5.0: also copied to the 5.3 dir — the server warns about the outdated 5.3 addon otherwise.)
- **The addon REFUSES to start its socket server in `blender -b` background mode** (it prints "cannot start server in background mode — commands would never execute"). Run Blender as a GUI under a virtual display: `xvfb-run -a` (Xvfb is already installed). A `--python` script that only enables the addon is enough; the auto-start timer fires 0.5 s later and the server listens on `127.0.0.1:9876`.
- **Headless `-b` is still the render path.** MCP is for inspection and fixes. A finished scene is rendered the usual way (`blender -b file.blend -o out -f N`).
- **Socket protocol** (no MCP client needed for a quick check): TCP JSON, one command per connection, e.g. `{"type": "get_scene_info"}` or `{"type": "execute_code", "code": "..."}`. Response is a single JSON object.
- **Tools (12, measured 2026-12-08 — the repo page claims 31, the server lists 12):** `get_addon_status`, `get_scene_info`, `execute_blender_code`, `look`, `search_assets`, `import_asset`, `generate_3d`, `generate_gaussian_world`, `generate_image`, `generate_video`, `record_trajectory_feedback`, `disable_telemetry`. `generate_3d` / `generate_gaussian_world` / `generate_image` / `generate_video` need paid API keys or Premium credits — do not call them. `search_assets` / `import_asset` use Poly Haven (free, no key) for HDRI, textures and models.

## Loop

1. Start Blender under Xvfb with the addon enabled:
   `xvfb-run -a ~/workspace/blender-4.0.2-linux-x64/blender --python <script>` where the script is just `import addon_utils; addon_utils.enable("blender_mcp")`. Blender stays open; wait ~10 s for the GUI to come up (slower while another render is using the CPU).
2. Talk to it through the MCP server (stdio, from the venv):
   `~/workspace/blender-mcp-venv/bin/python ~/workspace/custom-connectors/custom.blender-mcp/bin/blender_mcp_client.py list-tools`
   `~/workspace/blender-mcp-venv/bin/python ~/workspace/custom-connectors/custom.blender-mcp/bin/blender_mcp_client.py call-tool get_scene_info '{}'`
   `~/workspace/blender-mcp-venv/bin/python ~/workspace/custom-connectors/custom.blender-mcp/bin/blender_mcp_client.py call-tool execute_blender_code '{"code": "import bpy\nbpy.ops.mesh.primitive_cube_add(location=(0,0,1))"}'`
   The client sets `DISABLE_TELEMETRY=true` and `BLENDER_MCP_SAFE_MODE=1` itself. Or drive the server from your own MCP client config (see the connector doc).
3. `get_scene_info` first: object names, types, locations, sizes, materials, animation. Judge numbers, not guesses.
4. `look` for a viewport screenshot before and after a fix. Fix with small `execute_blender_code` batches (one object or one property at a time), then re-check with `get_scene_info` or `look`.
5. Save the .blend from inside Blender (`bpy.ops.wm.save_as_mainfile`) before the render step. Kill the Xvfb Blender when done (`pkill -f "blender --python <your script>"` — use the `[.]` bracket trick so pkill cannot match your own shell).

## Speed — why this is the #1 install

- The old loop was blind: change a script, re-render 192 frames (~35 min for the engine test clip), look at frames, repeat. MCP inspects the live scene in seconds and screenshots the viewport without rendering.
- A wrong camera angle, a too-dark material or a stiff pose is found and fixed in one round trip instead of one render cycle. For the engine video this is the difference between an 8–14 h build with several blind re-renders and the same build with cheap visual checks between renders.

## Finish

Report what you changed (tool calls + values), the `get_scene_info` or `look` evidence, and what still needs a real render to judge. Never claim a scene is fixed from a `get_scene_info` text dump alone when a `look` screenshot was available.
