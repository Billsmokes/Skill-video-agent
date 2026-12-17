---
name: muse-video-prompts
description: Reference library of 205 real Muse Video prompts collected from X (2026-09-17 to 2026-11-04), each credited to its creator with a source link; 13 categories, searchable JSON data, one file per prompt. Inspiration and prompt patterns, not a workflow.
license: CC-BY-4.0
---

# Muse Video Prompts — 205 real prompts from X

> **Installed 2026-11-19 (audit: CLEAN) — apimodels/muse-video-prompts, CC-BY 4.0, 92 stars, 24 forks, created 2026-11-04, last push 2026-11-19.**
> 214 files, 2.1 MB. Data only: 205 prompt files (Markdown, one per prompt) + `data/prompts.json` + a searchable `index.html` (one inline `<script>`, no external fetches — the only URLs in the page are links to apimodels.app, GitHub and the creators' X posts). No code to execute, no install scripts, no packages, no credential reads, no exfiltration. Nothing to pin, no integrity hashes apply.
> Upstream files copied verbatim to `references/upstream/` (SHA-256 of upstream `data/prompts.json` `414f3fe1185e9d17fcb91d88efbd4ad01e63bf2d959db694fe0157ced8a5b942`). This file is the index and usage guide; the upstream files are the library itself.
> **Update upstream 8 Des 2026:** seluruh `references/upstream/` diganti verbatim dari HEAD terbaru. Perubahan upstream: 204 → 205 prompt (baru: MV205, period-historical); SEMUA prompt kini teks lengkap (aturan excerpt 76 penuh + 128 excerpt di revisi lama SUDAH DICABUT upstream — tiap halaman kini memuat prompt lengkap); `data/prompts.json` memakai skema baru (judul EN/ZH, kategori slug EN + label ZH, `author_url`, `url`, `video_url`, `poster_url`, `gallery_url`, `prompt_source`, `chars`, `page`, `also_posted_by`, `same_prompt_as`); README ditulis ulang (tabel kini berisi kolom Clip + link apimodels.app per prompt).
> **Update upstream 14 Des 2026 (HEAD `50529619`):** prompt TIDAK berubah (tetap 205, `data/prompts.json` SHA-256 sama `414f3fe1…5b942`). Yang diambil verbatim: `README.md` + `README.zh-CN.md` diperbarui (bagian API: benchmark 2.768 panggilan, aturan first-frame vs character-refs, tabel harga), `README.ja.md` + `README.pt-BR.md` baru, `index.html` diperbarui (link review/guide/MCP + thumbnail r2.apimodels.app). Total lokal 214 file. **TIDAK diambil: `starter/muse_video_quickstart.py` baru upstream** — skrip itu memanggil API berbayar apimodels.app dengan `APIMODELS_API_KEY` (Bearer); sesuai aturan disclosure di bawah, tidak disalin sampai user memutuskan.
> **Licence note (CC-BY 4.0):** reuse requires attribution. Every prompt file already carries its creator + source link — keep those credits intact when copying a prompt, and credit the collection to apimodels.app. Do not strip credits.
> **Disclosure (upstream's own):** the collection is curated by apimodels.app, a multi-model API gateway that sells Muse Video API access. We do not use that API and never will without an explicit user order; the prompts work in the Muse app, and several only work there.
> **Repo:** https://github.com/apimodels/muse-video-prompts

## Why this exists here

`muse-video` plans clips and `muse-video-prompt` executes them, but both need raw material: working prompt patterns that real creators actually ran. This library is that material — 205 prompts posted on X by 68 creators between 2026-09-17 and 2026-11-04, with the structure that made them work. Use it to steal patterns (reference-sheet templates, format locks, tempo locks, phone-realism flaws), never to copy a creator's video as-is.

## What is in the library

205 prompts, 13 categories (prompt counts per folder under `references/upstream/prompts/`):

| Category | Count | What it is |
|---|---|---|
| `boyfriend-pov` | 39 | "The camera is the boyfriend's eyes": vertical 9:16, one 10 s take, boyfriend never in frame except a hand/forearm, action written as 0–2 / 2–5 / 5–8 / 8–10 s with one line of dialogue |
| `multi-shot-reference` | 31 | Reference-sheet template: one composite reference image (headshot left, three-view outfit sheet right), then person / props / scene / light / camera / shots / style / audio / parameters / negatives; shot list in 0.3 s steps, every cut on a music beat |
| `selfie-vlog` | 28 | Phone-realism selfie/vlog prompts |
| `period-historical` | 23 | Chinese period / historical |
| `dance` | 14 | Dance with tempo lock (BPM + downbeat timestamps) |
| `fantasy-animation` | 14 | Fantasy, animation and CG |
| `fashion-portrait` | 12 | Fashion portrait |
| `long-form` | 11 | Long-form / multi-clip scripts (up to 6 clips, ~1 minute) |
| `one-liners` | 12 | Chat-style one-liners ("turn the images in this post into a video") — rely on Muse opening links and writing its own prompt; Muse-app only |
| `documentary-landscape` | 9 | Documentary and landscape |
| `cinematic-story` | 5 | Cinematic / story |
| `transitions` | 5 | Transitions and outfit changes |
| `asmr` | 2 | ASMR |

All 205 prompts carry the full text in their page and in `data/prompts.json` (upstream dropped its old excerpt rule in the Dec 2026 revision — every page now carries the full prompt; respect the creators' rights anyway: credit the creator + source link, do not present a library prompt as our own). Several pages also link the finished clip (`video_url`/`poster_url` in the JSON) where the original post has one. All 205 are also in `references/upstream/data/prompts.json` (fields: id, title_en, title_zh, category, category_en, category_zh, language, author, author_url, url, platform, date, via, video_url, poster_url, prompt_source, text, text_alt, ref_prompts, chars, page, gallery_url, seconds, aspect, needs_reference, structure, usage_note, also_posted_by, same_prompt_as).

## How to use it

1. **Search first.** Grep `references/upstream/data/prompts.json` (or the per-category folders) by category, aspect (`9:16` for our vertical work), `needs_reference`, or keyword. The searchable page is `references/upstream/index.html` (open in a browser; it reads the local JSON).
2. **Take the pattern, not the prompt.** The reusable parts are the structures documented in the upstream README ("How these prompts are written"): the reference-sheet template, the Boyfriend-POV beat timing, the format-lock → Master block → clip-by-clip shots with an Avoid list, the tempo lock, and the phone-realism flaw list (handheld shake, focus breathing, noise-reduction smear, platform compression, 720p, explicit ban on HDR/studio retouch/perfectly sharp faces).
3. **Adapt to our work.** Most prompts are Chinese (some English/Japanese), 16:9 or 9:16, 10 s. Translate the structure into Bahasa Indonesia prompts for our topics; keep the timing discipline (beats in seconds, cuts on the beat) and the continuity discipline (a Master block that pins character + costume word for word, repeated in every clip; series continuity via a fixed reference image + one paragraph that never changes, swapping only plot or location).
4. **Credit the creator.** When a prompt is adapted from a library entry, keep the creator's name + source link in the working notes. Never present a library prompt as our own invention.
5. **Feed the workflow.** A chosen pattern goes into `muse-video-prompt`'s six-part template (its fields match: person / scene / beats / camera / style) and, for anything longer than 10 s, into the segment + stitch workflow there.

## When NOT to use it

- The stickman series: episodes are scripted in Remotion, not prompted. This library is for AI-generated clips (covers, B-roll, establishing shots, one-off AI inserts) only.
- Copying a creator's video as-is (same person, same shots, same dialogue). ATM rule: observe, take the technique, make our own version. The library's own licence and the creators' rights both point the same way.
- Prompts that need a reference image we do not have, or that only work inside the Muse app when we need an API-run clip — check `needs_reference` first.

## Limits — honest

- **Mostly Chinese.** The prompts are mostly in Chinese, some English and Japanese. The structures transfer; the literal text usually needs translation and re-targeting to Indonesian topics.
- **All 205 are full text now (changed Dec 2026).** The old revision carried only 76 full texts + 128 excerpts; upstream has since published every prompt in full. Credit rules still apply (see above).
- **Snapshot of a moment.** Collection covers 2026-09-17 to 2026-11-04. Muse Video changes fast; a prompt that worked in October may behave differently now. Verify with a frame check (`muse-video-prompt` step 5) before trusting any entry.
- **Curated by an API vendor.** apimodels.app sells Muse Video API access and discloses that. We use the library as text reference only; no API key, no account, no spend.

## References — upstream files

All under `references/upstream/` (verbatim apimodels, CC-BY 4.0):

- `README.md` + `README.zh-CN.md` — the full catalogue, the "how these prompts are written" pattern guide, API limits, credits/licence.
- `prompts/<category>/MVnnn.md` — one file per prompt (creator, date, length, aspect, reference-image need, prompt text + source link; several also link the finished clip).
- `data/prompts.json` — all 205 prompts as structured data.
- `index.html` — searchable browsable page (reads the local JSON; no network calls).
- `LICENSE` — CC-BY 4.0.

## Smoke test, verified 2026-11-19; re-verified 8 Des 2026 after upstream update

- Upstream tree verified byte-identical to the repo tarball (SHA-256 of upstream `data/prompts.json` matches above).
- `data/prompts.json` parses as JSON: a list of 205 entries; spot-checked MV001 (multi-shot beat cut, reference-sheet template, author beizhi606, 16:9, 10 s) and MV205 (new, period-historical, "Two Swordswomen Racing Over Bamboo Sea", author 7998l201, 10 s, full text); the category counts sum to 205 (39+31+28+23+14+14+12+11+12+9+5+5+2).
- Pattern proof: the reference-sheet template (person/props/scene/light/camera/shots/style/audio/parameters/negatives, 0.3 s shot steps) maps directly onto the six-part template in `muse-video-prompt`, and the long-form entries' Master-block + clip-by-clip structure matches the segment + stitch workflow there.
