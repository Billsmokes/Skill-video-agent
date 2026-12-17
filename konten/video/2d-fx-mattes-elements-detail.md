# 2D FX detail: mattes and elements (goo, smoke, fire, liquid, lava, rain)

Full recipes for §1–2 of the main `2d-fx-type-and-compositing.md` reference (creator-generalist), which defines `verified`/`heard`/`untested`. Open before building a matte, goo/smoke/explosion, fire/splash, liquid reveal, water ripple, lava, rain, shooting star/twinkle or particle stream.

## 1. Mattes

### Track mattes: alpha, luma and inverted
- Makes: one layer's shape or brightness decides what shows of the layer below.
- AE: put the matte layer directly above; on the lower layer use the TrkMat column (toggle the Transfer Modes pane with the bottom-left button): Alpha Matte, Alpha Inverted, Luma Matte, Luma Inverted. The matte hides itself; turn its eye back on if you want it visible. To make the footage follow the matte, parent it with the pickwhip. Only one matte per layer; pre-compose to stack more. Luma Inverted with a scan or texture above type cuts the texture's whites out of the type (Roughen Edges boil, §6 in `2d-fx-kinetic-type-detail.md`). Add Curves on a luma matte to change the reveal; bleeding-ink footage as Luma Inverted gives an ink reveal.
- Principle: alpha = transparency decides; luma = brightness decides.
- Free: Fusion: Merge with Operator In or Held Out, or a Matte Control (node settings untested). Blender: Set Alpha, or Mix (Multiply) with the matte's alpha or luminance. Web: CSS `mask-image` with `mask-mode: alpha` or `luminance`.
- Pitfall: matte layers of a different size stretch; see Set Matte.
- Check: verified [matte_damon over rainforest footage, TrkMat menu].

### Set Matte (matte layer anywhere in the stack)
- Makes: a matte that does not need layer order, and can be combined with other effects.
- AE: Effect > Channel > Set Matte on the target. Take Matte From Layer = the matte; source dropdown Source, Masks or Effects & Masks; Use For Matte = Alpha Channel (or Luma); Invert Matte for the opposite; untick Stretch Matte to Fit when sizes differ. Turn Continuously Rasterize on for vector or shape layers on both sides, and Collapse Transformations on a matte pre-comp, or position will not follow. Hidden matte copy trick: duplicate the board, extend it, hide it and point Set Matte at the copy, so a bird can rise out of a skateboard and stick out above it; a stroke-only copy on top restores the outline.
- Principle: one hidden copy lets one object mask another without touching the art.
- Free: Fusion Matte Control or Channel Booleans (untested). Blender Set Alpha. Web: SVG `<clipPath>` or `mask`.
- Check: verified [Set Matte panel and stacks at several frames].

### Stencil Alpha, Silhouette Alpha and Preserve Underlying Transparency
- Makes: one layer that cuts or restricts everything below it, not one layer.
- AE: Stencil Alpha (bottom of the blend-mode list) keeps only what lies under the layer's opaque pixels; Silhouette Alpha is the inverse (used to punch holes in smoke, §2 below). Stencil Luma cuts by brightness (used for the noise dissolve). Preserve Underlying Transparency (Switches column) makes a layer paint only where the layers beneath are opaque, like a Photoshop clipping mask; use it for shading, grain and texture that must stay inside a shape. Replace a layer but keep its effects: Alt-drag the new item from the Project panel onto it.
- Principle: a mask that acts on the whole stack replaces many per-layer track mattes.
- Free: Fusion: Merge Operator Atop (preserve transparency) or In (stencil). Blender: Alpha Over plus Set Alpha. Web: CSS `mask-composite: intersect`, canvas `globalCompositeOperation = "source-atop"` or `destination-in`.
- Check: verified (Stencil Alpha on an eye layer, switch column icon); pumpkin example heard.

### Footage or art inside text; text revealed by a shape
- Makes: video shows only inside bold letters, or lines slide in through a shape.
- AE: duplicate the footage; top copy above the text layer with TrkMat = Alpha Matte of the text, trimmed to start at frame 12; bottom copy ends at frame 12. Keep the text huge and bold (about 450 px). Add a white solid below (the comp background colour does not render; the checkerboard shows real transparency). For poster text: two lines animate by position, each with a shape layer as Alpha Matte; Scale Y on top and bottom lines.
- Principle: the matte is the letter shape; make it large so the picture reads.
- Free: Web `background-clip: text` over video; SVG `mask`. Fusion: Text+ into a Matte Control (untested). Blender: Alpha Convert plus Mix.
- Check: verified (matte layer stack); poster heard.

