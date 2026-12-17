# 2D motion-design animation

Blocking with holds, easing, anticipation, overshoot, secondary action, boil, morphs and simple rigs, as taught in
After Effects (AE), translated to free tools (Fusion, Blender, web, Remotion). "Untested" = not tried
here. Exact parameters, steps and check tags (`verified [frame]`/`heard` = voice-over only) are in the detail files
below. See also [principles.md](principles.md), [timing-and-graph-editor.md](timing-and-graph-editor.md),
[2d-frame-by-frame-and-cutout.md](2d-frame-by-frame-and-cutout.md), [acting-and-faces.md](acting-and-faces.md),
[smears-and-vfx-planes.md](smears-and-vfx-planes.md), [cycles-and-locomotion.md](cycles-and-locomotion.md).

## Currency: renamed/removed features

- Properties panel standard since AE 2022 (Window > Properties), instead of twirling timeline groups.
- Gaussian Blur (Legacy) is Obsolete: use Gaussian Blur. Set Matte ships, but since AE 23 a track matte can point at
  any layer — prefer Track Matte (30, 33, 37, 39 name Set Matte as taught). Wiggle/Offset Paths, Twist, Repeater, Taper
  remain in the shape menu. Puppet Pin remains (Pin tool, AE 2025); Ben prefers rebuilt shapes over raster pins/warps.
- Motion v2 → Motion 3. "Duik Ik" → Duik Angela, free. Roto Brush 3/Object Selection replace hand masks. AnimDessin 2
  unsupported on new Photoshop: native frame animation, Rough Animator, Krita or Grease Pencil instead.

## Blocking

### 1. Block with holds, ease later, then secondary

Import layered Illustrator/PSD as a composition (Retain Layer Sizes), colour-label, parent parts to head, head to a
null. Key the biggest property first (rotation, then position) with hold keyframes (Toggle Hold, or Ctrl+Alt click);
act the sound aloud for the beat. Passes: detail shapes; regular keys + anticipation/overshoot + F9 handles; secondary
(13); grit (20). One comp per pass (`a01_Blocking`…`a04_Details`) for client rounds. Easing hides bad timing — send
blocking early, before texture; three rough holds already read as tension. Free: Blender Constant, then Bezier; Fusion
Step In/Out then smooth (untested); web `steps(1)`/quantised `interpolate`, then `cubic-bezier`. Never ease before
timing is agreed; controllers are empties/bones, not parts.

### 2. Uneven spacing to sell an impact

