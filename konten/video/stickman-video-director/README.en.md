[🇺🇸 EN](README.en.md) · [🇨🇳 简中](README.zh-CN.md) · [🇯🇵 日本語](README.ja.md) · [🇰🇷 한국어](README.ko.md) · [🇫🇷 FR](README.fr.md) · [🇧🇷 PT-BR](README.pt-BR.md) · [🇹🇷 TR](README.tr.md) · [🇮🇩 ID](README.id.md)

# 🎬 Stickman Video Director

Turn a topic, article, or script into an animated stickman video for a faceless YouTube channel: visuals, voiceover, captions, and sound effects orchestrated into a production-ready video. Free and open-source under MIT (you pay only for any third-party APIs you choose, e.g. Gemini, Claude, ElevenLabs). Built for science explainers, dark psychology, tech parables, viral lore, and storytelling channels.

**11 visual styles** — A1–A6 for Director Mode, B1–B5 for Autopilot Mode, A7 coming soon. Full galleries with preview GIFs/MP4s are in the detail files at the end; the operational skill itself is `skills/directing-stickman-videos/SKILL.md` in this repo.

Upstream: https://github.com/kaomei/stickman-video-director

<a id="creation-modes"></a>

## Two ways to make your video

**Want control over every shot? A · Director Mode. Want a finished video without assembling scenes? B · Autopilot Mode.** One project, two workflows.

|  | A · Director Mode | B · Autopilot Mode |
|:---|:---|:---|
| Approach | You control production; AI plans the shots. Storyboards and prompts, then you generate clips and edit. | Give it a topic or brief; get a finished video. Illustrations, voiceover, captions, subtle animation, and assembly are automated. |
| Length | Short-first, typically 30 seconds–3 minutes; longer built scene by scene. | Long-form-first, especially narrated videos of 10 minutes or more; also works for shorts and episodic stories. |
| Tools | Any Skill-compatible conversational AI to plan; generate clips in Google Flow, Runway, Luma, Kling, etc.; assemble in CapCut or Premiere. | Codex, Claude Code, Cursor, or another AI coding agent with file/terminal access to connect generation with local rendering. |
| Visuals | Generated animated clips: character movement, camera direction, interactions. | Illustrated scenes with local animation: expressions, reactions, and prop movement support the narration, alongside cuts, pans, and zooms. Camera movement or text entrances alone do not count as picture animation. |
| Output | Director's treatment, storyboards, scene-by-scene video prompts, sound design. | A complete video file with voiceover, captions, and subtle animation. |

Both start from a raw topic, a web link, or a full script. Aspect ratio (9:16, 16:9, 1:1), narration language, and voiceover are customizable; the lengths above are recommendations, not hard limits. Director Mode works in standard conversational AI windows; Autopilot needs an agent that can read/write files and run commands.

For results closest to the showcase, the author recommends **Codex** (the showcase examples were created and tested there). Claude Code, Cursor, Antigravity, and other agents can install the Skill, but model, tool configuration, and execution differences can change results.

<a id="quick-start"></a>

## Get started

Send this to your AI assistant:

```text
Install this Skill for me:
https://github.com/kaomei/stickman-video-director

Once installed, read the installed SKILL.md right away.
Explain what each mode produces, the tools it needs, and the workflow
in plain language, with examples I can copy.
Based on what I want to make, tell me what is missing and exactly what to do next.
```

<a id="director-start"></a>

### A · Director Mode: scene-by-scene video prompts

```text
Use Director Mode / mode A to turn the following topic, copy, or brief
into a stickman video:
[Enter a topic, paste your copy, or describe what you need]

Requirements: landscape 16:9, A3 "Prehistoric Cave" style, starting with 30 seconds.
Give me the director's treatment first. After I approve it, provide scene-by-scene video prompts.
```

