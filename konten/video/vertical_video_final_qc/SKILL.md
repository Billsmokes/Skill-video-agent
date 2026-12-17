# Vertical Video Final QC

## Check the rendered file before delivery

- Extract frames from the finished MP4 at the start and the end and at every scene change, then view each frame yourself before you deliver the video.

- Treat a render exit code of zero as proof of nothing, because a file can render cleanly while still carrying a visible defect.

- Never repeat a quality claim from an earlier check, and never call a video passed until you have viewed the frames of this exact file.

- Stop the delivery and fix the generator or the source asset when a frame fails, then re-extract and re-view the fixed frames.

## Check the hook in the first two seconds

- View the first two seconds frame by frame and keep only the headline and the hero image in that opening.

- Remove any stage box and counter and production label from the opening, because an overloaded first frame loses viewers before the story starts.

- Keep the headline short enough to read at a glance on a phone and keep it inside the safe zone.

- Check that something moves in the first second, because a still screenshot fading in does not hold attention.

## Check images, labels and text over video

- Search every viewed frame for production labels such as ILUSTRASI and remove any label that was only meant for the build.

- Check that illustrations fill the frame by scaling to fit, and reject any illustration that is centre cropped in a way that cuts its subject.

- Check that every karaoke word and caption stays fully visible and inside the frame for its whole duration.

- Check text over moving video for contrast on the brightest frames, and add a backing shape or move the text when bright video makes it unreadable.

- Check that no text is cut off and no text sits under platform interface areas at the top or the bottom of the frame.

## Check voiceover, text and clip agree segment by segment

- Build the segment list from the script and the voiceover timing before you view frames when the video has voiceover segments, with the start and end time and the spoken line for every segment.

- Add a frame near the start, near the middle and just before the cut for every segment to the scene change frames, because a clip can change inside one scene.

- Compare the spoken line, the on-screen and karaoke text and the clip subject in each frame and pass the segment only when all three are about the same fact or subject.

- Check each boundary and fail the segment when the next clip or text appears while the voiceover is still on the previous segment, or when the clip or text lags behind a voiceover that has already moved on.

- Check every segment point by point on the first example of a new format before you call it finished, because a format with no track record has no proven timing to trust.

- Fix the clip choice or the timing source for a failed segment, then re-extract and re-view that segment and its neighbours, since shifting one boundary moves the next one.

- Do not deliver, upload or schedule the video while any segment still shows a mismatch, and name the segment and its time range when you report the failure.

## Verify named assets before you recommend them

- Verify that a named music track exists and that its licence allows the planned use before you recommend it to the user.

- Check the track name against its source catalogue and do not rely on memory of a title.

- Tell the user at once when a track you named does not exist, name the verified replacement you checked, and do not repeat the unverified name.

## Check a cover still in the Instagram grid crop

- Check a cover still in the Instagram grid crop before you deliver it, because the grid crops a 9:16 cover to a square and not to 3:4.

- Keep every word and logo inside the centre square box from y 420 to y 1500 in a 1080 by 1920 cover, and rebuild the cover when any text or logo falls outside that box.

- Check the TikTok 3:4 crop separately with its own box from y 240 to y 1680, and use a separate cover file for each platform when one box cannot hold both.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for a fresh viewing of the opening frames when a hook still feels crowded after one fix, because a second pair of eyes catches clutter faster than another render.

- Rebuild one scene at a time when only one scene fails, so a single defect does not force a full re-render.

- Run the word timing check in [Karaoke Sync Verification](~/workspace/custom-skills/video/karaoke_sync_verification/SKILL.md) beside this segment check when the video carries karaoke captions, because word timing can pass while the clip shows the wrong subject.
