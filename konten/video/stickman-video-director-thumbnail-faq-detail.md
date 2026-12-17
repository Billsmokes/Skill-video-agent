# Stickman Video Director — thumbnail examples and full FAQ

Detail for `stickman-video-director/README.en.md`. Open when building the Thumbnail & Publishing Kit (example covers/captions) or when a FAQ answer needs the upstream wording. Note: FAQ Q6's monetization claim is the project's claim, not a guarantee — the kit section itself says Content-ID clearance and monetization eligibility are not guaranteed. Relative `stickman-video-director/assets/…` links resolve from this file's folder, `~/workspace/custom-skills/video/`.

## 🖼️ High-CTR Thumbnail & Publishing Kit

**Your video is only as good as the click.** Once your animation is complete, orchestrate matched thumbnail art, high-CTR titles, and viewer engagement hooks in the same workflow.

An integrated finishing pack for both **Director and Autopilot Mode**: generates visual hooks tailored to your video's approved character and art style, complete with ready-to-publish YouTube metadata.

<table width="100%">
  <tr>
    <td align="center"><a href="stickman-video-director/assets/readme/thumbnails/no-camera.jpg"><img src="https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/no-camera.jpg" alt="NO CAMERA? — expressive hand-drawn stickman and crossed-out camera" width="280"></a></td>
    <td align="center"><a href="stickman-video-director/assets/readme/thumbnails/first-job.jpg"><img src="https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/first-job.jpg" alt="THE FIRST JOB — prehistoric character facing a stone-block obstacle" width="280"></a></td>
    <td align="center"><a href="stickman-video-director/assets/readme/thumbnails/a5-samurai-taxes.jpg"><img src="https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a5-samurai-taxes.jpg" alt="SAMURAI VS TAXES — cel-shaded samurai, Edo street and woodblock-inspired serif lettering" width="280"></a></td>
  </tr>
  <tr>
    <td align="center">A simple question and one clear symbol.</td>
    <td align="center">A story setup with an oversized obstacle.</td>
    <td align="center">Period costume, scenery and display lettering.</td>
  </tr>
</table>

<table width="100%">
  <tr>
    <td align="center"><a href="stickman-video-director/assets/readme/thumbnails/a1-you-vs-you.jpg"><img src="https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a1-you-vs-you.jpg" alt="YOU vs YOU — tiny black stick figure confronting its enormous self, with a restrained red accent" width="280"></a></td>
    <td align="center"><a href="stickman-video-director/assets/readme/thumbnails/a2-busy-vs-better.jpg"><img src="https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a2-busy-vs-better.jpg" alt="BUSY ≠ BETTER — red-beanie character overloaded by workflow cards versus one clear task" width="280"></a></td>
    <td align="center"><a href="stickman-video-director/assets/readme/thumbnails/a4-3am-again.jpg"><img src="https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a4-3am-again.jpg" alt="3AM. AGAIN. — late-night scrolling, blue phone light and soft hand-lettered type" width="280"></a></td>
  </tr>
  <tr>
    <td align="center">One conflict, told through extreme scale.</td>
    <td align="center">Busy versus effective, at a glance.</td>
    <td align="center">A relatable scene, painted light and hand lettering.</td>
  </tr>
</table>

*All thumbnail concepts are designed around proven YouTube packaging psychology: bold visual contradictions, clean silhouettes, and mobile-readable typography.*

### What the kit delivers:

- **Thumbnail Image**: One landscape 16:9 cover matched to your video’s approved character style, color palette, and core conflict. Generated directly when a suitable image tool is available and any required cost is approved.
- **5 High-CTR Title Variants**: Formulated for search intent, curiosity gaps, and broad viewer appeal.
- **YouTube Studio Description & SEO**: Topic summary, relevant tags, and timestamps when supported by the final cut or a verified timeline.
- **Pinned Comment Hook**: One relevant question inviting genuine viewer discussion.
- **Pre-Publish Checklist**: Mobile safe zones, contrast, content accuracy, and media-rights review status. Content-ID clearance and monetization eligibility are not guaranteed.

### How to trigger it:

