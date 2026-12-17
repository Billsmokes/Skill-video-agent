# 2D motion design — shape, matte and gradient detail

Exact parameters and step sequences behind `motion-design-2d.md` items 26, 29–35 and 37, plus the
paid-tool prices and the per-item check tags. Open this when building the effect.

## 26. Swap examples

- Yin-yang from two circles: a centred null (Ctrl+Alt+Shift+Y), parent both halves, key null Rotation
  with Easy Ease, slide the new layers so their first frame sits in the fastest rotation, optionally a
  short Path morph either side.
- Cup to circle: remove elements during the fastest movement, ellipse grows with `Size` keys, liquid
  is a black rectangle with the cup lines as Alpha Matte. Cup Size keys CUP TOP 400,0 and COFFEE TOP
  351,0 verified at 04:40; the rest of item 27 heard.
- Check: verified [rWUZ 4:55 stack, 2:03 result; 3EGu 01:06]; cup steps heard.

## 29. Per-letter stretched type steps

- Layer > Create > Create Shapes from Text, key every letter's Path, move the last key later, at the
  first key drag each letter's points off to the right. Hold keys: 2 frames partly on screen with the
  right points dragged far (stretch), 2 frames later less stretch, 2 frames later at the final spot.
  Stagger letters by 2 frames. Alternative: two keys with strong ease, no holds.
- Free: Remotion SVG path `d` quantised with `Math.floor(frame/2)*2`, or stepped `scaleX` with
  `transform-origin: left`. Blender: text to curve, lattice or shape keys on Constant (untested).
- Check: verified [1:50 five Path rows, 3:10 hold stagger, 4:22 result].

## 30. Gooey values

- Gaussian Blur then Levels with Channel Alpha, Input Black and White pulled close with a small gap:
  about 13100 and 13500 of 32768, Alpha Gamma 0.40; melt frame 15420 and 16191, Gamma 1.00. Touching
  gives hard pixel edges. Same blur on every frame or edges pop.
- Text morph: two layers crossfading 100/0 over 1 s to 3 s, F9; adjustment layer with Turbulent
  Displace (Size 50, Amount keyed 0 to 50 to 0, Evolution to about 180), Gaussian Blur keyed 0 to 100
  to 0, then Levels. The comp needs no background layer.
- Melt: one text layer per letter, a melt mat with Set Matte (Invert), letters fall with mirrored
  Rotation keys (-63, -38, +35, +67), a puddle shape key, blur keyed 0 to 150, a Bezier Warp for
  momentum. Today Round Corners on a shape layer is simpler for rounded strokes.
- Free: SVG `feGaussianBlur` then `feColorMatrix` alpha row `0 0 0 18 -7` (metaball standard);
  canvas `ctx.filter = "blur(Npx) contrast(20)"`. Blender compositor Blur then Color Ramp with tight
  stops on alpha (untested). Fusion Blur then alpha curve (untested).
- Check: verified [5mu8 2:40 and 5:00 values; MVeV 5:25 and 8:20 levels; Pmmv 03:35 dialog].

## 31. Offset Paths burst and cel spread

- Burst: trace an outline (Path key each frame, about 36 for 1.5 s), Add > Offset Paths, key Amount
  10 to 150 (up to about 850 to fill the screen). Miter joins leave points: add Gaussian Blur (about
  43 to 50) then Levels Alpha to round them. Duplicate in 3 colours, delay each ring, duplicate the
  set to fill. For a seamless loop start copies before frame 0. Free: SVG round `stroke-linejoin` with
  large `stroke-width`, or the gooey filter; Fusion Erode/Dilate (untested).
- Cel spread transition: draw about 27 rough rings outward in new shape layers, Alt+] to 2 frames
  each, Sequence Layers, 3 colour comps offset by 4 frames, a Stencil Alpha end layer, texture loop
  with `loopOut("cycle")` on Time Remap. Hold each drawn frame 2 frames and stagger. Free: Grease
  Pencil with 2-frame holds; SVG rings toggled by CSS `steps()`.

## 32. Twist, Repeater, impossible triangle

- Spiral from a line: a straight stroke with Add > Twist (Angle 900, leave Center at 0,0) and Trim
  Paths (Start 0 to 50 and End 100 to 50 around 1:00 draws both arms outward). Stroke Taper (AE 2020,
  Start and End Length 25%) retracts to 0 with the stroke width, about 255, so the last frames are a
  solid cover. Ease everything at once: finish keys, select all, F9, Speed graph, raise influence to
  about 50% (heard). Free: Blender Curve Spiral plus Trim Curve; SVG polar points with
  `stroke-dashoffset`.
