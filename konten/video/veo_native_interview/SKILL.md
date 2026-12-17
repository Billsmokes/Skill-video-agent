---
name: veo_native_interview
description: "Build a daily English Random Interview short from Google Flow Veo clips using Veo native audio, karaoke from the Veo audio, and a mandatory cover, without dubbing or a silent prompt. Use when building a Veo interview episode with Karolina as reporter and Robin giving absurd deadpan answers, Veo Lite credits (10 per 8s clip, 50 per episode), character sheets pasted verbatim, and max 3 re-rolls per day."
---

# Veo Native Interview Episodes

## Struktur prompt umum — lihat `flow-veo-director`

Struktur prompt 7 bagian (subjek, aksi, lokasi/waktu, gaya visual, kamera, audio, larangan), cara menulis character sheet dan style block, shot list, dan troubleshooting umum ada di skill `flow-veo-director` — pakai itu untuk struktur prompt umum, jangan duplikasi di sini. **Aturan terkunci seri Random Interview di skill ini (Karolina/Robin, kredit, karaoke, cover, slot) tetap berlaku utuh dan menang bila konflik dengan aturan umum.**

## Generate the clips in Flow

- Build five 8 second clips for a 40 second Random Interview episode with Karolina as the reporter with a microphone and Robin giving absurd deadpan answers.

- Give each of the three jokes a different background that matches its topic.

- Keep Robin chubby but not too fat, keep the costume correct and different for each episode, and keep the same voice for each character across episodes.

- Use Veo Lite at 10 credits per 8 second clip and plan on 50 credits for one episode.

- Turn audio on, put the spoken dialogue in the prompt, and do not put the word silent in a prompt.

- Check the credit balance before you generate and keep at least 30 credits in reserve.

- Check each Flow account balance live in Flow before you state it or plan a build from it, and never state a balance from memory or from an earlier message.

- Stop re-rolls at three per day and tell the user before the reserve would fall below 30 credits, unless the user explicitly orders a re-roll on a named account and accepts the cost.

- Write every clip prompt with natural organic hand-drawn feel and subtle imperfections and natural motion and lighting. Do not use glossy or plastic or over-polished wording and do not use cinematic or hyper-detailed or 8k or ultra-realistic.

## Keep the speaker, costume and props consistent in every scene

- Write each prompt so only the speaking character moves their lips, and the listening character keeps their lips still.

- Keep each character in their own costume and with their own props in every scene, so the reporter keeps the microphone and the guest keeps their own items.

- Paste the character sheet and style block for each character word for word in every clip prompt (cara menulisnya di `flow-veo-director`), so the hair and the face and the clothes and the expression stay the same in every scene.

- Do not put on-screen text in a clip unless the episode plan explicitly asks for it, and never let a name or word appear garbled.

- Check at least two frames per scene before you accept a clip, and compare the speaking lips, the costume, the props and the identity of each character across scenes.

- Flag a clip that looks clearly made by AI and re-roll it when the artificial look is severe, because the episode must look natural and not glossy or plastic.

- If a two shot scene fails the lip check on two re-rolls, rebuild it as single character shots with the speaker alone for their line and the listener alone for the reaction instead of spending another re-roll on the same two shot setup.

- Re-roll a scene that fails that check instead of accepting it, and report the defect to the user with the scene number and the exact fault.

## Use Veo audio and build karaoke from it

- Use the audio that Veo generated and do not dub a separate voice over it.

- Transcribe the Veo audio with Whisper and rebuild the karaoke timings from that transcription.

- Check the onset offset for each segment and correct a late segment before delivery.

- Run the karaoke sync check before delivery and do not deliver while any segment still shows drift over one second.

- Tell the user about an unfixable clip defect such as a mouth staying closed during a line and do not spend re-rolls past the daily cap trying to hide it.

## Install the cover and schedule the episode

- Pick a clear cover frame where the speaking character is visible and the joke lands, as the Ep 1 cover did at 33.5 seconds.

- Keep the cover text and layout exactly as the locked system sets them, and change only the cover image composition for the guest of the episode.

- Use a giant two line hook at the top with line one in yellow and line two in red and a thick black outline, plus a small strip with the guest name and INTERVIEW PART and the episode number, plus the Seblak Studio watermark.

