---
name: yt-edit
description: >-
  Turn a raw recording's transcript into an edit decision list - dead air,
  filler cues and retakes, with timecodes. Use for "edit this", "cut the
  dead space", "tighten this video", "I rambled", or any request to shorten
  footage from a transcript.
---

> **Sumber:** Jakeschincariol/youtube-agent-skill — https://github.com/Jakeschincariol/youtube-agent-skill — Lisensi MIT (Copyright (c) 2026 Jake Schincariol).
> **Install:** 24 Nov 2026, via GitHub API + raw.githubusercontent.com file-per-file (tanpa git clone).
> **Audit: CLEAN** — dibaca pinuh + smoke test; tanpa exfiltrasi/network, tanpa bacaan credential, tanpa curl|bash/RCE, tanpa prompt-injection. Script Python stdlib-only, baca file lokal + print ke stdout.
> **Voice profile:** skill-skill ini merujuk `~/.claude/youtube/voice.md` (path upstream). Di workspace ini template voice ada di `~/workspace/custom-skills/youtube/yt-script/templates/voice.md` — salin + isi sesuai voice Seblak Studio (atau set path `~/.claude/youtube/voice.md`).
> **Hubungan:** BUKAN duplikat `social` (strategi sosmed umum) — yt-* adalah playbook YouTube mendalam (retention, hook scoring, judul+thumbnail, Shorts dari transkrip, outlier-multiple) + tool Python yang bisa jalan. Skill ini menulis saja, TIDAK publish.

# yt-edit

An edit decision list from a timestamped transcript. It prints the cuts. You apply them.

```bash
python3 deadair.py transcript.srt              # srt, vtt or whisper json
python3 deadair.py transcript.srt --floor 0.35 --json
```

No transcript yet? Ask for one, or produce one first - `whisper`, `faster-whisper`, or the caption
track YouTube generates on an unlisted upload all work. Do not guess at timings.

## What it finds

- **DEAD** - gaps longer than the floor, trimmed from the MIDDLE so both sides keep a breath.
  Cutting flush against speech is what makes a tightened take sound gasping.
- **FILLER** - cues that are nothing but "um", "so yeah", "basically".
- **REPEAT** - a sentence restarted. Compared against the last cue that was actually speech, not
  the literal previous cue, because most retakes have an "um" between the two attempts.

## What it will not do

It does not touch media. It has no opinion about your B-roll. A 40% cut on the report is a 40% cut
of SPEECH, and if the video has a long silent demo in it that number is wrong - check the report
against the footage before you trust the runtime at the bottom.

## The gate

Nothing here publishes. This skill writes and you publish. Every output ends in a block the user
copies, and the last line of every run is the question: **ship it, or change it?**