Rotation keys bunched early, last gap huge, no ease into the hit, hold after. Even spacing = smooth; accelerating
spacing then a stick = force; centring the middle key kills it. Free: ease-in ending on a hold
(`cubic-bezier(0.7,0,1,0.4)`, author's numbers).

## Easing and the graph editor

### 3. Easy Ease, value graph and speed graph

Easing changes speed, not duration: eased starts behind linear, passes it mid-way, lands on the same frame. F9, Graph
Editor. Value graph shows direction (Ben's preference); speed graph is one bell hump rest-to-rest, and the only choice
for a Path (no value). Separate Dimensions before shaping; learn the editor before plugins. Steeper = snappier; slow
ease-in feels floaty — shorten time first. Linear suits things already moving. Free: Blender `T`/`V` Auto Clamped;
Fusion Spline Smooth; web `cubic-bezier(0.65,0,0.35,1)`.

### 4. Steep ease recipes

Most travel in the first/last few frames; shorten distance or trim, not handles. Only rows 1–2 are Ben's panel values;
the rest give the shape.

| Use | Curve or edit |
| --- | --- |
| Blast-in slide, two words | `cubic-bezier(0.02, 0.96, 0.03, 0.98)`, shorten travel |
| Eyelid drop, stinger gag | `cubic-bezier(0.97, 0.02, 0.98, 0.06)`, pair with hold |
| Snappy type arrival | First speed handle far right, last far left, small start offset |
| Sink 104%→100% as text lands | Value graph, first handle straight down, last far left; blur 20→0 |
| Impact, shards burst then drift | First handle fully left, drag end keys later for the tail |
| Ring/size hit 400→800 | Value graph, first handle vertical, last horizontal |
| Explosion scale 0→100, 22 f | F9, first handle pulled to shoot up and flatten (heard) |
| Path morph, maximum ease | F9, speed graph, both handles far out, 12 f total |
| Approach from far (grid tunnel) | Slow start, near-vertical end rise on Size |

Free: Blender Vector handles then pull; Fusion spline handles; Remotion `Easing.bezier(...)`.

### 5. Anticipation and overshoot

Wind back, whip across, overshoot, settle — snap under ~10 frames. Keys: opposite the move, main move, past target.
Separate Dimensions, delete Y, F9 X, first/last handles long, middle handles at each other. Two-key version: first
out-handle pulled so the curve dips below start (sudden acceleration; fine for small fast moves). Held pose never flat
— tilt the handle. Works on Rotation/Path/Scale; the anticipating object gets looked at. Parent-null dip (90% before
a burst, up, dip, hold low, rise) makes a morph one object. Free: Blender key X earlier+opposite; Fusion Center X
(untested); web `interpolate(...,[0,-d,end])` or CSS -3%/103%.

### 6. Bounce: linear on impact, eased at the apex

Ease only apex keys; bottom keys linear, so impact is at full speed. Falling drop: Separate Dimensions, delete X,
F9 Y, Fit All Graphs, first handle up. Free: Blender Auto Clamped apex / Linear impact; web `cubic-bezier(.33,0,.67,1)` rise, `cubic-bezier(.55,0,1,.45)` fall (author's).

### 7. Arcs and spatial interpolation

AE bends position paths by default. Set Spatial Interpolation to Linear (right-click keys or Preferences default);
draw arcs deliberately with Convert Vertex — eyes/limbs on slight arcs, "very few things in the natural world move in
straight lines". Identical middle keys + auto-Bezier add an unkeyed bump. Free: Blender per-axis F-curves (motion
paths to check); Fusion Path, Linear points.

### 8. Loops: speed never zero, ping-pong

Copy first key to the end, one frame past the visible end, `loopOut("cycle")`. Figure-eight: Convert Vertex rounds
the path. Lift handles so speed never reaches 0, with fast/slow variance; circles in/out get F9 on every key. Blur
10, 60, 10, 60 peaks at fastest motion. Ping-pong pulse: two keys each on Position, Size 50→150, Roundness 1→75
(never 0), Stroke 30→10, F9, `loopOut("pingpong")` on Position, Copy Expression Only to the rest. Key extremes only;
check the seam. Free: Blender Cycles (Mirrored = ping-pong); Fusion loop (untested); web `Math.abs(((frame/period)%2)-1)`.

### 9. Retime a keyframe set

Alt-drag first/last selected key: spacing and easing scale together. Rove Across Time evens spatial speed (heard).
Scaled keys can land between frames — check at 12 fps. Free: Blender `S` frame axis (skill rule 10); web multiply offsets.

### 10. Hold keyframes, flashes, stepped blinks

Toggle Hold: property steps like a drawing. Opacity 100→0 holds flick like a loading cursor. Closed-eye opacity
keyed exactly reverse to open eyes (never both); brow drops on close. Free: Blender Constant; Fusion Step In/Out; CSS `steps(1)`; Remotion `Math.floor(frame/2)*2`.

### 11. Ease Copy and paid graph helpers

Free EaseCopy shares one curve across Position/Scale/Rotation/Path with overlap offsets (Copy/Paste Ease; Value,
Pass-through). Native AE copies keys, not Bezier shape between properties. Flow/Motion 3 paid, ideas only; learn the
editor first (3). Free: Blender Ctrl+C/V keeps handles; Fusion copy spline; web shared easing constant.

### 12. Deliberate linear, and match cuts

1970s: two linear keys, pauses, linear fades; eased scale breaks the era (heard). Match-cut push: A 100→105% to the
last pre-cut frame (ease out, accelerate in), B 105→100% from frame one (ease in); 5% may be too much; Position/
Rotation too. Free: VSE Transform F-curve; Remotion `Easing.in`/`out`. Match subject/motion/composition, or time a
2-frame wipe to a voice-over word.

## Secondary action and overlap

### 13. Secondary action from momentum

Attached things move after the body stops (car-brake: lag 1–2 frames, overshoot). Driver body Y (4 keys); child
Rotation at the same times, lean past at the low point, overshoot at the rise, settle, nudge 1–2 frames later, Ease
Copy the curve. Legs counter-rotate; hair/head delay. Free: offset F-curve keys; Remotion `spring` + `delay`.

### 14. Wave principle for cloth, hair and tails

Soft things move as a travelling wave: base leads, tip follows (why a tail whips). Frame by frame, care most about the
leading edge. Procedural: Wave Warp + a rotation pair so it is not "underwater and perfect". Values in detail file.

### 15. Keep a still character alive

Many small offset moves: head parts parented to head, anchor at neck, head keyed "very slightly"; brows, cheeks,
glasses shine, sword (anchor at scabbard, opposite head), coat/straps (in, breathing out), each on its own timing;
lips ~110%→90% (more looks broken); comp push-in 78→79.2%. Approve before texture (grain slows edits). Head leads, parts counter-move.
Free: Fusion Transform per part; Blender empties/bones; web `transform-origin` at neck.

### 16. Parallax and loops from copied keys

Depth = relative speed. Parent each hill to the one in front, same end key, farther layers nudged less at the start,
ease nearest and copy it. Snow/trees: one flake keyed top-off-screen to below bottom, drift + rotation, Alt-drag last
key slower, duplicate/offset; one wind; front larger/faster. No AE 3D camera (scale compensation). Free: Blender Z
planes + dolly; web depth multiplier/index phase.

### 17. Show the result: splash and drip

Drawn consequence = real hit. Splash: biggest pose first, shrink frame one, grow/push peaks ~0.5 s later, sink so
peaks arc. Drip: accelerating fall, pen-drawn shape at the surface, layers trimmed together (same vertex count).
Water frame by frame: asymmetrical, more frames at arc tops, droplets land apart with mini splashes; mass sets size
(pebble ~6 f, rain ~8 f). Steps in detail.

### 18. Smears and blob transitions

Elongate only on the fastest frame, subtle; sell with anticipation/easing, not smear detail. Liquid: trailing blobs
slower/farther as it decelerates, stretched as it accelerates, ~3 hard in-betweens; droplets never sync. Rebuild as
shapes re-posed every 2 frames. Free: Grease Pencil, Krita, Rough Animator.

## Hand-drawn feel

### 19. On twos: Posterize Time

Adjustment layer, Posterize Time, Frame Rate 12 (12.5 = twos at 25 fps). Character twos + background ones: one top
layer steps both. 12 fps = character/texture; smoothing = soap opera. Free: Blender 12 fps/Stepped 2; Remotion
`Math.floor(frame/2)*2`; CSS `steps(n)`. Not on audio hits. Contact foot at ground speed (22).

### 20. Wiggle Paths boil and flame on twos

Boil: Wiggle Paths + Posterize 8 fps (values in detail). Turbulent Displace ruins angular styles. Flame: Path every
2nd frame, S-path diamond, hold keys, CC Wide Time fake onion (hide after), duplicate/offset; 1-frame 50% duplicate
cross-fades drawings. Free: Grease Pencil Noise at `floor(frame/3)`; real onion skin in Grease Pencil/Krita.

### 21. Frame-by-frame cycles and bounces

Fewest drawings first, play before adding: walk Contact/Passing, run one leg offset, bounce rough path + extremes,
tick guide (more near extremes), in-betweens, face/extras, colour separate. Squash/stretch + face per beat. Counts in
detail; free: Krita, Grease Pencil, Pencil2D.

### 22. Run and walk cycle mistakes

(1) Limb length changes; (2) too little hip motion; (3) contact foot slips; (4) feet off arcs; (5) ignoring design
(break rules for the character; one foot grounded in a walk). Plot a dot/frame: walk = teardrop (lift, lower, slide
back constant), run kicks higher. Off-arc feet onto a smooth curve; contacts on the ground line. Free: Motion Paths/
dots; SVG polyline.

### 23. Shape-layer cleanup over roughs

Pen shape over rough, low opacity, key Path, nudge/frame; one limb, offset copy for the other. Group order Stroke,
Shading, Fill. Same point count always. Comps in detail. Free: Grease Pencil rough/clean + onion; SVG `d`.

### 24. Assembly: Sequence Layers, PSD, stop motion

PSD as composition (Retain Layer Sizes), Alt+] to one frame, Sequence Layers stair-step. Element/layer, statics 3–4×
("boil"), colour separate from line; loop by duplicating/pre-comp. Painterly: 12 fps + paper Multiply. Stop motion:
12 fps, Sequence, stabilise on a guide, shoot extra. PSD with embedded video may fail import; Fresco unverified. Free:
Grease Pencil Time Offset; Krita; Resolve sequence; sprite `steps()`.

## Shape layers and morphs

### 25. Path morph: first vertex and in-between

AE matches vertices by index: first vertex must sit similarly in both shapes (Mask and Shape Path > Set First Vertex);
delete extras, Convert Vertex handles, check winding. Rounded in-between blob at the middle key, one frame earlier on
the first half; halves identical at the swap, colour as holds. In-between sets the mood — keep the design language (curves, no straight edges).
Extra keys keep handles sane; 4–5 hand-drawn frames often beat a morph hack. Free: rotate point array, equal counts
(`interpolatePath`/flubber, untested); Blender shape keys, same order; Fusion Polyline.

### 26. Hide the swap in the fastest frame

Outgoing end and incoming start trimmed to the same frame at peak speed, one parented to the other; snap ≤12 frames,
maximum ease (4). Yin-yang/cup builds in detail. Free: Fusion Polygon masks cross-faded at fastest frame; Grease
Pencil shape keys; web element swap + CSS blur.

### 27. Shape parameters spanning two shapes

Circle→square: Rectangle Roundness max→0 (never key exact 0 where a sharp frame is unwanted). Squash via ellipse `Size`
(one axis 0), not Scale, so stroke width stays. Free: `border-radius` 50%→0, SVG `rx`, `non-scaling-stroke`, Fusion
corner radius.

### 28. Mirror a half shape

Half shape only; better than Flip: delete copy's keys, Alt-click Path stopwatch, pick-whip to the other layer
(`thisComp.layer("Spade Half - Right").content("Group 1").content("Path 1").path`), flip Horizontal by transform.
Mirror effect breaks under scaled/rotated pre-comps; mandalas: quarter + Mirror at centre, duplicate at Reflection
Angle 90. Copy With Relative Property Links: one Fill drives many. Pitfall: centre off by a pixel = thin gap. Free:
Blender Mirror / negative-scale shared data; Fusion X scale -1; SVG `<use>` `scale(-1,1)`.

### 29. Per-letter stretched type

Shapes from Text, key each letter's Path, points dragged right at first key: speed = stretch. Three hold steps (full,
less, final), stagger 2 frames, each hold striking alone, use sparingly. Steps/free routes in detail.

