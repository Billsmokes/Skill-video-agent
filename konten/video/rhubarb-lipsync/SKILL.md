---
name: rhubarb-lipsync
description: Turn an Indonesian voice-over into viseme mouth shapes (A-H + X) with Rhubarb Lip Sync and render a lip-synced mouth on the Desa Seblak stickman. Use when a talking character's mouth is static, for "lip sync", "mulut gerak", "viseme", "bibir ngomong", "Rhubarb". Offline CLI, no account, no key. Pairs with the karaoke system (word timings from faster-whisper) — karaoke drives the WORDS, Rhubarb drives the MOUTH.
license: MIT
---

# Rhubarb Lip Sync — viseme-driven mouths for Desa Seblak

> **Installed 2026-11-17 (audit: CLEAN) — Rhubarb Lip Sync 1.14.0, built from source.**
> Binary `~/workspace/tools/rhubarb-lipsync/bin/rhubarb` (3.7 MB) + `bin/res/` (83 MB, REQUIRED — the binary locates its speech models relative to its own path). Source snapshot `~/workspace/tools/rhubarb-lipsync/src/` (`.git` removed; version recorded here instead). Upstream: https://github.com/DanielSWolf/rhubarb-lip-sync (2,778 stars, last push 2026-06-16).
> **License: MIT** — verified in the repo's own `LICENSE.md` ("Rhubarb Lip Sync is released under the MIT license… including the creation of commercial software"). The GitHub page shows "NOASSERTION" only because the repo has no SPDX metadata; the LICENSE.md text is unambiguous. Deps are all MIT/BSD/Boost-permissive (Boost, CMU Sphinx, Flite, cppformat, GSL, ogg/vorbis, WebRTC, utf8proc, TCLAP, whereami/WTFPL).
> **Audit notes:** pure offline C++ CLI — reads one wav file, writes one JSON file. No network, no credentials, no telemetry, no installers. The `npm` wrapper `rhubarb-lip-sync-node@1.0.0` was AUDITED and REJECTED (its tarball downloads the binary from a third-party S3 bucket `s3-us-west-1.amazonaws.com/vo.charactr.dev/...`, not an official release — unverifiable provenance). Never install it; the source build above is the install.

## Build notes (so a rebuild is a 10-minute job, not a rediscovery)

- Deps: cmake ≥ 3.24 (VM has 3.28.3), g++, make, Boost headers (`apt-get install -y libboost-dev` → 1.83). PocketSphinx/sphinxbase/Flite are VENDORED in `src/rhubarb/lib/` — no system install needed.
- **Patch (local copy only, in `src/rhubarb/CMakeLists.txt` line 57):** upstream sets `cmake_policy(SET CMP0167 OLD)` unconditionally; CMake 3.28 does not know CMP0167, so configure fails. Guarded with `if(POLICY CMP0167) … endif()`. Re-apply if you re-clone.
- **Build ONLY the `rhubarb` target** — the full build fails on the `EsotericSoftwareSpine` extra (needs Java): `cmake -B build -DCMAKE_BUILD_TYPE=Release . && cmake --build build -j2 --target rhubarb` (~8 min on this VM). Then `cp build/rhubarb/rhubarb <tools>/bin/` and `cp -r build/rhubarb/res <tools>/bin/res/`.
- Verify: `<tools>/bin/rhubarb --version` → `Rhubarb Lip Sync version 1.14.0`.

## Pipeline — VO mp3 → visemes in the episode

```bash
BIN=~/workspace/tools/rhubarb-lipsync/bin/rhubarb
# 1. VO to 16 kHz mono WAV (Rhubarb wants 16-bit PCM wav)
ffmpeg -y -i <vo.mp3> -ar 16000 -ac 1 vo-16k.wav
# 2. Rhubarb, phonetic mode (our VO is Indonesian — phonetic does not assume
#    English words), JSON out, dialog text improves alignment
$BIN -r phonetic -f json -d dialog.txt -o visemes.json vo-16k.wav
# 3. Convert to a TS cue module (merges duplicates, absorbs sub-frame cues)
python3 tools/rhubarb-lipsync/rhubarb_to_visemes.py visemes.json \
  src/captions/visemes/<episode>.ts --name=<Episode>
```