## 2. Goo, smoke, fire, liquid, lava, rain

### Blur plus alpha Levels (goo) smoke from plumes
- Makes: round, merged cartoon smoke, steam or clouds from shape layers.
- AE: narrow pillar; plumes (not perfect circles) animate Position and Scale up it, path bent with Convert Vertex, trimmed at 14 s (Alt+]), duplicated and offset about 2 s with varied shapes. Comp 20 s: first 10 s build up, 10 to 18 s is the loop; select everything, Ctrl+D, move 8 s and 16 s later. On the pre-comp: Gaussian Blur 100, then Levels with Channel = Alpha, drag the outer triangles to the middle (frame values: Input Black 114, Input White 119, Output White 255; leave a tiny gap to avoid aliasing). Make the pre-comp larger than the comp so the blur does not eat the top edge. Holes ("armpits"): shape layers parented to their plume, blend Silhouette Alpha, scale about 50% to 150% over life, four copies. Stroke: duplicate the comp, Vegas (Generate): Stroke Image Contours, Segments 32, Length 1.0, Rendering Transparent; lower the bottom copy's opacity. Finish with an adjustment layer Posterize Time 12. The same comp works as a matte for a blur adjustment layer.
- Principle: blur then threshold the alpha merges shapes into blobs (more blur, rounder); subtract holes where smoke pulls away to keep volume.
- Free: SVG goo filter: `feGaussianBlur` then `feColorMatrix` values `1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 20 -9` (CSS goo uses the same). Proved 2026-11-07: `stdDeviation` 22 on 40 to 90 px ellipses merged them into one hard-edged plume like Ben's frame; set the filter box to `x=-50% y=-50% width=200% height=200%` and `color-interpolation-filters=sRGB`. Blender compositor: Blur then Color Ramp on alpha. Fusion: Blur plus Color Curves or Threshold on alpha (untested).
- Pitfall: crushing Levels fully aliases; clouds poke at the top edge.
- Check: verified [Blur 100 and Levels, Hole layers on Silhouette Alpha].

### Cartoon smoke and explosion, fully procedural
- Makes: puffy explosion in black, orange and yellow-orange layers.
- AE: two circles (white over black) in a pre-comp "Cloud 1"; duplicate many times in the main comp, rotate and scale, anchor at one corner so they grow from one point; Cloud 2 (slower copy) replaces about half via Alt-drag. Adjustment layer: Extract (Luminance, Black Point 92, White 255, softness 0) removes the black; Turbulent Displace Amount 50, Size 13, Evolution `time*200`. Break-up: solid with Fractal Noise (Contrast 180, Scale 30 to 40), Preserve Underlying Transparency, Multiply, opacity 100 to 0 (Extract also cuts black below it). Smooth: Gaussian Blur 10, Levels on Alpha with Input Black raised (about 123 / 178) for rounded edges, Fill white. Pre-comp "Explosion"; Fill black for the outer smoke; duplicate in orange and yellow-orange with Time Remapping so the inner layers lag; Posterize Time 12 on a layer above (not inside the time-remapped comp).
- Principle: build a clean silhouette, distress with noise, then blur and crunch alpha for smooth hand-cut edges; colours are time-offset copies of one silhouette.
- Free: SVG chain `feTurbulence` > `feDisplacementMap` > `feGaussianBlur` > `feComponentTransfer` (alpha threshold). Blender compositor: Displace (Noise), Blur, Color Ramp. Fusion: Displace with FastNoise, Time Stretcher for offsets (untested).
- Check: verified [Extract Black Point 92, Turbulent Displace, Fill orange, Posterize Time 12]. The first step ("two circles as above") refers to a shape-layer setup from the same video.

### Fire, splash and hand-drawn smoke (frame by frame)
- Makes: stylised flame, water crown, smoke cloud.
- AE: fire three ways: (1) four drawings on separate shape layers, (2) one shape layer with Path keys changed a little each time, then Toggle Hold Keyframes, (3) draw once and add Wiggle Paths plus Posterize Time. A wobbly-curve flame is better drawn in a drawing app with the wave travelling up so four frames loop; AE can only imitate it with a tapered stroke and Wave Warp. Splash crown: spiky shape, Path keyed every 2 frames for four poses, pasted to loop, Simple Choker to round it, second splash offset so copies do not look cloned. Smoke X logo: animate main circles for timing, split into more circles for the mass, a second pass fills gaps, a third adds shadows, tint slightly purple, highlights move up frame by frame.
- Principle: a few random but limited poses read as fire or splash; offset duplicates.
- Free: Blender Grease Pencil frames on twos; web: SVG path array stepped at 12 fps; Remotion `Math.floor(frame/2)` pose index.
- Check: verified [wiggle values; 12 Path keys at 2-frame spacing; look frame]; smoke process heard.

