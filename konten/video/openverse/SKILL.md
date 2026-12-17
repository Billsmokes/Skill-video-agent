---
name: openverse
description: Search Openverse for openly licensed SFX, ambience, music and images with clear Creative Commons licenses and ready-made attribution strings. No key, no signup. Use when a scene needs a real-world sound or image that Scott Buckley music and the bundled SFX do not cover.
license: Per-item Creative Commons (CC0, CC BY, CC BY-SA and others); API free, no key required
---

# Openverse — openly licensed SFX, ambience and images

> **Installed 2026-11-17 (audit: CLEAN) — docs + stdlib-only script, no package installed.**
> Script: `scripts/openverse_search.py` (Python stdlib `urllib` only — no dependencies, no key, no signup, no credentials anywhere).
> **Audit notes:** Openverse is a WordPress Foundation service (successor to CC Search) indexing 800M+ openly licensed works from Freesound, Jamendo, Wikimedia Commons, Flickr and others. The API is a plain read-only search endpoint; the script only performs GET requests and parses JSON. No install script, no exfiltration surface, nothing to audit in the code beyond `urllib` — and the script never sends anything but the query string. There is no repo to install; the "install" is this skill + script.
> **API:** https://api.openverse.org/v1/ — docs at https://docs.openverse.org/

## Why this exists

Music is covered (Scott Buckley CC-BY). Generic transition SFX are covered (bundled in the video-shotcraft skill: whooshes, impacts, pops). What is **not** covered is searchable real-world sound: rain on a tin roof, a market crowd, a rooster at dawn, footsteps on gravel, river ambience, gamelan — the sounds a Desa Seblak scene actually needs. Openverse is the free, licensed source for those, with the license and attribution attached to every result. Same for reference images (no video in the v1 API).

## Evidence the API works without a key

- Independent checks 31 Oct 2026: anonymous request to `/v1/audio/?q=whoosh` returned **HTTP 200**; anonymous limits measured at **20 requests/min burst, 200/day** (429 beyond that); audio catalog **5,218,767 files**.
- License filters confirmed: `license=cc0,by,by-sa` and `license_type=commercial,modification`; each result carries `license`, `license_url` and a ready-made `attribution` string.
- **Honest limit — live probe from this VM was NOT completed.** A direct fetch of the API from the web crawler returned HTTP 403 (bot protection on the crawler, not proof the API is down), and that request was not re-attempted through another route. The first live run of `openverse_search.py` is the real confirmation — if it returns 429/403, wait, or register a free OAuth client (free, but that is a signup — ask the user first). The offline fixture test below proves the script itself is correct.

## Workflow

```bash
# SFX / ambience (default filter keeps only works usable in monetised videos and editable)
python3 scripts/openverse_search.py --query "rain on tin roof" --type audio
python3 scripts/openverse_search.py --query "rooster crow" --type audio --license cc0
python3 scripts/openverse_search.py --query "rice field" --type image --page-size 5
```

Output is JSON: `title, creator, license, license_url, attribution, url` (direct download link), `foreign_landing_url`, `duration` (audio, ms), `filesize`. Download the file with the `url`, then mix with ffmpeg as usual.

## License rules (non-negotiable)

- **Default filter `license_type=commercial,modification`** excludes NC (non-commercial) and ND (no-derivatives) works. Keep it on for anything going into a monetised YouTube video. Overriding it needs a reason.
- **Attribution is required for CC BY / BY-SA.** Paste the exact `attribution` string from the API output into the video description. CC0 needs no attribution (crediting anyway is good manners).
- **BY-SA is share-alike:** a BY-SA sound in a video does not force the whole video onto BY-SA (collective-work rules), but do not remix a BY-SA track into a standalone derivative and relicense it. When in doubt, prefer CC0 or plain BY.
- **Openverse does NOT verify licensing status.** If a result looks wrong (a famous commercial song labelled CC, a stock photo with a watermark), skip it — the uploader may have mislabelled it.
- **Do NOT scrape.** One query per run, respect 429s, never bulk-download the catalog. Anonymous page size caps at 20.

## Smoke test, verified 2026-11-17

Offline fixture test (no network — see the honest limit above):
`python3 scripts/openverse_search.py --query "rain on roof" --fixture references/sample-audio-response.json`
returned both fixture items parsed correctly, with license (`by`, `cc0`), `license_url`, direct `url`, and the exact attribution strings intact. Fixture: `references/sample-audio-response.json` (shape mirrors the real API response fields).
