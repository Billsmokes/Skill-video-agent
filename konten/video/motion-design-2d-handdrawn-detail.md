# 2D motion design — hand-drawn and secondary detail

Exact parameters and step sequences behind `motion-design-2d.md` items 1, 14, 17, 20, 21, 23 and 24.
Open this when building the effect, not for the principle (that stays in the main file).

## 1. Blocking pass comps

`a01_Blocking`, `a02_Refined`, `a03_Secondary`, `a04_Details`.

## 14. Wave Warp parameters (cloth, hair, tails)

- Calm hair: Wave Warp, Sine; Height 5, Width 80, Direction 171, Speed 0.4, Pinning Top Edge.
- Strand: Height 10, Width 40, Direction perpendicular to the strand, pin the root.
- Always add a rotation key pair so it does not look "underwater and perfect".
- Turn a static curve into an animated straight edge: animate Path from wavy to straight while Wave
  Height goes 0 to 30 (Width 200, Direction 149).
- Frame by frame: 4 key poses of the cloak's leading edge, rising with the hips, then in-betweens;
  spend the most care on the leading edge. A tear wells, drips, clings, then flies off over about 3 frames.
- Free: Blender Wave modifier or Simple Deform Bend with a vertex-group pin at the root (untested);
  web sin offsets growing from the root, or SVG `feTurbulence` plus `feDisplacementMap`.
- Check: verified [1gQB 04:49, t6BX 10:30, YrqT 06:25 and 06:50 panels]; frame-by-frame advice heard.

## 17. Splash and drip, step by step

- Splash (shape layer): draw it at its biggest pose, key Path there; on the first visible frame shrink
  it; about 0.5 s later grow it and push the peaks out; move it under the surface so the peaks arc.
- Drop: rough blob, three Position keys on the same timings, Scale down, tiny Path nudges every couple
  of frames so it wobbles.
- Drip: circle falls (F9 on the first key so it accelerates), pen-draw a drippy shape over the circle
  where it meets the surface, key Path with points spaced evenly and pulled into one drop, trim both
  layers at the same frame to hide the cut. Same vertex count in all keys.
- Water splash frame by frame: surface held; ball slower below the surface; splash asymmetrical, more
  frames at the top of each arc; sheet gets holes, tendrils bead into droplets; droplets land at
  different times with mini splashes; bubbles follow an S-wave; surface waves appear on the contact
  frame and flatten. Mass sets size: a pebble gives few drops over 6 frames, rain on hard ground
  lasts about 8 frames.
- Free: Blender Grease Pencil or shape keys on twos; web SVG path morph between 3 poses, droplets
  with random velocity and gravity.
- Check: verified [a7Ny 540s drop layer and F9 key; XaHr 03:20, 04:05 onion-skinned roughs]; splash timings heard.

## 20. Boil and flame values

- Boil: shape layer, Contents > Add > Wiggle Paths: Size 39, Detail 10 then 1 (Detail 0 moves only
  drawn points), Points Corner, Wiggles/Second 2 then 4, Correlation 50%. Add Posterize Time at 8 fps.
  Turbulent Displace curves lines, so it ruins angular styles.
- Flame: key Path every second frame on a rough diamond that follows an S path, select all keys,
  Toggle Hold Keyframes, add CC Wide Time (4 frames back, 2 forward) as a fake onion skin, hide it
  afterwards. Duplicate and offset for loose flames. A one-frame offset duplicate at 50% opacity
  cross-fades each drawing into the next.
- Free: Blender Grease Pencil Noise modifier evaluated at `floor(frame/3)`, or Geometry Nodes noise
  at that frame. Grease Pencil and Krita have real onion skin.
- Check: verified [fPRd 02:00 Wiggle Paths values, 02:55 Posterize, 04:25 path keys and CC Wide Time].

## 21. Cycle construction counts

- Walk: Contact and Passing poses, each held 8 frames, play it to judge the walk. Add Down and Up
  (4 frames each), then an in-between per pair: 8 drawings x 2 frames = 16 frames. Hips lowest at
  Down, highest at Up. Trace pants and feet over the stick figure at low opacity.
- Run cycle of 7 drawings: left and right legs are one drawing offset by one frame; make the work
  area a multiple of 7.
- Legless melon: animate body bounce first, then 4 leg poses, then a pass that draws the foot path
  as arcs, then trace each leg as a 3-point shape.
- Bounce: pass 1 rough path then extremes only; pass 2 a guide with ticks (more frames near
  extremes); pass 3 in-betweens then face and extras; colour on separate layers. Squash and stretch
  plus a face change per beat.
- Free: Krita animation docker, Blender Grease Pencil, Pencil2D.
- Check: verified [0cqm 02:10 reference page and 24 fps timeline; t_1s 04:45 extreme frames]; melon pacing heard.

## 23. Cleanup comp set

- Comp set: Blocking, main limbs, extras, Cleanup, Shading, Details, Smears.
- Shading is its own animated path inside the limb group.
- Check: verified [-war 04:22 Paw - Clean Path keys at 12.5 fps; WSwk 05:15 Stroke, Shading, Fill order].

## 24. Frame-by-frame assembly steps

- Select all layers at time 0 before Alt+] and Sequence Layers.
- Painterly frames (Fresco, 12 fps comp): add a paper texture at Multiply. Fresco status: check
  before relying (route unverified).
- Stop motion: photos into a 12 fps comp, Sequence Layers, stabilise on a guide frame. Shoot more
  frames than needed.
- Pitfall: a PSD with an embedded video may fail to import.
- Free: Blender Grease Pencil with a Time Offset modifier; Krita animation; Resolve image sequence;
  web sprite sheet with `steps()`.
- Check: verified [zh1V 2:30 and 3:15; qWiW 9:27 layer list; BcTi 03:25 Sequence Layers menu; AEx2 00:20 12 fps dialog].
