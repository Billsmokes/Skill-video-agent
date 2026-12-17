# Shorts Upload Pack

## Deliver the complete package the first time

- Assemble the whole package before you send anything and do not send the video or link alone and wait for the user to ask for the rest.

- Check the package against this list before the first delivery message: the video or image itself, the cover image for each platform that needs one, the description, the pin comment when the format uses one, the day and date and time with its timezone, and the AI label call.

- State the day and date and time up front in the header message, or state plainly that it is unscheduled with its manual posting window when no slot is set.

- State the AI label call up front as on or off with one short reason, such as real visuals with an AI voiceover, so the user never has to ask whether to turn it on.

- Say in the header when a piece does not apply to this format, such as no pin comment for an image post, instead of omitting it silently.

- Send the cover image in the same delivery as the video, labelled by platform when there is more than one cover.

- Treat a delivery as incomplete when any applicable piece is missing and finish that piece before you report the work as ready.

## Save one canonical copy file

- Create one copy file per finished item beside the finished video or image before you send anything.

- Name the file with the episode or edition identifier and the word copy so you can find it again later.

- Put the title, the description, the pin comment, the call to action, the hashtags, the scheduled slot in Asia/Jakarta or the manual posting window, the AI label call with its reason, the cover file for each platform, the thumbnail note, the related video note, and the download link expiry time in that file.

- Keep hashtags out of the title.

- Read the file back after you write it and use only its text when you answer later questions about the copy.

## Deliver copy the user can paste

- Send each piece of copy as its own separate message with nothing else in it.

- Send the header first, then the video or image and its cover, then the title alone, the description alone, and the pin comment alone when the format uses one.

- Put explanations, links, and questions in separate messages outside the copy.

- Answer a later question about the copy by quoting the saved file instead of rewriting it from memory.

- Tell the user the file path and the link expiry time outside the copy when you deliver the links.

## Check a manual YouTube upload

- Check the scheduled time in YouTube Studio against the saved file before you confirm it.

- Confirm the category, the language, and the audience setting recorded in the copy file.

- Confirm visibility stays Private until the schedule is set and then changes to Schedule.

- Confirm the thumbnail, the related video choice, and the title spelling before you confirm the upload is ready.

- Warn the user when a download link expires less than one hour after the scheduled slot and ask for an earlier download.

- Stop and ask the user when a Studio field does not match the saved file instead of guessing the intended value.

## Upload the YouTube thumbnail and pin the comment in Studio

- Use a live browser task in YouTube Studio to upload the cover and do not use the YouTube thumbnail API for this channel.

- The API returned 404 on repeated tries for LF3 and LF4 and Ep 19 and Transparansi while the Studio upload worked.

- Upload a cover in Studio only when the video has no custom cover yet and record that it is a new cover in the copy file.

- Replacing a cover that already exists fails in the cloud browser because the Ubah button does not respond so leave a replacement to the user or to another browser and do not retry it in the cloud browser.

- The Studio mobile app cannot upload a custom Shorts thumbnail so use Studio on a computer or Chrome in desktop site mode and note that the YouTube app only lets the user pick a frame from the video.

- The YouTube API has no method to pin a comment so never promise an automatic pin and pin the comment by hand in Studio after the video airs.

- Deliver the pin text through the call to action reminder at airtime so the user can pin it in about ten seconds and record in the copy file that the pin is manual.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [YouTube Studio](https://studio.youtube.com/) for uploading and scheduling a Short and for checking its title, description, audience, thumbnail, and scheduled time. Carry the exact copy from the saved file into the upload task and verify the scheduled time shows the intended time in Asia/Jakarta.

## Alternatives for better results

- Ask the user for the scheduled slot and the thumbnail choice before you render when either is still open, so the copy file is complete at delivery.

- Reuse the previous episode copy file as the template for the next episode and change only the episode details, so the format stays stable across the series.
