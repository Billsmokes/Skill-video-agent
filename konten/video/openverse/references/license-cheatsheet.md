# Openverse license cheatsheet

## Filters that matter

| Filter | Value | Effect |
|---|---|---|
| `license_type` | `commercial,modification` | **Default. Keep it.** Only works usable in monetised videos and editable. Excludes NC and ND. |
| `license` | `cc0` | Public domain. No attribution required. Safest. |
| `license` | `by` | CC BY. Attribution required. Safe. |
| `license` | `by-sa` | CC BY-SA. Attribution required + share-alike on derivatives. Usable, with care. |
| `license` | `by-nc`, `by-nd`, `by-nc-sa`, `by-nc-nd` | **Excluded by the default filter.** Do not use in monetised videos (NC) or edited work (ND). |
| `license` | `pdm` | Public Domain Mark. Like CC0 in practice. |

## Per-result fields to check before using a file

1. `license` + `license_url` — is it really CC0/BY/BY-SA?
2. `attribution` — copy verbatim into the video description when the
   license requires it (everything except CC0/PDM).
3. `foreign_landing_url` — open it if anything looks off; the source page
   (Freesound/Jamendo/Wikimedia) is the ground truth for the license.
4. Sanity-check the content itself: a top-40 song labelled CC BY is a
   mislabel — skip it.

## Rate limits (anonymous, no key)

- 20 requests/min burst, 200/day. Page size max 20.
- 429 = back off. Do not retry in a tight loop.
- Higher limits need a free OAuth client registration — that is a signup,
  so it needs the user's explicit go-ahead first.

## What to search for (Desa Seblak starter queries)

- Ambience: `rain on roof`, `village morning`, `market crowd`, `river stream`, `night crickets`
- SFX: `rooster crow`, `footsteps gravel`, `door creak`, `motorcycle idle`, `chicken cluck`
- Music beds (backup to Scott Buckley): `gamelan`, `acoustic folk`, `calm piano`
- Images (reference only): `rice field`, `indonesian village`, `traditional market`
