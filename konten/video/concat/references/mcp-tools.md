# Concat MCP tools (50, v0.2.13, live tools/list 8 Des 2026)

Schemas are generated from the API types; see references/api-schema.json for the full type definitions.

## captions_add

Places a run of captions in one undoable step: one title per entry, from `start` to `end` seconds, on a caption lane of their own above the picture (its id is `createdId`; restyle them all at once with `edit_apply` and a `setCaptionLook` command). `style` applies to all of them (its `content` i

Args: captions, offsetY, path, style — required: path, captions

## clip_add

Places a clip of a media item (`mediaId`, from the bin) on a lane (`trackId`, from `timeline_read`) starting at `start` seconds. Its length is the media's (5 s for a still). `rippl

Args: mediaId, path, ripple, start, trackId — required: path, mediaId, trackId, start

## clip_frame

Sizes a picture to the frame in one step: `framing` "fit" shows all of it (bars where the shapes differ), "fill" covers the frame and crops the overhang. Where the clip's scale is 

Args: at, clipId, framing, path — required: path, clipId, framing

## clip_masks

Sets a clip's masks, top first; an empty list takes them all off. Each is {source: {kind: "shape", shape, width, height, roundness}, mode, x, y, rotation, scale, feather, expand, o

Args: clipId, masks, path — required: path, clipId, masks

## clip_speed

Plays a clip faster or slower: `speed` from 0.0625 to 16 (2 is double speed). The same stretch of source is kept, so the clip's length on the timeline changes.

Args: clipId, path, ripple, speed — required: path, clipId, speed

## clip_stabilize

Takes the camera's shake out of a video clip, or with `stabilize: null` stops. `smoothness` 0-1 (low keeps pans and removes jitter, high leaves only the slowest moves), `maxZoom` (

Args: clipId, path, stabilize — required: path, clipId

## clip_transform

Sets a picture's placement; only the fields given change. scale 0.05-8 (1 fits the frame), offsetX/offsetY as fractions of the frame's width/height from the centre (positive is rig

Args: clipId, offsetX, offsetY, path, rotation, scale, stretchX, stretchY — required: path, clipId

## clip_trim

Moves one edge of a clip by `delta` seconds of timeline: `edge` "start" with a positive delta shortens it from the head (the picture does not slide), "end" with a positive delta le

Args: clipId, delta, edge, path, ripple — required: path, clipId, edge, delta

## clip_update

Changes only the fields given in `patch`: volume (gain, 1 is unchanged, may exceed 1), fadeIn/fadeOut (seconds), opacity (0-1), muted, flipH/flipV, blend, crop (fractions off each 

Args: clipId, patch, path — required: path, clipId, patch

## clips_add_sequence

Lays several media items (`mediaIds`, from the bin, in order) end to end starting at `start` seconds, each its media's length (5 s for a still), in one undoable step. With no `trac

Args: mediaIds, path, ripple, start, trackId — required: path, mediaIds, start

## clips_bounds

Each title's and shape's painted block in the active timeline, as the renderer measured it: `width` and `height` as fractions of the frame, and `offsetX`/`offsetY`, where the block's centre sits from the clip's position. Sizes are before the clip's scale.

Args: path — required: path

## clips_move

Moves clips in one undoable step: each to a new `start` (seconds, at least 0) and `trackId`. Unknown ids are skipped.

Args: moves, path — required: path, moves

## clips_move_to_new_lane

Moves clips onto a lane made for them, in one undoable step: each to a new `start` (seconds), the lane on top or with `bottom: true` under every other. Its id is `createdId`. A move that lands no clip makes no lane.

Args: bottom, moves, path — required: path, moves

## clips_remove

Deletes clips from the active timeline. `ripple: true` closes the gaps they leave on their lanes, and on the main lane the other lanes follow while the timeline's linkage is on (`t

Args: clipIds, path, ripple — required: path, clipIds

## clips_split

Cuts each named clip in two at `time` seconds on the timeline. The first part keeps the id; the second gets a new one. Clips the time does not fall inside are left alone.

Args: clipIds, path, time — required: path, clipIds, time

## concat_version

What this Concat speaks: the API version, the build, its capabilities, and how this MCP server reaches it (`mcp.mode`: "window" when it goes through the open Concat window's server

Args:  — no required args

## edit_apply

Applies any one edit command to an open project, as one undoable step. `command` is an object tagged by `op` - every edit the window can make is one, with the same limits and refus

Args: command, path — required: path, command

## edit_redo

Steps an open project's history forward one edit.

Args: path — required: path

## edit_undo

Steps an open project's history back one edit (a batch is one edit).

Args: path — required: path

## effect_key_set

Puts a key on one parameter (`key`, from `effects_list`) of one effect in a clip's chain (`entry`, its index in the clip's videoEffects, from 0) at `at` (a fraction of the clip's l

Args: at, clipId, ease, entry, key, path, value — required: path, clipId, entry, key, at, value

## effect_layer_add

Places an effect or look as a layer over the timeline: from `start` for `duration` seconds (5 s when absent), it treats everything beneath it. `effectId` is a package id from `effe

Args: duration, effectId, name, path, sound, start, trackId — required: path, start, effectId, name

## effects_list

Every effect package this build has - id, name, kind ("effect", "filter", "audio", "transition" or "generator"), category and each parameter's key, range, default and unit - so an 

Args: kind — no required args

## export_cancel

Stops a running export job at its next frame; it then ends as "cancelled".

Args: job — required: job

## export_start

Starts rendering an open project's active timeline to `output` (an .mp4 path), as the window's Export does. Returns at once with a `job` id; follow it with `export_wait` or `export

Args: codec, colorRange, crf, hdr, height, output, path, preset, rateDen, rateNum, tenBit, width — required: path, output

## export_status

How an export job stands, at once: `state` ("running", "done", "cancelled" or "failed"), `stage` ("cutout", "stabilize", "rendering", "mixing audio" or "muxing"), frames done of to

Args: job — required: job

## export_wait

Waits for an export job to end, up to `timeoutSeconds` (60 by default, 600 at most), reporting progress as it goes, and returns its status as `export_status` does. If it is still r

Args: job, timeoutSeconds — required: job

## keyframe_clear

Removes the key on `property` at `at` (a fraction of the clip's length), if there is one.

Args: at, clipId, path, property — required: path, clipId, property, at

## keyframe_set

Animates a clip: puts a key on `property` (scale, offsetX, offsetY, rotation, opacity, volume; a mask's numbers are `mask_key_set`'s) at `at`, a fraction of the clip's length from 

Args: at, clipId, ease, path, property, value — required: path, clipId, property, at, value

## mask_key_set

Animates one of a clip's masks: puts a key on `number` (x, y, rotation, scale, feather, expand, opacity, width, height, roundness) of the mask `maskId` at `at`, a fraction of the c

Args: at, clipId, ease, maskId, number, path, value — required: path, clipId, maskId, number, at, value

## media_import

Adds a file (an absolute path) to an open project's media bin, as dropping it on the window does. The new item's id is the summary's `createdId`; place it on the timeline with `cli

Args: file, path — required: path, file

## media_probe

Reports what is inside a video, audio or image file - duration in seconds, streams, frame size and rate, codecs - without changing any project.

Args: path — required: path

## preview_frame

Renders the true composited frame at `time` seconds on an open project's timeline and returns it as an image to look at - titles, effects and transforms included. Without `width` a

Args: height, output, path, time, width — required: path, time

## project_close

Closes an open project. With `save: true` it is saved first; otherwise unsaved edits are dropped.

Args: path, save — required: path

## project_cover

Writes the project's cover to `output` as a PNG: the picture or frame set with `edit_apply` and a `setCover` command ({"kind":"frame","time":s} or {"kind":"picture","path":file}), or with none a frame early in the edit. `width` and `height` default to the timeline's.

Args: height, output, path, width — required: path, output

## project_create

Creates a project folder named `name` inside the existing directory `location`, and opens it. `video` sets the frame and rate (1920×1080 at 30 fps when absent). Returns the project

Args: location, name, video — required: location, name

## project_get

An open project's full state: every timeline, clip field, media item and setting, as the editor holds it. Large; `timeline_read` is usually enough.

Args: path — required: path

## project_list

The projects this machine opened most recently, newest first: each one's folder `path`, name, frame size and rate. A project is a folder; every other project tool names it by that 

Args:  — no required args

## project_open

Opens a project folder so it can be read and edited. Opening one already open returns it as it stands, unsaved edits included. Refused when the Concat window has that project open.

Args: path — required: path

## project_save

Writes an open project's document to its folder; edits are only in memory until this is called. `name` renames the project as it saves.

Args: name, path — required: path

## project_set_video

Sets the active timeline's frame (width, height in pixels) and rate (rateNum/rateDen frames a second, e.g. 30000/1001 for 29.97) as one undoable edit.

Args: path, video — required: path, video

## shapes_list

Every card on the Stickers page, in order: its `id` and the `style` it places. Lay one with `edit_apply` and an `addShapeClip` command carrying the card's style, so it lands as the editor's own card would.

Args:  — no required args

## template_instantiate

Makes a project from a template - `template` (its folder), `location` and `name` as for `project_create` - with every slot filled by a file (`fills`: [{mediaId, file}]). Opens it a

Args: fills, location, name, template — required: template, location, name, fills

## template_list

The template library: each template's folder, name and the slots (placeholder media ids) a project made from it must fill.

Args:  — no required args

## timeline_background

Sets what shows behind pictures that do not cover the frame, on a whole timeline (`timelineId` from `timeline_read`): `{"kind": "none"}` (black), `{"kind": "blur", "amount": 0-1}` 

Args: background, path, timelineId — required: path, timelineId, background

## timeline_linkage

Turns linkage on or off for a timeline (`timelineId` from `timeline_read`, `on`). On - the default - a ripple on the main lane (the lowest one with a picture) moves the other lanes

Args: on, path, timelineId — required: path, timelineId, on

## timeline_read

An open project's active timeline as a compact summary: frame size and fps, the lanes (`tracks`, top to bottom, with their ids), every clip in time order with its id, kind, track, 

Args: path — required: path

## title_add

Places a title (text over the picture) at `start` seconds for `duration` seconds (4 s when absent). `style` sets the words and look - `content`, `fontFamily`, `fontSize` (fraction 

Args: above, duration, offsetY, path, start, style, trackId — required: path, start

## title_clear_word_styles

Gives a title's words back to its own look: every look of their own between the characters `start` and `end`, or on all of its words when they are left out.

Args: clipId, end, path, start — required: path, clipId

## title_style_words

Gives some of a title's words a look of their own, as dragging over them in the window's Text tab does: the characters `start` to `end` (counted in characters of the title's text, 

Args: clipId, end, patch, path, start — required: path, clipId, start, end, patch

## track_add

Adds a lane to the active timeline: on top, or with `bottom: true` under every other. Its id is `createdId`.

Args: bottom, path — required: path