### 30. Gooey blur plus alpha levels

Gaussian Blur + Levels on Alpha, Input Black/White close with a small gap: text melts, words morph, stroke corners
round. Touching levels = hard pixel edges; same blur every frame or edges pop. Similar-length words morph best; render
is heavy. Values/builds/free routes (`feGaussianBlur` + `feColorMatrix` alpha `0 0 0 18 -7`; canvas blur+contrast) in
detail. Round Corners is simpler for rounded strokes.

### 31. Offset Paths burst and cel spread

Traced outline + Offset Paths keyed outward, blur + alpha Levels rounding miter points, 3 colours of delayed rings,
copies starting before frame 0 for a seamless loop. Cel spread: hand-drawn rings sequenced outward, 3 offset colour
comps. Amounts in detail.

### 32. Twist spiral, Repeater, impossible triangle

Twist + Trim Paths spirals a stroke out, Taper retracting to a solid cover. Repeater Scale X -100%: copies flip and
join (animate Offset, not Position); Rotation `360/12` = infinite zoom. Impossible triangle: three identical morphing
pieces at 120° in a pre-comp — one fix updates all. Values in detail.

### 33. Mattes: shine, shadow, clip to base

Matte (Track Matte today) clips a shine sweep, impact shadow or layer stack to a base shape. Preserve Underlying
Transparency clips layers above a base; Dissolve turns a gradient into dither grain; Stencil Alpha masks cut out
stop-motion (today Roto Brush 3). Builds in detail. Free: Fusion Stencil/Matte Control; Blender Alpha Over/Set Alpha;
web `mask-image`, `clip-path`, `source-atop`.