```tsx
// 4. Render the mouth as a headExtra overlay (head space, origin = head centre)
import {RhubarbMouth} from "../lively/RhubarbMouth";
import {EPISODE_CUES} from "../captions/visemes/episode";
const voTime = frame / 30 - VO_START_FRAME / 30; // seconds into the VO
<TukangBase ... expr="neutral" headExtra={<RhubarbMouth cues={EPISODE_CUES} time={voTime} />} />
```

## Component — `src/components/lively/RhubarbMouth.tsx` (new file only)

- `visemeAt(cues, time)` → `{cue, prev}`; `RhubarbMouth({cues, time})` renders the mouth in head space (mouth baseline y = 14–15, same place TukangFace draws).
- Viseme → geometry: X/A closed (flat line, same as TukangFace "neutral"); B small, C medium, D wide, E widest, F pinched, G medium-wide, H round "oh" — open shapes are the same dark ellipse as the "surprised" mouth, so nothing looks new, it just moves.
- Radii ease from the previous cue over the first 2 frames of a cue — visemes never hard-pop.
- **Use expr="neutral" (or "focused") with lip sync.** A smile-arc expression would peek out around the open mouth. The overlay covers the flat line exactly when closed.

## Converter — `tools/rhubarb-lipsync/rhubarb_to_visemes.py`

- Validates every viseme ∈ A–H + X (fails loudly otherwise); merges consecutive duplicates; absorbs cues shorter than 0.033 s (1 frame @30 fps) into the previous cue; writes a deterministic TS module with a header (source, date, duration, cue count). Unit-tested 2026-11-17 with synthetic JSON (6 cues → 5, invalid viseme rejected, exit 1).

## Smoke test — verified 2026-11-17 on REAL Indonesian VO

- Input: "Listrik Mati Pas Hujan" VO (`reels-listrik-mati-hujan/assets/vo/vo.mp3`, 83 words, 36.28 s) + its script text as `dialog.txt`.
- Rhubarb phonetic JSON: **237 raw cues → 234 converted** (3 sub-frame absorbed), coverage 0.00 → 36.28 s (full duration), mean cue 0.153 s (~4.6 frames). Histogram: B 72, A 50, C 50, F 15, E 14, D 11, X 17, G 4, H 4 — varied, no absurd dominant viseme; first/last cues X (rest). Converted module saved as the QA fixture `src/captions/visemes/listrik-vo.ts` (also copied to `~/workspace/imagine_media/lively-test/listrik-vo-visemes.ts`).
- QA comp `LivelyMouthTest` (registered in Root.tsx, 60 frames): neutral tukang + RhubarbMouth at time = frame/30, label shows live viseme + time. Frame 35 = wide-open "D" (1.14–1.18 s), frame 34 = small "B" (1.09–1.14 s), frame 45 = "B" (1.45–1.78 s) — the face crops prove the mouth alone changes with the cue data. Proofs: `~/workspace/imagine_media/lively-test/lively-mouth-frame34.png`, `lively-mouth-frame35.png`, `lively-mouth-frame45.png` (+ `face2-*.png` close-ups).

## Honest limits

- **Phonetic mode + an English acoustic model on Indonesian speech is rhythm-accurate, phoneme-approximate.** The mouth opens/closes in sync with the speech energy and syllable rhythm — exactly what a stickman needs — but the exact viseme letter for a given Indonesian phoneme is English-biased. Do not promise phoneme-perfect lip sync; do promise a mouth that talks when the voice talks.
- If a future Indonesian acoustic model for PocketSphinx appears, swap `bin/res/sphinx/acoustic-model/` and re-run — the pipeline and component do not change.
- Rhubarb is NOT a replacement for the karaoke word timings (faster-whisper). Karaoke = WHICH word is spoken when; Rhubarb = HOW OPEN the mouth is. Use both.