### Liquid level reveal with Set Matte and Wave Warp
- Makes: liquid draining and refilling, driving several layers and bubbles from one matte.
- AE: rectangle "Liquid Matte" with a mask covering all but the top; Mask Path full at start, empty by about 12 frames, held half a second, full again about a second later, handles loosened in the Graph Editor. On each revealed layer: Set Matte (Take Matte From Layer = Liquid Matte, Use For Matte = Effects & Masks); Invert Matte for the layer that shows only when the liquid is gone. Continuously Rasterize on. On the matte: Wave Warp Sine, Height 20, Width 300, Direction 90, Speed 1; a duplicate raised with Speed -1. Bubbles: white stroke ellipse snaking up with Wiggle Paths, two variants offset many times, then matted by the same Liquid Matte. Bottom refill by an ellipse mask; opacity keys with Toggle Hold Keyframes. Turbulent Displace Amount 27.3, Size 55.6 so draining is not a perfect arc. Seamless bubble loop: at the work-area end split with Ctrl+Shift+D and drag the back half to the start. Posterize Time 12 on top.
- Principle: one animated matte drives every dependent layer; hold keys hide mask flaws.
- Free: Fusion: one animated mask wired as EffectMask or Matte Control into each layer; Ripple or Wave node. Blender: compositor Set Alpha with a Displace wave. Web: CSS `mask-image` with animated clip-path and `steps(12)`.
- Pitfall: Set Matte needs both layers continuously rasterized; puppet pins changed in 2023, shape-layer rigs are the long-term route.
- Check: verified [layer stack, Liquid Matte keys, Wave Warp, Turbulent Displace 27.3 / 55.6].

### 2D water ripple (Ripple effect plus mattes)
- Makes: a splash into a flat water line, an object rising through it.
- AE: rectangle shape named WATER, no fill, white 2 px stroke. Effect > Distort > Ripple: Radius keyed 0 to about 40, Type of Conversion Asymmetric, Wave Speed 3.0, Wave Width 60, Wave Height about 75 (heard) keyed to 0 later with Easy Ease so the waves fade. Move Center of Ripple far away for a clean sine without end kinks. Duplicate WATER with a Fill, rename "WATER Matte", above the object with Alpha Inverted (emerging); duplicate both with Alpha Matte for the underwater part, scaled 105% for refraction.
- Principle: warp a shape's edge, drive amplitude with one decaying key, reuse the shape as the matte. Use a rectangle, not a line, so it can be a matte.
- Free: Fusion Displace with a sine gradient. Blender Wave texture or modifier. Web: SVG `feTurbulence` plus `feDisplacementMap`, or a canvas path with decaying `sin` amplitude (untested).
- Check: verified [Ripple panel Radius 40, Asymmetric, Speed 3.0, Width 60]; Wave Height 75 heard.

### Lava: Fractal Noise base, colour and relief, melting text
- Makes: a boiling lava surface, its crust relief, and live type that melts with it.
- AE base: solid "Lava"; Fractal Noise: Fractal Type Smeary, Noise Type Soft Linear, Invert on, Contrast 130, Scale 250, Complexity 6, Overflow Allow HDR Results. Evolution expression `posterizeTime(12),time*30` (24 fps comp: boil at half rate while the mass drifts smoothly). Offset Turbulence 960,540 to 960,1080 over 10 s so it flows down. Curves darken with a small highlight tail. Colour: adjustment layer; CC Toner Tritone (Highlights FFDB00, Midtones red, Shadows black); CC Plastic: Ambient 75, Diffuse 25, Dust 25, Specular 0, Roughness 0.025, Metal 100; second CC Plastic with Surface Bump > Bump Layer = the adjustment layer (Luminance, Softness about 2, Height 25), Light Intensity 100 to 60 (heard). Text: Fill black, Roughen Edges, Displacement Map from the lava (Red horizontal 52, Green vertical 33, Center Map, Expand Output), Compound Blur (Maximum Blur 150, blur layer = lava), a copy of the Fractal Noise with Invert off, mode Screen.
- Principle: two clocks (smooth drift plus stuttered boil); map luminance to colour first, then bump-map the same luminance for relief; one map drives both distortion and blur.
- Free: Blender: Noise Texture 4D with W from a stepped `frame` (Math Floor of frame/2), Color Ramp black-red-yellow into Emission, same noise into Bump; compositor Displace and Variable Blur. SVG: `feTurbulence` with stepped `seed`, `feColorMatrix`, `feDiffuseLighting` relief. Fusion: Fast Noise with Seethe (untested). Noise type changes the look entirely (Rocky, Subscale, Terrain, Swirly were tried).
- Check: verified [noise settings, posterizeTime expression, CC Toner FFDB00, CC Plastic values, text effect stack].