### 34. Gradients: beam and bubble

Beam: tall Gradient Fill rectangle, feathered mask, Scale Y 0→100 from bottom anchor, severe ease-out then long
ease-in, opacity separate, layered feathered base glow, 16 bpc against banding. Bubble: black-centre gradient mesh,
turbulent blobby matte, Screen (black vanishes), counter-rotating pair, Glow + 5% Noise vs banding. Values in detail.

### 35. Echo trail, radio waves, shards

Echo on a looping circle = trail worm (no-Echo recoloured copy = head); a delayed copy is a cheap trail anywhere.
Radio Waves on a zig-zag star mask = legacy starburst. Shards: pre-comp, one mask per piece, no gaps on shared edges,
Position from impact point with item 4's impact ease. Spray, Simple Choker, luma drip in detail.

## Character and rigging

### 36. Layer-per-part rig

Only what changes is redrawn. Import as composition, colour-code, parent eyes/ears→head→null, hand→arm, neck→body,
legs upper→lower. Design first: rigging after detail doubles link work. Rebuild details as shapes (predictable vs
Puppet/warp). Lifting knee: Rectangle → Bezier, two knee points, Path down/up, right edge back so the leg does not
lengthen. Decorative layer parented to main scales a stack with one key. Free: Grease Pencil/armature + Empties;
Fusion Transform chains (untested); nested groups + `transform-origin`. 3D: `rig-characters`.

