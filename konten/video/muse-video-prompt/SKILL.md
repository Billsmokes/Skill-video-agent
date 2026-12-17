---
name: muse-video-prompt
description: Prompt engineering workflow for Muse built-in video generation — six-part prompt templates, generation, multi-segment stitching with snapshot resume, frame verification. 10-second per-clip limit; long-form only via segments.
license: MIT
---

# Muse Video Prompt — prompt-to-clip workflow for Muse Video

> **Installed 2026-11-19 (audit: CLEAN) — masonmosen/muse-video-prompt-skill, MIT, 59 stars, 13 forks, created 2026-10-05, last push 2026-11-19.**
> 13 files, 60 KB. One Python script, `bin/extract_frames.py` — it only shells out to `ffprobe`/`ffmpeg` with list-form arguments (no shell, no network, no credentials, no `eval`/`exec`). Grep of the whole tree for `requests`, `urllib`, `socket`, `curl`, `token`, `password`, `API_KEY` returns nothing. No install scripts, no packages, no network calls. Nothing to pin, no integrity hashes apply.
> Upstream files copied verbatim to `references/upstream/` (SHA-256 of upstream `SKILL.md` `8d9b3acaa302ecba0b1c402344324f9689933af3e1382f4cdd61debf070f9714`).
> **Update upstream 8 Des 2026:** `references/upstream/SKILL.md` + `README.md` diganti verbatim dari HEAD terbaru. Perubahan upstream: 1 baris klarifikasi di SKILL.md (skrip `extract_frames.py` hanya memanggil ffprobe/ffmpeg lokal, tanpa jaringan/kredensial; boleh ambil frame manual tanpa skrip) + README: tanggal blokir demo video diperbarui (1 Des 2026) + bagian "Security note" baru (isi sama dengan klarifikasi SKILL.md). Tidak ada perubahan workflow/template/skrip.
> **Repo:** https://github.com/masonmosen/muse-video-prompt-skill

## Why this exists here

`muse-video` plans a clip (script, storyboard, art direction, prompts). This skill executes the prompt half of that plan inside Muse's own video generation: write the prompt in the six-part template, generate, stitch multi-segment long-form with snapshot resume, and verify every segment by extracting frames and looking at them. It is the execution companion to `muse-video`'s pre-production, and the prompt source for AI clips (covers, B-roll, establishing shots) that the local Remotion/Blender pipeline cannot make.

## When to use it

- Generating an AI video clip with the Muse media video tool (cover shot, establishing shot, B-roll, a short AI insert for a Reel/Short).
- A clip must be longer than 10 seconds — split into segments and stitch (see below).
- Checking whether a generated clip actually followed the prompt — extract frames and compare before delivering.
- Writing a prompt for a multi-shot scene with a fixed character — use the six-part template + the reference-sheet pattern.

## When NOT to use it

- The stickman series: episodes are rendered in Remotion, not generated. Do not route episode scenes through this skill.
- Anything needing a locked face: the skill states plainly that face-lock is not promised; a reference image helps but is not a guarantee. If a clip must keep the same face, say so before generating.
- Audio-driven generation: Muse Video takes text (and image sequences) only — no audio input. "Use this song" / "match this voice" cannot be done at generation time; music and VO are added afterwards with ffmpeg (see `ffmpeg-skill`).
- Long-form as one clip: the 10-second per-clip cap is hard. Longer = segments + stitch, always.

## The workflow

