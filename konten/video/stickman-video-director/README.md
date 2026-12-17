# Stickman Video Director

Turn a topic, article, link, brief, or script into a multi-style animated stickman video for a faceless channel: visuals, voiceover, captions, and sound effects orchestrated into one production. Built for science explainers, dark psychology, tech parables, lore, and storytelling.

This README is the overview. The actual skill instructions live in `skills/directing-stickman-videos/SKILL.md` in this folder — read that before producing anything. Upstream project: https://github.com/kaomei/stickman-video-director, MIT licence (see `LICENSE`), free for personal and commercial use; keep the copyright and licence notice when redistributing, and note it is provided "as is" without warranty. There is no subscription for the skill itself, but any third-party APIs you connect (image, voice, or model providers such as Gemini, Claude, or ElevenLabs) are billed by those providers.

Aspect ratio (9:16, 16:9, 1:1), narration language, and voice are all customizable in either mode. No existing script is needed: a rough idea, news link, or blog post is enough to extract the core conflict and structure story, shots, and voiceover cues to the target length and style.

## Two modes

**A · Director Mode — you control production, AI plans the shots.** Short-first, typically 30 seconds to 3 minutes; longer videos are built scene by scene. Works in any conversational Skill-compatible AI assistant. Output is a director's treatment (story structure, scene-by-scene narration, actions, camera direction, sound design), storyboards, and scene-by-scene prompts for generated animated clips with character movement and interactions. You generate the clips yourself in Google Flow, Runway, Luma, Kling, or similar, then add captions and finish in CapCut, Premiere, or your preferred editor.

Workflow: topic and brief → story script → optional front, side, and back character views for approval → detailed storyboard prompts → you generate clips and edit.

**B · Autopilot Mode — brief in, finished video out.** Long-form-first, especially narrated videos of 10 minutes or more; also works for shorts and episodic stories. Needs an AI coding agent with file, terminal, and tool access (Codex, Claude Code, Cursor, Antigravity) to connect generation with local rendering. Visuals are illustrated scenes with local animation — expressions, character reactions, and prop movement supporting the narration, plus cuts, pans, and zooms; camera movement or text entrances alone do not count as picture animation. Output is a complete video file with voiceover, captions, and sound effects timed to the narration; you do not assemble scenes yourself.

Workflow: topic, content, or brief → approve the script → approve a 20-second preview with sound → full video produced automatically → finished file delivered. On first use the setup for image generation, voiceover, and rendering is checked and anything missing is walked through. If a visual or voiceover section needs work, revise only that section and keep what is already approved.

Lengths are recommendations, not hard limits. The upstream author recommends Codex, which produced the showcase examples; other agents can install the skill, but model, tool configuration, and execution differences change results. The examples used GPT's built-in image model with no separate image API; other agents should use their available image tools, and B5 real-person or complex hosts need generated or approved image assets, not code-drawn substitutes. Voice names credited in examples describe those examples, not a required provider. Check a short sample before making a full video. Style presets are defaults, not restrictions: fonts, text effects, language, and layout can be adapted on request.

To start, name the mode, style, aspect ratio, and length. Exact upstream copy-paste prompts are in the publishing detail file below.

## Styles

11 styles: A1–A6 for Director Mode, B1–B5 for Autopilot. A7 and the other planned styles are not available yet. Full look, credited inspirations, and examples for each style are in the styles detail file below.

