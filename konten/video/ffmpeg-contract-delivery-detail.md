# ffmpeg-skill contract — provides, capability_map, delivery table (detail)

Detail for `ffmpeg-skill/docs/contract.md`: `provides` and `capability_map` rationale, and the `_platforms.py` delivery table (fields, aliases, exceptions) with the 1.14 template/preset additions. Open for a capability lookup or a delivery preset/template question.

## `provides`

`provides` lists these 42 tools by a cross-repository Capability id, for
`kajisho5/AI-video-production-OS`'s `CapabilityContract.provides`
(`docs/SPEC.md` there), matching the ids already assigned to this Skill in
that project's own `docs/CAPABILITY_MATRIX.md` section 9 ("ffmpeg-skill's
21 raw tools ... are Capabilities in their own right, independent of the
higher-level Skills that delegate to them"): `[{"id": "ffmpeg-skill.<tool>",
"lifecycle": "EXPERIMENTAL", "tool_id": "ffmpeg-skill/<tool>"}, ...]`, one
entry per tool, sorted by id. The Capability id uses a dot
(`ffmpeg-skill.cut`) - the `<domain>.<verb>` shape every other Skill's
Capability ids use elsewhere in that project (`video.trim`, `audio.gain`,
...), with `ffmpeg-skill` as the domain - while `tool_id` carries this
contract's own slash-shaped `id` (`ffmpeg-skill/cut`) unchanged. It is
purely additive: derived from `public_tools()`, saying nothing `tools[]`
doesn't already say, only indexed by Capability id instead of tool name.

## `capability_map`

`provides` re-indexes each tool by an id shaped like the tool name
(`ffmpeg-skill.cut`); it doesn't tell a caller that "I need to trim a
video" resolves to `cut`. `capability_map` is the small, hand-authored
table that closes that gap: `[{"capability": "<domain>.<verb>", "tool_id":
"ffmpeg-skill/<tool>", "params": {...}}, ...]`. A planner that only knows
an abstract goal (`video.trim`, `audio.loudness`, `subtitle.burn`,
`media.stream.inspect`, `media.frames.extract`, `media.proxy`) looks it up here to find
the tool, then builds and runs that tool's own call from its
`input_schema` exactly as it would have if it already knew the tool name -
`capability_map` never executes anything itself, and this skill never
picks a capability on the caller's behalf.

Some entries also fix one or more `params` where the capability names a
*specific* behaviour narrower than the whole tool: `video.reframe` maps
to `fit` with `params: {"fit": "crop"}`, because `fit.py` also does
duration-fit and letterbox padding, and only the crop mode is a
"reframe". A caller resolving `video.reframe` should treat those params
as fixed inputs to that tool's own schema, not as optional defaults.

This list is deliberately short and will stay short: a capability is only
added when resolving it is a mechanical, no-judgment lookup. There is no
`video.highlight` entry, for instance, because `scenes.py --highlights`
ranks candidates by a measured proxy (audio energy or duration), never by
understood content - offering it as a blindly-delegable capability would
misrepresent what it does (see SKILL.md, "What this skill does and does
not decide"). `media.proxy` (a low-bitrate, fast-decode proxy for
downstream analysis/preview, distinct from `export.py`'s delivery
presets) resolves to `proxy` - itself a mechanical resize + re-encode
with no opinion on which asset should be proxied or what for.

## Delivery table and templates (1.14)

`scripts/_platforms.py` is the one table every delivery tool reads. Per destination
(`tiktok`, `reels`, `shorts`, `youtube`, `youtube-hdr`, `youtube-av1`, `x`, `linkedin`,
`facebook`, `podcast`, plus the `broadcast` / `custom` compliance targets):

| field | meaning |
|---|---|
| `frame` | `{w, h, aspect}` the destination is delivered at, or `null` for an audio-only one |
| `fps` | the frame rate a delivery is conformed to (`null`: leave the source's alone) |
| `spec` | `check.py`'s row values: `max_duration`, `aspects`, `min_height`, `fps_max`, `codecs`, `max_bytes`, `lufs`, `lufs_tol`, `tp`, `sdr_only` |
| `safe` | the fraction of the frame the app's own UI covers, per edge (`top`, `bottom`, `left`, `right`) |
| `caption` | caption defaults a template uses: `size` (fraction of frame height), `position`, `box`, `outline`, `animate` |
| `preset` | the `export.py` preset that writes this destination |
| `check` | the `check.py` platform a delivery is verified against |

It is an internal module (leading underscore), not a tool: the public tool count is unchanged.
`check.py`'s `SPECS`, `export.py`'s `PRESETS` (each platform preset's frame and duration cap)
and `export.py`'s `PLATFORM_OF` are all built from it, so the loudness `export.py --normalize`
targets, the frame it writes, the cap it trims at and the spec `check.py` enforces are one
value. Two presets deliberately differ from their destination's row and say so in the code:
`youtube4k` delivers to YouTube at 2160p, and no `youtube*` preset trims at YouTube's 12-hour
limit (`check.py` reports it instead). `_platforms.resolve()` is the one alias map -- 
`youtube-shorts`/`yt-shorts` = `shorts`, `yt` = `youtube`, `instagram`/`ig` = `reels`,
`twitter` = `x`, `fb` = `facebook` -- and `check.py --platform`, `export.py --preset`,
`caption.py`/`graphics.py`/`overlay.py --platform`, `look.py --safe` and
`render.py --template` all accept those spellings.

Added in 1.14, all additive: `export.py --preset tiktok|shorts|linkedin|facebook`
(real presets, not aliases of `reels`/`youtube`), `--preset youtube-hdr` (HEVC Main10 keeping
the source's HDR tags; `kind: input` on an SDR source) and `--preset youtube-av1`
(`kind: missing_tool`, `error.reason: encoder_missing`, when the build has neither SVT-AV1 nor
libaom; `kind: ffmpeg`, `encoder_list_unreadable`, when its encoder list could not be read at all,
which says nothing about the build); `caption.py --platform`
and `graphics.py --platform` / `--margin` and `overlay.py --platform` (margins from the safe
zone, an explicit `--margin`/`--position` wins); `look.py --safe NAME`; `fit.py --fit blur`; `report.py --pack`;
`graphics.py --template sticker|hook|meme`; and `render.py --template NAME INPUT`
(`--cues/--srt/--logo/--title/--brand/--chapters/--fit/-o/--write-project/--list-templates`),
which fills a `templates/<name>.json` project shipped with the skill. `--template all` or a
comma-separated list renders every named destination and writes a `<stem>_pack.md` table.
A project may carry `"template"` (the name it was filled from) and `"frame": {"fit": ...}`.