- Repeater loop: a wave with Repeater Copies 3, Position 1920, Scale X -100% so each copy flips and
  joins the last; animate Repeater Offset, not Position. A shadow copy takes alpha with Track Matte.
  Infinite zoom: circles offset by half the loop period, work area one period; Repeater Rotation
  `360/12`. Free: SVG `<use>` with `scale(-1,1)`; `rotate(i*30)` loop.
  Check: verified [1ndY 1:03 and 2:20; Ll1x 1:55, 2:45, 3:30].
- Impossible triangle: three identical pieces rotated 120 degrees, each a Path morph keyed in a
  pre-comp ("Tri Segment"), sequenced and rotated -120 and -240, then Simple Choker -1 to hide seams,
  all parented to a rotation null at the true centre of the triangle (not the bounding box). Pre-comp
  means one fix updates every copy. Free: Blender shape keys, Array of instances with an Empty parent.
  Check: verified [0:20, 3:05, 8:48, 14:00].

## 33. Matte examples

- Shine sweep: a stroked rectangle (35 px) rotated to the reflection angle slides across the lenses
  over about 2 s with F9; clip it with Set Matte (Take Matte From Layer = the glasses, Alpha Channel;
  Continuously Rasterize on). Today use Track Matte.
- Impact shadow: a black shape parented to the ball with Set Matte from the ball so the shadow only
  shows on touch.
- Clip to a base shape: Preserve Underlying Transparency on layers above a base layer, Dissolve blend
  turns a gradient into dither grain. Hand-keyed Stencil Alpha masks cut out stop-motion objects
  (today Roto Brush 3).
- Free: Fusion Merge with Stencil or Matte Control. Blender Alpha Over with Set Alpha. Web
  `mask-image`, `clip-path`, canvas `source-atop`.
- Check: verified [1gQB 03:21, 03:35, 10:50; 8dRr 4:33; htt 1:00; BcTi 04:35].

## 34. Gradient beam and bubble values

- Beam: a tall rectangle with a linear Gradient Fill and a feathered mask (Feather up to 700, then
  500). Scale Y 0 to 100 with the anchor at the bottom, a very severe ease-out then a long ease-in,
  opacity keyed separately. Base glow from layered ellipse masks, Feather 400, 200, 100, lighter
  layers starting later and ending sooner. Set the project to 16 bits per channel to stop banding.
  Mask feather values 700, 400, 200, 100 heard.
- Bubble: Illustrator gradient mesh, black centre, avoid "gradient no man's land" hues; a blobby
  alpha matte with Turbulent Displace (Amount 50, Size 100, Evolution `time*250`, Feather 120) and two
  bubbles rotating in opposite directions; comp on Screen so black vanishes; loop with markers and a
  crossfade; Bulge Center parented to a null so a moving object distorts the gradient; three Glow
  passes (Threshold 87.1%, Radius 57, Intensity 1.3) and 5% Noise to hide banding.
- Free: CSS `linear-gradient` + `mask-image` + `transform-origin: bottom`; layered `radial-gradient`
  with `mix-blend-mode: screen`. Blender Color Ramp on Gradient Texture; compositor Glare. Fusion
  Gradient plus Fast Noise matte (untested).
- Check: verified [HTn_ 02:10, 03:20, 04:00, 07:00; J85x 01:15, 04:05, 06:10, 08:22, 09:36].

## 35. Echo, radio waves, shards, spray, choker, luma drip

- Echo trail worm: a circle on a figure-eight with `loopOut("cycle")`, Effect > Time > Echo (10
  echoes, -0.033 s, Decay 1, Echo Operator Composite in Front), a copy without Echo recoloured as the
  head. A delayed copy behind a moving shape is a cheap trail. Free: canvas draws N past positions
  with falling alpha.
- Radio Waves starburst: a solid with Effect > Generate > Radio Waves, Wave Type Mask on a zig-zag
  star, Producer Point low, layer start moved before 0, Fade-out 0, long Lifespan, Stroke 5 (legacy
  built-in). Free: stepped SVG scale copies.
- Shard masks: pre-comp the object, duplicate per shard with a Mask 1 per piece (no gaps along shared
  edges, clockwise around the object), key Position from the impact point with even spacing and the
  impact ease of item 4. Free: CSS `clip-path: polygon` per shard; Blender Cell Fracture (add-on name
  in 5.2 untested). Check: verified [04:05, 05:55, 07:20].
- Spray paint and drips: Trim Paths on a round-capped wave stroke plus Roughen Edges (Scale 10,
  Border 75), a bigger blob layer, subtract masks, parented drips with Turbulent Displace; Multiply
  over a dark wall, Screen for pale paint. Check: verified [1:03, 1:45, 6:55, 7:54, 8:35].