### Rain: CC Rainfall, CC Drizzle plus Threshold, ripple-warped text, painted drop
- Makes: four levels of rain from a quick built-in to a stylised two-tone ripple field and a soft painted drop.
- Level 1, CC Rainfall (heard values): on a black solid raise Opacity and Size, Influence 0, fewer Drops, mode Screen over a gradient; Speed keyed 15000 to about 150 over 2 s (speed sets fall rate and streak length; slow shows circles); Spread 6 to 0 for straight rain; Scene Depth up; Extras > Ground Level hides drops at the ground. Splash: ellipse animating Size (not Scale, so stroke width stays), faded.
- Level 2, CC Drizzle plus Threshold (verified): grey solid about 3x comp height; Drip Rate 8, Longevity 1.00, Rippling 1x, Displacement 20, Ripple Height 100, Spreading 100; Shading Ambient 15, Diffuse 100, Specular 100, Roughness 0.015, Metal 100; Scale 100,40% for a low viewing angle; light Distant changed to Point, centred. Adjustment layer: Threshold, Tint (black to dark grey, white to pure blue), Gaussian Blur, glow, Transform wiggle, Posterize Time 12, Noise HLS Auto. Raindrops: pen line with three hold keys on Path, mode Difference.
- Level 2.5, ripple-warped text (verified): Displacement Map on the text, map layer = the drizzle comp (Effects & Masks), Red horizontal 165, Green vertical 25, Center Map, Wrap off, Expand Output on. Fixes: Distant light instead of Point, pre-compose the drizzle with Move All Attributes so the squash is baked in, make the background exactly 50% grey (no movement).
- Level 3, painted raindrop (heard recipe, verified look): everything in greyscale and toned last; ripple ellipse with Size and Stroke Width keys, Gaussian plus Directional Blur, feathered half-masks for highlights, dark shading copies with Preserve Underlying Transparency, a drop that bounces three times parented to a squash and stretch null, final Noise HLS Auto and CC Toner; optional strobe via a Curves adjustment layer with looped opacity 100 to 0 to 100.
- Principle: threshold turns a shaded 3D ripple into a bold two-tone graphic; a displacement map moves pixels by brightness, 50% grey means no move.
- Free: Blender: particle or Geometry Nodes line instances with motion blur; compositor Color Ramp (constant) for threshold, Glare (Fog Glow), Displace with 0.5-grey neutral map. Web: canvas lines with random depth and speed proportional to size; shader with concentric `sin` rings and a `step()`; SVG `feDisplacementMap` (R to X, G to Y, scale). Fusion: pEmitter with Streaks, Displace plus Threshold (untested).
- Check: verified [preset search, Drizzle values, displacement values, finished chili]; Level 1 numbers and Level 3 steps heard.

### Shooting star, twinkling stars and a particle stream
- Makes: a streak across the sky, stars that fade at different times, a pulsing stream.
- AE: shooting star: straight line on a shape layer, mask grown then shrunk, two Roughen Edges for texture. Twinkle: solid with Fractal Noise (Basic, Soft Linear, Contrast 750, Brightness 0, Complexity 5, Allow HDR Results, Evolution keyed) used as a Luma matte on the star layer set to Screen. Stream: CC Particle World with Physics Animation Directional Axis, smallest producer radius, high gravity and resistance, low Extra; animate Producer Position X and Y to follow the source so it pulses (final numbers not given), Simple Choker to smooth.
- Principle: a high-contrast animated noise field is a random on/off per pixel, usable as a matte for any flicker; animate the emitter, not the particles.
- Free: SVG `feTurbulence` plus `feComponentTransfer` for a hard-contrast mask; Blender Noise Texture plus Color Ramp as alpha, or an emitter with an animated position; Fusion FastNoise plus Threshold into a Matte Control (untested).
- Check: verified [Fractal Noise panel and Luma matte column; Particle World panel]; stream settings heard.