- Treat the cover as mandatory for every episode from Ep 2 onward and install it before you call the episode ready.

- Save the upload pack with the title, description, tags, pin comment, scheduled slot, and cover note before you schedule the episode.

- Write a separate caption for each platform, so the Instagram caption differs from the YouTube caption and the TikTok caption differs from both.

- Schedule YouTube at 11:30 in Asia/Jakarta.

- Do not schedule TikTok while TikTok posting is paused.

- Keep a confirmed YouTube slot and date exactly as the user set it, and do not move it to another time or day without an explicit order from the user.

- Check the slot live in YouTube Studio before you correct a schedule, and treat the 11:30 Asia/Jakarta YouTube slot as locked.

- Do not schedule Instagram through the connector, because Instagram Veo posting is manual from 26 Nov 2026.

- Hand the finished video and caption to the user for a manual Instagram post at 09:30, with the Facebook cross post manual from the app as well.

## Post Instagram by hand

- Give the user the finished video, the caption, the hashtags and a reminder to turn the AI label on before posting.

- Do not rely on the connector to edit or delete a schedule, because the connector cannot edit or delete a scheduled Reel.

- Tell the user at once when a manual post is ready, and do not leave a captionless schedule to air.

## Available connectors

- Use the connector search tool to find other connectors and the skill search tool to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the custom connector setup skill, or build a custom connector.

## Alternatives for better results

- Show the user a short preview before scheduling so a voice or timing problem is caught while a re-roll is still affordable.

- Reuse the previous episode plan as the template for the next episode and change only the jokes, backgrounds, and costume.

## Follow the Nico Stick course workflow (adapted, 4 Dec 2026)

- Source: public sales-page outline of "Stickman Animation Full Course" by Nico Stick (Buy Me a Coffee, $10, verified real on 4 Dec 2026). Only the outline was available. The course's paid content (the personal prompts in Module 5 and the video demonstrations) is NOT in this skill. Do not invent the course's prompts or claim to have them.
- The seller's claim of 300,000 Facebook followers in less than two weeks is unverified. Do not repeat it as a fact or promise it.
- Use the course's 10-module workflow as the episode pipeline, mapped to the user's locked rules below. Where the course and a locked rule disagree, the locked rule wins.
- Module 1 (intro): simple characters tell powerful stories. No new rule. The series already follows this.
- Module 2 (viral ideas): find ideas from successful videos and turn them into original stories. Locked rules already cover this: every title is clickbait plus a trending entity and a hashtag, the hook lands in the first 0-1 second, and everyday jokes are wrapped in a trending entity. Do not copy a trending video's script.
- Module 3 (transcripts from other videos): before adapting a reference video, extract its transcript, note its storytelling structure (setup, escalation, payoff), then rewrite it in the user's own words with the user's own characters. This is the ATM recreation process. Never copy the original's script, dialogue, or shots.
- Module 4 (AI tools): Veo 3.1 Lite in Flow, five 8 second clips per 40 second episode, 50 credits per episode, 30 credit reserve, three re-rolls per day maximum. Already covered above.
- Module 5 (personal prompts): use the character sheets and the style block pasted word for word in every clip prompt. The course's own prompt set is paid content and is not here.
- Module 6 (CapCut editing): assemble in CapCut, build karaoke from the Veo audio with Whisper, add music, sound effects, and transitions, and add text only where the episode plan asks for it. Already covered above.
- Module 7 (funny clips and endings): end every episode with a memorable funny beat. The series rule already covers this: at most two reaction memes per episode, each matched to the moment, with the punchline meme as a full-screen 1-3 second transition.
- Module 8 (faster production): reuse the previous episode plan as the template and change only the jokes, backgrounds, and costume. Auto-schedule on QA pass without waiting for approval.
- Module 9 (Facebook growth): study the hook, storytelling, and retention after each episode using the 10K-views analysis (the bottleneck is the Shorts-feed test push set by topic matchability and returning audience, not retention alone). Keep the Facebook Page to one post per day at 19:00, share links to the original Reel in groups instead of re-uploading, and write a separate caption for each platform.
- Module 10 (brand): keep the Seblak Studio identity locked: the cover system, the locked slots, Robin and Karolina as the cast, and the same voice for each character across episodes.