- **A1 Classic Black & White** — black ink on white (A1.1) or white on black (A1.2), few bright accents. Science, psychology, growth, business, visual-analogy explainers.
- **A2 Modern Pop** — recurring red-beanie, yellow-shirt character; A2.1 Minimal Tech (white space, glass interfaces, cyan light) or A2.2 Colorful Story (richer settings, cinematic lighting). AI tools, tech, tutorials, growth, everyday adventure.
- **A3 Prehistoric Cave** — rough hand-drawn lines, earthy settings, big reactions and comic pauses; modern problems in a cave world. Workplace satire, human nature, dark comedy, fables, kids' English stories.
- **A4 Cozy Storytelling** — colorful everyday settings, gentle light, understated gestures. Relationships, everyday emotions, habits, anxiety, exhaustion.
- **A5 Historical Cartoon** — white round heads, bold ink, colorful period settings and costumes. World history, civilizations, historical figures, humorous history shorts.
- **A6 Amber Noir** — orange-hoodie figure, amber light, deep plum shadows, layered city scenes, no presenter. What-if scenarios, modern fables, psychology, twist stories.
- **B1 Minimal Line Art** — near-white paper, black linework, colorful props, headline text, expressive faces. Explainers, education, psychology, growth, workplace, product introductions.
- **B2 Colorful Hand-Drawn** — fine ink, soft colors, warm paper, ivory captions, illustrated metaphors. Everyday psychology, sleep, habits, attention, growth.
- **B3 Retro TV** — rounded white-and-gray characters on dark screens, bloom, scanlines, analog texture. Everyday science, psychology, animal behavior, curious facts, short mysteries.
- **B4 Survival Thriller** — round white heads, white gloves, stark light and shadow, threats from the dark; quiet ambient bed and story-driven effects under the narration. Survival rules, urban legends, disaster escapes, suspense.
- **B5 Character Explainer** — a distinctive presenter in the corner (permission required for well-known characters) while stickmen act out the idea; warm paper, bold black-and-red type, lip sync and captions following the voice. Explainers, everyday psychology, observations, pop culture, witty commentary.

## Thumbnail & Publishing Kit

Optional finishing pack for either mode, offered once the final video is confirmed; skipping it does not delay video delivery, and no new mode or installation is needed. An early request based on an approved script produces drafts with final-cut checks pending. Nothing is uploaded or published automatically; you download the cover and copy the text into YouTube Studio or TikTok yourself.

It delivers: one landscape 16:9 thumbnail matched to the approved character, style, palette, and core conflict (generated only when a suitable image tool is available and any required cost is approved; if unavailable, the gap is explained and the text pack still delivered); 5 title variants built for search intent, curiosity gaps, and broad appeal; a description with topic summary, relevant tags, and timestamps only when supported by the final cut or a verified timeline; one pinned-comment question inviting genuine discussion; and a pre-publish checklist covering mobile safe zones, contrast, content accuracy, and media-rights review status. Content-ID clearance and monetization eligibility are not guaranteed.

## Practical notes

- **Character consistency.** Autopilot reuses character image assets created before production across scenes, so consistency is relatively stable. Director Mode relies on text-to-video: if a character has a complex hairstyle or outfit, add a stick-figure character reference image and keep using it for every clip.
- **Retention method.** The opening becomes an immediate visual contradiction or curiosity gap (the 3-second hook); abstract points become visual metaphors (anxiety as a shrinking hamster wheel, burnout as a 1% battery bar); pacing, comic pauses, reaction shots, and sound-effect cues carry the timing.
- **Monetization.** Custom story arcs, pacing, and staging are the defence against "reused content" or low-effort-AI policy problems on YouTube and TikTok.
- **Skills and hardware.** No programming knowledge or high-end GPU is needed: Director Mode is conversational, Autopilot runs through a coding agent in plain language, and heavy generation is handled by cloud APIs or procedural rendering rather than local hardware.

## Detail Files

Open these with `muse.read` when the task needs them:

- `~/workspace/custom-skills/video/stickman-video-director-styles-detail.md` — full look, use case, credited inspiration, examples, and preview/example file names for A1–A7 and B1–B5. Read it when choosing or specifying a style.
- `~/workspace/custom-skills/video/stickman-video-director-publishing-detail.md` — the six thumbnail examples with their packaging logic, plus the exact upstream copy-paste prompts for installation, Director Mode, Autopilot Mode, and the Thumbnail & Publishing Kit. Read it when starting a production or finishing one.
- `~/workspace/custom-skills/video/stickman-video-director-upstream-detail.md` — translated READMEs, API partner sponsors, the star roadmap, planned styles, and community links. Read it only for upstream project questions; sponsor claims there are unverified and date-sensitive.