After you confirm the final video, your assistant will ask whether you want this optional finishing pack. Say yes to continue, or skip it without delaying video delivery. No need to copy a prompt. You can also ask directly:

```text
Generate the Thumbnail & Publishing Kit for this video:
- 1 landscape 16:9 thumbnail image matching the approved art style
- 5 YouTube title options
- A description, relevant tags, and verified timestamps if available
- 1 engagement question for the pinned comment
- A pre-publish checklist with any pending checks clearly marked
```

*Image generation requires an available tool and any necessary cost approval; if unavailable, the assistant explains the gap and still delivers the text pack. An early request based on an approved script produces drafts, with final-cut checks pending. Download the cover and copy the text into YouTube Studio or TikTok as appropriate; nothing is uploaded or published automatically.*


## ❓ Frequently Asked Questions

### Q1. Is this really 100% free? Are there any hidden fees?

Yes. Stickman Video Director is 100% free and open-source under the MIT license. You can use it freely for both personal and commercial projects. Unlike proprietary SaaS platforms that charge $30–$60/month, this project has zero subscription fees. You only pay for your own third-party API usage (e.g., Google Gemini, Claude, or ElevenLabs) based on the models you choose to connect.


### Q2. How do I maintain character consistency?

**B · Autopilot Mode**: Uses a code-driven production workflow. Character image assets are created before the video is produced and reused across scenes, so character consistency is relatively stable.

**A · Director Mode**: Primarily relies on text-to-video generation. If a character has a complex hairstyle, outfit, or other features that are difficult to reproduce consistently from text alone, add a stick-figure character reference image and keep using it for subsequent clips to make the results more consistent.

### Q3. Which tools should I use? Do I need a specific image-generation model?

**I recommend Codex for results closest to the examples.** I created and tested the B Mode showcase videos in Codex; you do not need to write code yourself. Other agents can install the Skill, but differences in models, tool configuration, and execution can affect the results.

My examples use GPT's built-in model without a separate image-generation API. Other agents should use their available image tools; B5 real-person or complex hosts need generated or approved image assets, not code-drawn substitutes. Voice credits describe the examples, not a required provider. Ask your agent to configure your preferred service, then check a short sample before making the full video. Style presets are defaults, not restrictions: ask your agent to change fonts, text effects, or the video language and adapt the layout to your request.

### Q4. Can I make a video without an existing script?

Yes. You can paste a rough idea, a shower thought, a news link, or an entire blog post. The AI director will extract the core conflict, write a compelling 3-second hook, and structure the story and shots to fit your topic, target length, and chosen style, complete with comedic timing and voiceover cues.

### Q5. How does the AI ensure the video has high viewer retention and isn't boring?

Traditional AI tools just spit out literal illustrations of text. Stickman Video Director applies real **visual storytelling psychology**:

- **The 3-Second Hook**: Transforms your opening sentence into an immediate visual contradiction or curiosity gap to stop viewers from scrolling away.
- **Visual Metaphors**: Converts abstract boring concepts into comedic visual jokes (e.g., anxiety depicted as a shrinking hamster wheel, burnout as a 1% battery bar).
- **Pacing & Comic Pauses**: Inserts structured pauses, reaction shots, and sound effect cues (SFX) to mirror the comedic timing of creators like Casually Explained.

### Q6. Can I monetize these videos on YouTube and TikTok?

Yes, absolutely. A major concern for faceless creators is YouTube's "Reused Content" or "Low-effort AI" demonetization policy. Because Stickman Video Director writes custom storytelling arcs, unique narrative pacing, and original visual staging, your output is completely original. Hundreds of channels successfully monetize stickman narrative videos under the YouTube Partner Program (YPP).

### Q7. Do I need programming skills or an expensive GPU?

No. You do not need a high-end RTX graphics card or coding knowledge.

- **Director Mode** runs conversationally inside any Skill-compatible AI assistant.
- **Autopilot Mode** runs inside AI coding agents (like Claude Code, Codex, or Cursor) using simple conversational English. All heavy visual generation is handled via lightweight cloud APIs or procedural rendering, not your local hardware.