1. **Shot design (optional upstream)** — complex shots first go through a director-style shot decision (upstream names `cinematic-shot-design`, which we do not have — use `muse-video`'s DP role + case library instead). Its output prompt drops straight into this workflow's template fields. Simple requests skip this step.
2. **Write the prompt** — six-part template (`references/upstream/references/prompt-template.md`): duration/aspect + one-line scene, person (age/gender/look/outfit/hair, exact colours and styles), scene (place/time/light/mood), plot/beats with a timeline, camera, style. The user's approved draft is passed to the video generation tool verbatim — never silently rewritten or expanded. Long-standing user defaults are noted separately and appended (upstream default is Taiwanese-Mandarin dialogue; **ours is Bahasa Indonesia — never carry the upstream dialogue default over**).
3. **Generate** — text-first. Reference images only after confirming the file exists and its filename is ASCII (non-ASCII filenames are rejected upstream with a 400). Capability limits: `references/upstream/references/model-notes.md`.
4. **Long-form (> 10 s)** — split by beat into segments, each with its own prompt, each ≤ 10 s with 2–3 shots. Segment 1 generates normally — record its `snapshot_id`. Segment N+1 passes `resume_from_snapshot_id = segment N's snapshot_id` to continue the same character/scene; do not re-upload the reference image. Confirm every segment has identical dimensions (`ffprobe` width/height) before stitching; mismatched sizes are never stitched. See `references/upstream/references/stitch-workflow.md`, then join with ffmpeg.
5. **Verify** — every segment gets frame extraction (`bin/extract_frames.py <video> [n=4] [out_prefix]`, ffprobe duration → ffmpeg `-ss` stills) and a visual check against the prompt: which parts landed, which drifted, and a guessed cause. Formal review (upstream names `ai-director-video-review`, which we do not have — do the review by hand against the prompt + frames, with the same evidence-chain discipline: what was checked, what passed, what failed, minimum fix). Audio, lip-sync and motion continuity cannot be verified from stills — say so explicitly and leave final approval to the user.
6. **Record** — every experiment gets a case card in `references/upstream/references/cases/` (prompt points, result, drift, lesson). Keep the log; it is how the prompt templates improve.

## Operating rules (upstream, kept)

1. All replies in the user's language (upstream says Simplified Chinese — ours is Bahasa Indonesia).
2. The prompt the user approved is the prompt that runs. A draft I wrote goes to the user first, runs only after confirmation.
3. Never promise face-lock or that a reference image will look identical — state the model limit before generating.
4. 10 seconds per clip is a hard cap; longer requests get the segment + stitch plan up front, not a single 10-second clip.
5. Reference images use ASCII filenames only; confirm the file exists before passing it.
6. Every generation is frame-checked before delivery; an unchecked clip is never called "fine".
7. Never invent picture or sound details — unverified stays unverified.

## Limits — honest

- **Upstream is Chinese and Claude-Code-shaped.** The workflow text is Simplified Chinese and it calls `media.generate_video` (Claude Code's media tool). In Muse the equivalent is the media namespace video generation — same concept, different tool name; the template, stitching and verification steps transfer unchanged.
- **Two sibling skills are referenced but not installed** (`cinematic-shot-design` for shot design, `ai-director-video-review` for formal review). Their jobs are covered here by `muse-video` (DP role + cases) and by a manual evidence-chain review. If either sibling ever gets installed, this file should be updated to point at it.
- **10-second cap, no audio input, no face-lock.** All three are model limits, not skill limits. Plan around them; never promise past them.
- **Small, young repo.** 59 stars, created 2026-10-05, active (last push 2026-11-19). The workflow is short and stable, but do not expect a large community or long maintenance history.

## References — upstream files

All under `references/upstream/` (verbatim masonmosen, MIT):

- `SKILL.md` — the workflow, output contract and operating rules (36 lines).
- `CONSTITUTION.md` — skill constitution.
- `bin/extract_frames.py` — frame-extraction self-check (ffprobe + ffmpeg, list-form args).
- `references/prompt-template.md` — the six-part template + multi-segment template.
- `references/stitch-workflow.md` — split → generate → snapshot resume → verify dimensions → ffmpeg join.
- `references/consistency.md` — character/scene continuity rules and limits.
- `references/dialogue.md` — dialogue defaults (upstream: Taiwanese Mandarin — do not carry over; ours is Bahasa Indonesia).
- `references/model-notes.md` — measured Muse Video capability boundaries (2026-10-05).
- `references/integration.md` — how this skill chains with the shot-design and review siblings.
- `references/cases/INDEX.md` + `cases-2026-10-05.md` — experiment case cards.

## Smoke test, verified 2026-11-19; re-verified 8 Des 2026 after upstream update

- Upstream tree verified byte-identical to the repo tarball (SHA-256 of upstream `SKILL.md` matches above).
- `bin/extract_frames.py` passes `python3 -m py_compile`; running it with no arguments prints the usage line and exits 1 (no crash, no side effects).
- Workflow proof: the six-part template fields map 1:1 onto the fields `muse-video`'s model compiler emits (duration/aspect, person, scene, beats, camera, style), so a Creative Package from `muse-video` can feed this workflow without re-writing; the stitch workflow's snapshot-resume step is the documented mechanism for > 10 s output.