### 37. Simple eye rig with nulls

Pupil matted by the eye white so it cannot leave the eye. "Pupil Controller" parents both pupils (Scale free for
dilation); "Eye White Controller" parents whites + pupil controller — a nudge reads as a head turn. Look-around:
controller keys, F9, hold, closer keys = faster pupils, severe ease, arcs (7). Lid/iris/reflection in detail. Free:
drivers/bone per control (untested); SVG `clip-path` + CSS-transform pupil group.

### 38. Blinks: open slow, close fast

Path open → closed below halfway a few frames later (top lid moves more) → open; opening ≈ double closing time. F9.
Second eye pick-whipped to the first (`content("Shape 1").content("Path 1").path`) or duplicate/flip comp. Cut-out:
stepped opacity holds (10), or lid dropping at `cubic-bezier(0.97, 0.02, 0.98, 0.06)` — uncanny/robotic after a long
wait. Eyes alone give any object life; humour comes from sentience. Free: `scaleY` lid / equal-point morph; Blender shape key.

### 39. Fake turn, mouth swaps, counter-rotation

Turn: Scale unlinked X 100%→89%, ears in/out on opacity holds (heard). Mouth: Smile/Closed/Open layers back to back,
or teeth matted inside the open mouth, Path keys opening slightly. Child upright on a spinning parent: Rotation
`thisComp.layer("Circle").transform.rotation * -1` (append `+ value` for own keys). Free: Blender Copy Rotation
Invert; Remotion `rotate(-angle)`.

### 40. Puppet Pin, plugins, Duik-free routes

Puppet Pin: three pins (elbow + ends) for arm sway, anchor at grip for rotation, pins on lips/hair, hand pinch via
pre-comp. Raster Puppet/mesh warps limit precision — rebuild as shapes. Duik Angela free/open source; Limber,
Joysticks 'n Sliders, Rubber Hose paid, ideas only. Duik-free: null controllers + parenting (36, 37), Rigify/Grease
Pencil armatures, Spine/Rive web (untested).

## Sources and licences

Free/name-your-price: Krita, Pencil2D, Duik, EaseCopy. Paid, ideas only: AE, Flow, Motion, Limber, Joysticks 'n
Sliders, Rubber Hose, Rough Animator, AnimDessin 2. Course/preview/email-form files are links to open, not downloads.

## Detail Files

- `~/workspace/custom-skills/video/motion-design-2d-handdrawn-detail.md` — Wave Warp, splash/drip, boil/flame, cycle
  values, cleanup comps, assembly (14, 17, 20, 21, 23, 24). Open with `muse.read` when building one.
- `~/workspace/custom-skills/video/motion-design-2d-shape-fx-detail.md` — swaps, per-letter steps, gooey Levels,
  Offset/cel, Twist/Repeater/triangle, matte/gradient, Echo/shards/spray/choker, eye detail, prices, check tags
  (26, 29–35, 37). Open with `muse.read` when building/checking.
