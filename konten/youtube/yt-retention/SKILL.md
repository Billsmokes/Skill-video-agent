---
name: yt-retention
description: >-
  Read a YouTube Studio audience-retention export and find where viewers
  actually leave, then say what to change. Use for "why do people stop
  watching", "my retention is bad", a pasted retention chart or CSV, or "fix
  my pacing".
---

> **Sumber:** Jakeschincariol/youtube-agent-skill — https://github.com/Jakeschincariol/youtube-agent-skill — Lisensi MIT (Copyright (c) 2026 Jake Schincariol).
> **Install:** 24 Nov 2026, via GitHub API + raw.githubusercontent.com file-per-file (tanpa git clone).
> **Audit: CLEAN** — dibaca pinuh + smoke test; tanpa exfiltrasi/network, tanpa bacaan credential, tanpa curl|bash/RCE, tanpa prompt-injection. Script Python stdlib-only, baca file lokal + print ke stdout.
> **Voice profile:** skill-skill ini merujuk `~/.claude/youtube/voice.md` (path upstream). Di workspace ini template voice ada di `~/workspace/custom-skills/youtube/yt-script/templates/voice.md` — salin + isi sesuai voice Seblak Studio (atau set path `~/.claude/youtube/voice.md`).
> **Hubungan:** BUKAN duplikat `social` (strategi sosmed umum) — yt-* adalah playbook YouTube mendalam (retention, hook scoring, judul+thumbnail, Shorts dari transkrip, outlier-multiple) + tool Python yang bisa jalan. Skill ini menulis saja, TIDAK publish.

# yt-retention

The retention graph is the only honest feedback YouTube gives you. Almost nobody exports it.

```bash
python3 retention.py retention.csv --duration 600
python3 retention.py retention.csv --transcript transcript.srt
```

Getting the file: Studio -> a video -> Analytics -> Engagement -> the audience-retention chart ->
the download icon -> "Audience retention".

## Three different problems

- **HOOK LEAK** - what is lost in the first 30 seconds. Under 25% is healthy. This is always the
  first thing to fix and it is always the first fifteen seconds of script, never the edit.
- **CLIFFS** - single steep drops. A cliff is a moment: a topic change with no signposting, a
  sponsor read, a long setup. With `--transcript` the tool prints what was being said there, which
  is what makes the report actionable instead of interesting.
- **SLIDE** - the steady bleed across the middle. A flat slide is pacing. The fix is cutting, not
  rewriting.

## What to hand back

Name the single biggest leak and one change for it. Not a list of five. Then, only if asked, the
rest. And if the hook leak is healthy and the slide is flat, say the video is fine and the problem
is packaging - send them to `/yt-package`.

## The gate

Nothing here publishes. This skill writes and you publish. Every output ends in a block the user
copies, and the last line of every run is the question: **ship it, or change it?**
