---
name: yt-chapters
description: >-
  Write YouTube chapters from a transcript, validated against YouTube's own
  rules so they actually render. Use for "add chapters", "timestamps",
  "break this video into sections".
---

> **Sumber:** Jakeschincariol/youtube-agent-skill — https://github.com/Jakeschincariol/youtube-agent-skill — Lisensi MIT (Copyright (c) 2026 Jake Schincariol).
> **Install:** 24 Nov 2026, via GitHub API + raw.githubusercontent.com file-per-file (tanpa git clone).
> **Audit: CLEAN** — dibaca pinuh + smoke test; tanpa exfiltrasi/network, tanpa bacaan credential, tanpa curl|bash/RCE, tanpa prompt-injection. Script Python stdlib-only, baca file lokal + print ke stdout.
> **Voice profile:** skill-skill ini merujuk `~/.claude/youtube/voice.md` (path upstream). Di workspace ini template voice ada di `~/workspace/custom-skills/youtube/yt-script/templates/voice.md` — salin + isi sesuai voice Seblak Studio (atau set path `~/.claude/youtube/voice.md`).
> **Hubungan:** BUKAN duplikat `social` (strategi sosmed umum) — yt-* adalah playbook YouTube mendalam (retention, hook scoring, judul+thumbnail, Shorts dari transkrip, outlier-multiple) + tool Python yang bisa jalan. Skill ini menulis saja, TIDAK publish.

# yt-chapters

```bash
python3 chapters.py transcript.srt --target 8
```

## The rules, which are not optional

A chapter list that breaks any of these silently does not become chapters at all - the block just
sits in the description doing nothing:

- The first entry must be **00:00**.
- There must be **at least three**.
- Each must be **at least 10 seconds** long.

The tool checks all three and tells you when a list is invalid rather than letting you paste it.

## Retitle every line

`chapters.py` finds the BOUNDARIES well - it scores the pauses you actually took by how much the
vocabulary shifts across them. The titles it emits are the topic words, and they are a draft. A
chapter called "Thumbnails Titles Packaging" is a placeholder. Rewrite each one as the promise of
that section, in the user's voice, three to five words.

Chapters are also a retention diagnostic: if a section cannot be named in five words, it is two
sections or it is filler.

## The gate

Nothing here publishes. This skill writes and you publish. Every output ends in a block the user
copies, and the last line of every run is the question: **ship it, or change it?**