- Simple Choker rounds spiky edges: choke -8 then +8 (expand then contract), or a duplicate comp
  choked bigger and tinted as an outline. Free: SVG `feMorphology` dilate then erode; Fusion and
  Blender Erode/Dilate. Check: verified [a7Ny 70s -4.40; _heC 375s -50].
- Luma-matte drip reveal: a drawn drip drives a reveal, a delayed copy erases it, leaving a
  travelling band. Free: Blender compositor subtract two masks. Check: heard.

## 37. Eye-rig detail layer

- Darker lid duplicate, gradient iris below the pupil, dilation Scale only for dramatic close-ups,
  reflection stock layer on Screen with Set Matte from the eye white and Bulge (radius 337, Height
  1.0) above Set Matte. Dilation values heard.
- Check: verified [4:50 pickwhip expression, 9:20 reflection stack, 10:10 three variants].

## Paid tools (ideas only, prices as recorded)

Flow 30 USD (aescripts); Motion v2 was 65 USD, now Motion 3 (mountmograph.com); Limber 39.99 USD
(simple limb rig with a quick walk cycle); Joysticks 'n Sliders 39.95 USD; Rubber Hose 45 USD (bendy
limbs). EaseCopy is name-your-price. Rough Animator is a paid iPad app. Ben's paid course "Master
Motion Design" and the Perfect Shape Morphs free preview are links for the user to open, not
downloads; project files behind an email form are likewise links to open.

## Check tags for main-file items

`verified [frame]` = a video frame confirmed it; `heard` = voice-over only; "untested" = route not
tried here. Item: tag.

- 1 verified [t6BX 02:00 hold keys, 03:30 stepped value graph; YrqT 01:25 four comps and parent column; 8dRr 02:45 stack]
- 2 verified [6:50 spacing diagram: even ticks left arc, bunched ticks then one long jump right]
- 3 verified [hb2b 04:40 hump frame; LcWJ 09:50 value graph]; rest heard
- 4 table rows verified [dnBq 10:40; yNPx 0:45; jS1Y 1:03 and 7:05; rsqg 5:55, 500 to 1000 px/s; rWUZ 2:15; n24a 09:44; JXth 1:55]; explosion heard [w8mH]
- 5 verified [3EGu 02:00; LcWJ 02:05, 08:15; n24a 21:45 parent null]
- 6 verified [8dRr 4:40 alternating keys; YrqT 01:25 X and Y rows]; curve shape heard
- 7 verified [3neS 40s arcing path; whFa 100s preference ticked]; eye arcs heard
- 8 verified [Wfea 03:40 loopOut text; LUoT 2:52 expression box, 5:22 curves, 1:20 panel]; value-graph lift heard
- 9 verified [t6BX 09:36 keyframe grid; gBBr 06:30 strobe keys 0, 3, 6 f]; Alt-drag and Rove heard
- 10 verified [YrqT 02:35 mirrored opacity keys; MG84 85s hold series]
- 11 verified [X8Ji 02:36 EaseCopy panel; Ddb5 7:00 Flow curve card]; copy workflow heard
- 12 linear heard; match cut verified [1:32 Scale 105%; 1:40 value graph]
- 13 verified [YrqT 04:20 Sword Rotation keys aligned to Body Y keys]
- 15 verified [03:21 layer list with parents, 04:49 Wave Warp]; head and lip values heard
- 16 verified [eHw6 02:55 and 04:15 parent column and speed graph]; flake paths heard
- 18 heard (keyed AE shapes visible at _cjE 3:05)
- 19 verified [5mu8 7:00 Posterize Time Frame Rate 12.0; htt 8:10 12 FPS layer]
- 22 verified [3:05 posterize search, 4:05 foot arc drawn]; numbered list heard
- 25 verified [3neS 105s and 118s first vertex; n24a 04:12 menu, 16:30 heart; 3EGu 01:06 morph comp]
- 28 verified [n24a 12:02 and 16:30; a7Ny 810s and 830s Mirror and Mirror 2 at 200,200 angle 90]
- 36 verified [YrqT 01:25, 02:35; t6BX 10:30; 8dRr 2:45; atVK 04:48]; knee trick heard
- 38 verified [XxnB 4:50 expression; yNPx 0:45 panel]; open-twice-as-long heard
- 39 turn heard; verified [YrqT 02:35 Mouth Open - Teeth fx; Pmmv 01:08 expression text]
- 40 names and prices heard; Puppet visible in the walk-cycle project frame
