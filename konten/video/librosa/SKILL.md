---
name: librosa
description: Analyse a music bed for tempo, beat grid and onset times so Remotion motion, cuts and camera pulses land on the beat. CPU-only beat and onset detection that complements faster-whisper speech timings with music timings. Use when a video has a music bed and motion should sync to it.
license: ISC
---

# librosa — beat and onset maps for the music bed

> **Installed 2026-11-17 (audit: CLEAN) — librosa 1.0.1, pinned.**
> `~/workspace/payeng-venv/bin/pip install librosa==1.0.1` (same venv as faster-whisper 1.2.1).
> Pulled with it: scipy 1.18.1, scikit-learn 1.9.1, numba 0.68.1, llvmlite 0.50.0, soundfile 0.14.0, soxr 1.1.0, pooch 1.9.0 (~120 MB download, CPU-only wheels, no GPU stack).
> **Audit notes:** librosa/librosa, 8,994 stars, ISC license, actively maintained (v1.0.1 current). Pure audio-analysis library: loads audio, computes spectra, tracks beats. No network calls in normal use, no credential reads, no install scripts (wheels only). One caveat: `librosa.util.example_*` / pooch download sample datasets over the network — **never call those**; this skill only ever loads local files. `faster-whisper` still imports cleanly after the install (verified).
> **Repo:** https://github.com/librosa/librosa

## Why this exists

faster-whisper times the **words** (karaoke). librosa times the **music** (beat grid, onsets). They answer different questions, so neither replaces the other. With a beat map, a Remotion scene can cut on the beat, pulse the camera on the downbeat, step a walk cycle in time, or pop text on onsets — instead of eyeballing it.

## Workflow

```bash
# 1. Make the beat map (CPU, ~10s for a 5-min track on this VM)
~/workspace/payeng-venv/bin/python ~/workspace/custom-skills/video/librosa/scripts/beatmap.py MUSIC.mp3 --out beatmap.json

# 2. Feed beatmap.json to Remotion (see references/remotion-beatmap.md)
```

`scripts/beatmap.py` output:

```json
{"file": "MUSIC.mp3", "duration": 60.0, "tempo": 123.05,
 "beats": [0.0, 0.49, 0.98, "..."], "onsets": [0.12, 0.48, "..."]}
```

- `tempo` — BPM estimate. `beats` — beat-grid times in seconds. `onsets` — every detected attack (drums, plucks, consonants in music), denser than beats; use for text pops and micro-accents.
- `--start-bpm` gives the tracker a prior (default 120). If the estimate looks doubled/halved (e.g. 60 instead of 120), pass the right prior.

## Honest limits (measured, not assumed)

- **Tempo is approximate.** Ground-truth test: synthetic 120 BPM click track → detected **117.5 BPM** (~2% off), beat spacing 0.51s vs true 0.50s. Good enough for pulses and cuts; do not use it to claim an exact BPM.
- **The grid locks on after ~1s.** On the click track the first detected beat was at 1.02s — the tracker needs a bar to find the phase. Do not schedule anything on the beat in the first second; use onsets there, or slip the map.
- **Steady tempo only.** Beat tracking assumes a roughly constant BPM. Rubato, free-time, or tempo-shifting music gives a mushy grid — fall back to raw onsets for those tracks.
- **Onsets are noisy on speech.** Run beatmap on the **music bed**, not on VO. On a voice-over file the "beats" are meaningless syllable rhythms.
- **Cost:** ~10s analysis for a 5-min track at 22050 Hz; fine on this CPU-only VM (4 cores, no GPU needed).

## Smoke test, verified 2026-11-17

- Synthetic 120 BPM click track (10s, built with stdlib `wave`): tempo 117.5 BPM, 18 beats, 19 onsets. Grid spacing ~0.51s.
- Real track `video-shotcraft/assets/audio/bgm/bgm-tech-house.mp3` (288.7s): tempo **123.0 BPM**, 507 beats, 1705 onsets, beat spacing steady at ~0.488s. Proof JSONs in `/tmp/librosa-test/` (ephemeral; re-run `beatmap.py` any time).