Workflow: topic/brief → story script → optionally approve front, side, and back character views → detailed storyboard prompts → you generate clips and edit the final video. The treatment covers story structure, scene-by-scene narration, actions, camera direction, and sound design. Copy each prompt into [Google Flow](https://flow.google.com/) or another video generator, then add captions and finish in CapCut or your preferred editor. First-video walkthrough: https://x.com/CrazyKaomei/status/2102311241046008268

<a id="autopilot-start"></a>

### B · Autopilot Mode: from a brief to a finished video

```text
Use Autopilot Mode / mode B to turn the following topic, article, post, news item, or brief
into a compelling YouTube video:
[Paste content or a link, or describe what you want to promote]

Requirements: 5–10 minutes, landscape 16:9, B1 "Minimal Line Art" style, with voiceover, captions, and sound effects.

Check the image generation, voiceover, and video-rendering setup first. Then give me a script and a 20-second preview with sound.
After I approve it, build the full video with visuals timed to the narration. Deliver a complete video file; I do not want to assemble scenes myself.
```

Workflow: topic/content/brief → approve the script → approve a 20-second preview with sound → full video produced automatically → finished file delivered. On first use it checks the required setup and walks you through anything missing. If a visual or voiceover section needs work, revise just that section and keep what was already approved.

**Optional finishing for either mode:** after you confirm the final video, continue with the Thumbnail & Publishing Kit below for a matching cover and upload copy, or finish there. No new mode or installation needed.

<a id="style-gallery"></a>

## Styles at a glance

### A · Director Mode (generated animated clips)

- **A1 Classic Black & White** — crisp black ink on white, or white-on-black, with a few bright accents; visual metaphors (anxiety as a cage, attention as a low battery). For science, psychology, personal growth, business breakdowns. Variants: A1.1 black on white, A1.2 white on black.
- **A2 Modern Pop** — recognizable red-beanie/yellow-shirt character. A2.1 Minimal Tech: white space, faint grid, glass-like interfaces, cyan glow. A2.2 Colorful Story: richer settings, depth, mood lighting. For AI tools, tech products, tutorials, personal growth, everyday experiences, adventures.
- **A3 Prehistoric Cave** — rough hand-drawn lines, earthy settings, big reactions; modern problems dropped into caves/campfires/animal skins (inspired by @Zenn0009). For workplace satire, human nature, prehistoric what-ifs, dark comedy, fables, English-learning stories for children.
- **A4 Cozy Storytelling** — colorful everyday settings (stations, bedrooms, cafés), gentle light, understated gestures, emotional close-ups. For relationships, everyday emotions, personal growth, habits, warm stories that leave room for anxiety and exhaustion.
- **A5 Historical Cartoon** — white round heads, bold ink outlines, colorful period settings; costumes/buildings/props set the era (Edo samurai, ancient Egypt). For world history, curious civilizations, everyday life in the past, historical figures, humorous history shorts. Style/prompt contribution: Lawal Ridwan / @leksautomate.
- **A6 Amber Noir** — orange-hooded figure, amber highlights, deep plum shadows, layered city scenes, restrained camera (inspired by @IfverseTales). For what-if scenarios, modern fables, psychology, unexpected discoveries, twist stories.
- **A7 Coming soon** — new director styles in training; upstream plan is to unlock at 5,000 GitHub stars.

### B · Autopilot Mode (illustrated scenes + subtle local animation)

- **B1 Minimal Line Art** — near-white paper, lively black hand-drawn marks, a few colorful props, purposeful headline text. For YouTube explainers, education, psychology, personal growth, workplace stories, product introductions.
- **B2 Colorful Hand-Drawn** — fine ink lines, soft colors, warm paper texture, ivory paper captions, illustrated metaphors (inspired by @PsychToonsHQ). For everyday psychology, sleep, habits, attention, personal growth, relatable life explainers.
- **B3 Retro TV** — rounded white-and-gray characters on dark screens, faint bloom, scanlines, clean white text (inspired by @BradikininVideos). For everyday science, psychology, animal behavior, curious facts, short mysteries.
- **B4 Survival Thriller** — round white heads, white gloves, half-shadowed openings, unnerving close-ups, threats from the dark; quiet ambient bed plus story-driven SFX under narration (inspired by @BeanieSurvives). For survival rules, urban legends, disaster escapes, suspense with a twist.
- **B5 Character Explainer** — a distinctive presenter in the corner with a mic while expressive stickmen act out the idea; warm paper, bold black-and-red type, exaggerated weight/recoil/transforming props; narration-led with lip sync, expressions, captions, action-synced SFX, light music. For explainers, everyday psychology, observations, pop culture, witty commentary. Permission is required to use well-known characters as the presenter.

<a id="thumbnail-publishing-kit"></a>

## Thumbnail & Publishing Kit (optional finishing pack)

For either mode. After you confirm the final video, the assistant asks whether you want this pack — say yes, or skip it without delaying delivery; no prompt needed, though you can also ask directly with the trigger below. Delivers:

- **Thumbnail image**: one landscape 16:9 cover matched to the approved character style, palette, and core conflict — generated directly when a suitable image tool is available and any required cost is approved; if unavailable, the gap is explained and the text pack still delivered.
- **5 title variants** for search intent, curiosity gaps, and broad appeal.
- **Description & SEO**: topic summary, relevant tags, timestamps only when supported by the final cut or a verified timeline.
- **Pinned comment hook**: one question inviting genuine discussion.
- **Pre-publish checklist**: mobile safe zones, contrast, content accuracy, media-rights review status. Content-ID clearance and monetization eligibility are **not** guaranteed.

Design principle: bold visual contradictions, clean silhouettes, mobile-readable typography. An early request based on an approved script produces drafts with final-cut checks pending. Nothing is uploaded or published automatically; you copy the cover/text into YouTube Studio or TikTok yourself.

Trigger prompt:

```text
Generate the Thumbnail & Publishing Kit for this video:
- 1 landscape 16:9 thumbnail image matching the approved art style
- 5 YouTube title options
- A description, relevant tags, and verified timestamps if available
- 1 engagement question for the pinned comment
- A pre-publish checklist with any pending checks clearly marked
```

<a id="faq"></a>

## FAQ

**Is it really free?** Yes — MIT, free for personal and commercial use, no subscription. You pay only for your own third-party API usage (e.g. Google Gemini, Claude, ElevenLabs) for the models you connect.

**Character consistency?** Autopilot (B) creates character image assets before production and reuses them across scenes, so consistency is relatively stable. Director (A) relies on text-to-video; for complex hairstyles/outfits, add a stick-figure character reference image and keep using it for subsequent clips.

**Which tools/models?** Codex is recommended (see above). The author's examples use GPT's built-in model without a separate image-generation API; other agents should use their available image tools. B5 real-person or complex hosts need generated or approved image assets, not code-drawn substitutes. Voice names in examples (Tim, Bodi, Fola, Brian, Pharaoh 3, Claire) describe those examples, not a required provider — configure your preferred service and check a short sample before the full video. Style presets are defaults, not restrictions: fonts, text effects, language, and layout can be changed on request.

**No script?** Fine. Paste a rough idea, a news link, or a whole post; the director extracts the core conflict, writes a 3-second hook, and structures story and shots to your topic, length, and style, with comedic timing and voiceover cues.

**Retention?** Three devices: a 3-second hook (opening as visual contradiction/curiosity gap), visual metaphors for abstract ideas (anxiety as a shrinking hamster wheel, burnout as a 1% battery bar), and pacing with structured pauses, reaction shots, and SFX cues.

**Monetization?** Original scripts, pacing, and staging help against "reused content" / low-effort concerns, but eligibility is never guaranteed (see the kit checklist above).

**Programming skills or GPU?** Neither. Director Mode is conversational; Autopilot runs conversationally inside a coding agent, with heavy generation via cloud APIs or procedural rendering, not local hardware.

## Community, roadmap, sponsors

- Telegram community: https://telegram.me/stickmanskill — request a style (visual reference link + niche) or submit a finished video to be featured in the README and on the official YouTube channel.
- Author on X: [@CrazyKaomei](https://x.com/CrazyKaomei) (daily video workflows, automation tools, channel-growth SOPs); project support via https://telegram.me/CrazyKaomei
- Roadmap (upstream, star-gated): 1,000 stars shipped Director Mode + 5 core styles; 3,000 shipped Autopilot; 5,000 planned 5–10 new styles + 1-click Shorts/TikTok batch editor; 7,500 planned 1,000+ script prompt vault + 200+ royalty-free SFX/transitions; 10,000 planned all-in-one Web Studio. Planned style directions and API sponsors (SJolt, APIMart, Renoise) are in the detail file below — sponsor copy is upstream marketing, not a recommendation; verify pricing before spending.

## License

MIT — free to use, modify, distribute, and use commercially; keep the original copyright and license notice when distributing the project or substantial portions of it. Provided "as is," without warranty. Full terms: https://github.com/kaomei/stickman-video-director/blob/main/LICENSE

## Detail Files

- `~/workspace/custom-skills/video/stickman-video-director-styles-a-detail.md` — full A1–A7 gallery: look, made-for, example titles, inspiration credits, preview GIF/MP4 URLs. Open with `muse.read` when choosing or building a Director Mode style.
- `~/workspace/custom-skills/video/stickman-video-director-styles-b-detail.md` — full B1–B5 gallery: look/sound, made-for, example titles, narrator and inspiration credits, preview GIF/MP4 URLs. Open with `muse.read` when choosing or building an Autopilot style.
- `~/workspace/custom-skills/video/stickman-video-director-thumbnail-faq-detail.md` — six example thumbnail covers with captions, plus the full upstream FAQ wording. Open with `muse.read` when building the Thumbnail & Publishing Kit or when a FAQ answer needs the original text.
- `~/workspace/custom-skills/video/stickman-video-director-sponsors-roadmap-detail.md` — API sponsor copy (SJolt, APIMart, Renoise), star roadmap, and planned style list. Open with `muse.read` only when asked about sponsors, milestones, or planned styles.
