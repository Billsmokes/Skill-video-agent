# Muse Video Prompts: 205 Real Prompts from X

English · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Português (BR)](README.pt-BR.md) · [Watch them with the videos on apimodels.app](https://apimodels.app/muse-video-prompts) · [Interactive Cost Calculator & Prompt Search (GitHub Pages)](https://apimodels.github.io/muse-video-prompts/)

Muse Video Prompts is a collection of 205 prompts that 68 creators posted on X between 2026-09-17 and 2026-11-04 after running them in Meta's Muse, each quoted in full, word for word, credited to its creator and linked to the original post.

Disclosure: this collection is curated by [apimodels.app](https://apimodels.app), the API platform I work on. apimodels.app is a multi-model API gateway, and it offers [Muse Video through an API](https://apimodels.app/models/muse-video); the limits of that API are listed under [Running these prompts through the API](#running-these-prompts-through-the-api-0037s--2768-call-production-benchmark), because several prompts here only work inside the Muse app. A browsable version with the creators' clips playing inline is the [Muse Video prompt library on apimodels.app](https://apimodels.app/muse-video-prompts).

Most prompts are in Chinese, some in English and Japanese. Where a prompt was split between a post and the author's own replies, the parts are joined back into one prompt; copies of the same prompt reposted by other accounts are merged into one entry and listed as "also posted by".

> Upstream text by apimodels.app — the "I" and "we" below are the upstream author — kept as written, apart from the catalogue summary. The 13 catalogue tables (205 rows) live in the detail files listed at the end, and upstream's Python quickstart is not in this local copy.

## Catalogue

The 205 prompts fall into 13 categories. The full catalogue tables — every prompt's title, creator, length, aspect, original X post and clip link — are in the detail files listed at the end of this document. A dash in a table's Length or Aspect column means the prompt does not state it.

| Category | Count | IDs | Prompt pages |
| --- | ---: | --- | --- |
| Multi-shot beat cut (reference-sheet template) | 31 | MV001–MV031 | `prompts/multi-shot-reference/` |
| Boyfriend POV | 39 | MV032–MV070 | `prompts/boyfriend-pov/` |
| Selfie and vlog | 28 | MV071–MV098 | `prompts/selfie-vlog/` |
| Dance | 14 | MV099–MV112 | `prompts/dance/` |
| Fashion portrait | 12 | MV113–MV124 | `prompts/fashion-portrait/` |
| Transitions and outfit changes | 5 | MV125–MV129 | `prompts/transitions/` |
| Chinese period and historical | 23 | MV130–MV151, MV205 | `prompts/period-historical/` |
| Fantasy, animation and CG | 14 | MV152–MV165 | `prompts/fantasy-animation/` |
| Documentary and landscape | 9 | MV166–MV174 | `prompts/documentary-landscape/` |
| ASMR | 2 | MV175–MV176 | `prompts/asmr/` |
| Cinematic and story | 5 | MV177–MV181 | `prompts/cinematic-story/` |
| Long-form and multi-clip scripts | 11 | MV182–MV192 | `prompts/long-form/` |
| One-liners and chat instructions | 12 | MV193–MV204 | `prompts/one-liners/` |

Each prompt has its own page under [prompts/](prompts) with the creator, the original post, the date, length and aspect where the prompt states them, whether it expects reference images, and a link to the clip where the post has one. Every page carries the full prompt. All 205 are also in [data/prompts.json](data/prompts.json), and [index.html](index.html) is a page to search, filter and copy them.

## How these prompts are written

- **The reference-sheet template.** The most copied format here (31 entries) starts with one composite reference image: a headshot on the left and a three-view outfit sheet on the right. The prompt then runs 人物 (person) / 道具 (props) / 场景 (scene) / 光线 (light) / 机位 (camera) / 分镜 (shots) / 风格 (style) / 音频 (audio) / 参数 (parameters) / 负面提示词 (negatives), and the shot list describes the body in 0.3-second steps, with every cut placed on a beat of the music.
- **Boyfriend POV.** A long-running series (39 entries) shot as "the camera is the boyfriend's eyes": vertical 9:16, one 10-second take, the boyfriend never in frame except a hand or forearm, the action written as 0–2 s / 2–5 s / 5–8 s / 8–10 s with one line of dialogue. Later episodes lock the heroine to a named character reference image.
- **Format lock, Master, Clip.** The long English prompts open with a format lock (aspect ratio and source resolution), then a Master block that pins the character and costume word for word and is repeated in every clip, then clip-by-clip shots with an Avoid list each. Dance prompts add a tempo lock: BPM and the timestamps of the downbeats. The longest run to six clips and about a minute.
- **Phone realism.** Selfie, vlog and POV prompts ask for the flaws of a phone camera on purpose: handheld shake, focus breathing, noise-reduction smear, platform compression, 720p, and an explicit ban on HDR, studio retouching and perfectly sharp faces.
- **Series continuity.** The costume-romance and the two-swordswomen series fix the characters with reference images and a paragraph that never changes, and swap only the plot or the location from one episode to the next.
- **One-liners.** Muse is a chat agent, so some creators only say what they want and let it write the shot list: "turn the images in this post into a video", "remake ten videos in the style of this Douyin clip". These rely on Muse opening links and writing its own prompt.

## Running these prompts through the API ($0.037/s · 2,768-Call Production Benchmark)

Meta has not opened a public self-serve developer API for Muse Video. These prompts were originally run by their authors inside Meta's Muse app, and [Muse Video on apimodels.app](https://apimodels.app/models/muse-video) (model id `muse-video`, [API docs](https://apimodels.app/docs/muse-video), [2,768-call engineering review](https://apimodels.app/muse-video-review), [4-ref character lock guide](https://apimodels.app/muse-video-guide), [100-clip cost comparison vs HappyWan & Kling 4.0](https://apimodels.app/muse-video-vs-happywan-vs-kling-4)) exposes `muse-video` across a unified REST API (`POST /v1/video/generations`), a zero-code browser Playground, and [Creator MCP (`https://api.apimodels.app/mcp`)](https://apimodels.app/mcp) without requiring a Meta account.

Before running prompts from this collection via API, check these code-verified boundaries:

- **720p only**, `16:9` (`1280×720`) or `9:16` (`720×1280`) at `24 fps` with co-generated sound/dialogue.
- **4 to 20 integer seconds** per request (default `10`). Prompts written for 30–60 seconds must be split into 10s–20s beats (or routed to `happywan` up to 45s on the same API key).
- **Step-duration rounding bonus:** Output videos land on exact `5, 6, 8, 10, 15, 20` second steps while billing strictly on **requested seconds** (`$0.037/s`). Requesting `duration: 4` bills `$0.148` and delivers `5.0s` (**`$0.0296 / delivered s`**); requesting `duration: 11` bills `$0.407` and delivers `15.0s` (**`$0.0271 / delivered s`**).
- **Prompt length:** up to `4,000` characters (8 prompts here exceed 4,000 chars and should be trimmed or split by clip).
- **First frame vs character reference images (mutually exclusive):** pass **either** `"image_url"` (1 opening frame) **or** `"images"` (`1–4` character/subject reference URLs at **`$0.00` surcharge** — keeps the exact face and outfit without starting on the reference image), **never both** (`HTTP 400`).
- **30-day production telemetry (`2,768` live calls):** **`94.5%` delivery rate** (`2,616` succeeded), median wall-clock latency **`p50 = 116s`**, and **`$0.00` charged** on failed or moderated tasks (`$0.20` free signup credit covers a full 5s native-audio clip at `$0.185`).
- Chat-agent instructions asking Muse to open external links or schedule daily posts only work inside the Muse app.

| 100 × 10s (720p w/ Sound) Batch Comparison | Per-Second Rate | 100-Clip Total | Character / Frame Control |
| --- | ---: | ---: | --- |
| **Meta Muse Video (`muse-video`)** | **`$0.037/s`** | **`$37.00`** | 1 first frame OR 1–4 character refs (`$0` surcharge) |
| **Alibaba HappyWan (`happywan`)** | `$0.09–$0.10/s` (720P) | `$90.00–$100.00` (`$45–$50` at 480P) | Up to 70 omni refs + 2–45s + 1080P video edit |
| **Kling 4.0 (`kling-4.0`)** | `$0.157/s` (720p) | `$157.00` | Up to 10 keyframes + `@Subject` cards + 1080p |
| **Grok Video 1.5 Lite** | `$0.015/s` (720p) | `$15.00` (`$10` at 480p) | Text or 1 opening frame (rapid draft ideation) |

Call `curl` directly (upstream's zero-dependency Python 3 quickstart, `starter/muse_video_quickstart.py`, is not copied into this local library):

```bash
curl -X POST https://api.apimodels.app/v1/video/generations \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "muse-video",
    "prompt": "<one prompt from this collection, up to 4,000 characters>",
    "duration": 10,
    "aspect_ratio": "9:16"
  }'
# 10 s: $0.37. The response carries a taskId; poll it until the state is "completed":
curl "https://api.apimodels.app/v1/video/generations?task_id=TASK_ID" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

For a reference-sheet prompt, add `"images": ["https://example.com/reference-sheet.jpg"]` (one to four images); for a first frame, send `"image_url"` instead. The two cannot be combined.

## How this collection was made

We searched X in Chinese, English and Japanese for posts about Muse Video prompts, read the profiles of the creators who post them most, and opened each post together with its replies, because many creators put the prompt in the first reply. A post went in only if the creator said it was made with Muse and the post contained the prompt itself; method threads, tips, image prompts and prompts written for other models (Seedance, Grok, Veo, Gemini Omni and others) were left out. Every entry carries the prompt in full, as it appears in the original post or the author's own reply under it. MV205 was added in a second pass on 2026-11-20, which also left out promotions, sexual content, anything involving minors and real people's likenesses. Lengths, aspect ratios and the reference-image flag are read from the prompt text. Titles are ours, written in Chinese to match the prompts; each page also carries an English title.

## Credits, copyright and licence

- **Every prompt belongs to its creator**, and every clip or image stays with whoever made it. Each entry names the creator, links the original post, and links the media where it is hosted; the media itself is linked, not copied here.
- **Quoted in full.** Every prompt is quoted in full, word for word, as it appears in the original post or page. Check the original post before reusing a prompt commercially.
- **Our own material** (the notes on how the prompts are written, the titles, the category tables, the data file and the browser page) is licensed under [CC BY 4.0](LICENSE). Please credit apimodels.app with a link.
- If you wrote one of these prompts and want it removed or the credit corrected, open an issue and we'll handle it promptly.

## Detail Files

Open the one covering the category you need with `muse.read`:

- `~/workspace/custom-skills/video/muse-video-prompts-catalogue-multi-shot-detail.md` — MV001–MV031, the 31 reference-sheet beat-cut prompts. Open it when picking a multi-shot beat-cut example or looking up one of those prompts' creator, length, aspect, original post or clip.
- `~/workspace/custom-skills/video/muse-video-prompts-catalogue-boyfriend-pov-detail.md` — MV032–MV070, the 39 Boyfriend POV prompts. Open it when picking a Boyfriend POV episode or looking up one of those prompts' creator, length, aspect, original post or clip.
- `~/workspace/custom-skills/video/muse-video-prompts-catalogue-selfie-dance-fashion-transitions-detail.md` — MV071–MV129: 28 selfie/vlog, 14 dance, 12 fashion portrait and 5 transitions/outfit-change prompts. Open it when picking an example in any of those four categories or looking up a prompt there.
- `~/workspace/custom-skills/video/muse-video-prompts-catalogue-period-fantasy-documentary-detail.md` — MV130–MV181 plus MV205: 23 Chinese period/historical, 14 fantasy/animation/CG, 9 documentary/landscape, 2 ASMR and 5 cinematic/story prompts. Open it when picking an example in any of those five categories or looking up a prompt there.
- `~/workspace/custom-skills/video/muse-video-prompts-catalogue-long-form-one-liners-detail.md` — MV182–MV204: 11 long-form/multi-clip scripts and 12 one-liners/chat instructions. Open it when picking a long-form script or a one-liner example, or looking up a prompt there.
