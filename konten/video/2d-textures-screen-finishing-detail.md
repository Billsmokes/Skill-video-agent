# 2D textures detail: Screen/analogue looks and finishing stacks (§6–7)

Full recipes for the main textures/retro/shading reference (`~/workspace/custom-skills/video/creator-generalist/references/upstream/plugins/2d-generalist/skills/2d-generalist/references/textures-retro-and-shading.md`), which defines `verified`/`heard`/`untested` and the rules that repeat across recipes. Open before CRT, VHS, LED glitch, era looks, or choosing/building a one-adjustment-layer finishing stack.

## 6. Screen and analogue looks

### CRT phosphor dots
- Makes: footage visible only through red, green and blue phosphor dots (CRT when zoomed in, full colour when zoomed out).
- AE: (1) comp "Phosphor Dots" 30 by 23 with three rounded rectangles in pure red, green, blue; (2) nest it in "Phosphor Dots Grid" 3840 by 2160, Stylize > CC RepeTile, drag the handles to fill; (3) offset every other row: white solid with Venetian Blinds (Transition Completion 50%, Direction 0, Width 60, Feather 0), precomp, then Distort > Displacement Map on the dots (Map Layer = that precomp, Horizontal off, Vertical = Alpha Matte, Max Displacement 6); (4) main comp: footage at the bottom, dot grid above with Collapse Transformations on; on the footage Channel > Shift Channels (Take Alpha From Alpha, Red From Red, Green and Blue Full Off) then Channel > Set Matte (Take Matte From the grid, Use For Matte Red Channel); duplicate twice for Green and Blue; (5) grid layer scale 50% sets dot size.
- Principle: a pixel-grid display is a per-channel mask; blur bleeds neighbouring channels into white.
- Free: Blender compositor Separate Color, each channel multiplied by a dot-grid image (rows offset), Combine Color; Fusion Channel Booleans with a tiled dot image (untested); web fragment shader sampling an RGB stripe mask, or CSS `repeating-linear-gradient(90deg, red 0 1px, green 1px 2px, blue 2px 3px)` over the image with `mix-blend-mode: multiply` (idea standard, CSS ours, untested).
- Check: verified [RepeTile grid at 56%, Venetian Blinds 50/0/60/0, Shift Channels and Set Matte panels]; Max Displacement 6 from the transcript.

### Damaged VHS signal
- Makes: the signal a CRT would show: wobble, flicker, colour smear.
- AE (adjustment layers on top): "Distort": Wave Warp (Wave Type Square, Height 8, Width 800, Direction 0, Speed -0.5) then Transform scale 101%. "Flicker": Curves lifted towards the top-left, Opacity `wiggle(12,100)`. Colour bars: blue solids with a rectangle mask, Mask Feather 500, Mask Path keyed from above the comp to the bottom over a little more than 1 s, duplicate with Fill red, nine stepped copies, opacity 50. Gaussian Blur 10 on top; in the main comp Blur 5, three stacked Glows (Threshold 100, Radius 5, 10, 30), Curves brighter. A quick alternative: Noise 25% (Use Color Noise, Clip Result Values), Posterize Time 12, Gaussian Blur, Sharpen 200.
- Principle: layer several small imperfect effects (wave, flicker, colour smear, blur, glow) instead of one big one.
- Free: Fusion Ripple or Transform plus Displace, Fast Noise for flicker, three Glow nodes; Blender Displace plus a noise-driven Brightness/Contrast plus Glare (Fog Glow) three times; web SVG `feTurbulence`+`feDisplacementMap`, CSS flicker animation, canvas bars.
- Check: verified [Wave Warp and Transform, Flicker Curves, layer stack with bars]; `wiggle(12,100)` from the transcript.

### LED glitch and block-noise glitch map
- Makes: a logo that tears sideways, becomes an LED screen, and recolours with the glitch noise; the map also works as an overlay.
- AE (glitch map): black solid, Fractal Noise: Noise Type Block, Fractal Type Basic, Contrast 400, Brightness 0, untick Uniform Scaling, Scale Width 650, Scale Height 72.7, Complexity 6, Sub Influence 70, Sub Scaling 61.9, Evolution `time*500`. Place above the main comp on Overlay 30%.
- AE (LED): Posterize Time 12 on top; Displacement Map (Map Layer = the noise comp, Source, horizontal and vertical Luminance, Max Horizontal keyed 0 to 281 and back, Center Map, Expand Output on); then CC Ball Action (Scatter 0, Grid Spacing 2 to 5, Ball Size 55 to 83, Rotation Axis X, Twist Angle 0); Deep Glow 2 (paid; Radius 300, Exposure 0.60, Screen), which gives a transparent background when exported with alpha. Stacked ordinary Glows are the free stand-in.
- AE (hyper-colour): white logo Fill, Colorama (Get Phase From Intensity, Add Phase = the fractal comp as Source, Add Mode Wrap, Phase Shift 0), Posterize Time 6; a luma-matte copy of the flat logo above keeps original colours.
- Principle: wide short noise cells make horizontal strips; displacement tears the image; a ball grid with gaps turns it into LED pixels.
- Free: Fusion Displace (luminance) plus Tile of circle masks (untested); Blender Displace, Pixelate and a dot mask; web SVG `feTurbulence baseFrequency="0.0015 0.04"` with animated seed, canvas sampling pixels onto circles, CSS radial-gradient dots plus `filter: blur()` glow; Blender Color Ramp (rainbow) for Colorama (route approximate).
- Pitfall: CC Ball Action is a Cycore effect; outside AE use the canvas or SVG dot route.
- Check: verified [Block noise values, Displacement Map 281.1, Ball Action 5/83 and 2/55, Colorama panel].

### Projector-era and logo-era looks (70s, 80s, 90s anime)
- 70s linear logo: simple constrained elements, stripes offset so segments arrive one after another, Exposure keyed up as each stops; over everything one adjustment layer with Deep Glow (paid), Curves, Noise HLS Auto and Transform with `wiggle` for VHS jitter; end by filming a real CRT. Era comes from limits (linear motion, few elements, jitter, analogue capture), not filters alone. Check: verified [Exposure frame]; values heard.
- 80s horror opulence emerald: faceted gem with the same gradient offset per facet, sliding sideways; retro stack (glows, blur then sharpen for halation, small shake, grain); copies of only the brightest highlights blurred horizontally on one and vertically on another for lens-flare cross streaks. Blender Glare (Streaks) does this in one node. Check: verified [Illustrator layers, finished composition].
- 90s anime degrade for UI graphics: drop shadow on the cursor (50%, Direction 111, Distance 4, Softness 5); adjustment "Edges": Find Edges (Invert, Blend With Original 0%), Directional Blur Direction 0 Length about 9 to 10, Screen 50%; adjustment: Directional Blur Direction 90 Length 30, Hue/Saturation Master Saturation -41, Soft Light; top adjustment: CC Vignette Amount 75, Angle of View 49.1, Pin Highlights 42, Transform `wiggle(12,1)` Scale 101, Gaussian Blur 2, Noise HLS Auto (Grain, Lightness 3%, Saturation 4%, Grain Size 1, Speed 24), Posterize Time 12. Palette from stills (milky green, grey, purple). Free: Blender Sobel plus Blur plus Mix Screen, Glare, Ellipse Mask vignette; Fusion Blur, Vignette, FilmGrain, Merge Soft Light; SVG `feConvolveMatrix` edges, `mix-blend-mode: soft-light`. Pitfall: sharp UI icons still need legibility. Check: verified [all values on frames; final Blur Length read about 9 to 10].
- Wiggle-free film shake alone: Gate weave in `~/workspace/custom-skills/video/2d-textures-boil-print-dither-detail.md` (§3).

## 7. Finishing stacks (one adjustment layer)

### The usual three: shake, grain, twos
- AE (adjustment layer "Effects"): Transform with Position `wiggle(12,1)` and Scale 101, Noise HLS Auto (Noise Grain, Hue 0, Saturation 0, Grain Size 1, Speed 24), Posterize Time 12. Variant order from a rain piece, top to bottom: Threshold, Tint, Gaussian Blur, Deep Glow, Transform, Posterize Time, Noise HLS Auto.
- Principle: slightly shaky camera plus 12 fps motion plus grain reads as hand-made and filmic, not computery. It unifies mixed assets.
- Free: Remotion translate by seeded random every second frame, SVG `feTurbulence` grain overlay, held frames; Blender Noise F-curve on the camera or Transform node, Stepped modifier at 2 frames, Noise Texture Overlay; Fusion Transform expression shake plus FilmGrain.
- Pitfall: keep the shake that small; use on flat vector or clean 3D.
- Check: verified [rain frame 6:40 stack and values; `wiggle(12,1)` on the medieval loop].

### Retro finish stack with halation
- Makes: a clean motion graphic that feels like old film, built from many tiny effects you feel but do not see (4K values; soften for 1080p).
- AE (stack order, top to bottom): Gaussian Blur 8 (Repeat Edge Pixels), Sharpen 300, Curves (white point pulled down to offset the glow), Deep Glow (Radius 250, Exposure 0.4, Chromatic Aberration 0.15; paid, so use stacked Glows), Curves 2 (highlights down a touch), Transform (`wiggle(6,2)`, `wiggle(6,1)` at 1080p, Scale 101%), Noise HLS Auto (Grain, Lightness 5, Grain Size 2, Speed 12). Also: Drop Shadow 25% on every animated element ("cel shadow", because cels were thick enough to cast a faint shadow), looping texture Screen 50%.
- Principle: blur then sharpen leaves halo artefacts like old screens; the shake mimics a loose gate.
- Free: Blender Blur then Filter > Sharpen, Glare (Fog Glow), Lens Distortion (small Dispersion), Noise plus Mix Overlay, Translate with a noise driver; Fusion Blur, Sharpen, Glow, channel offsets for chromatic aberration (untested); web SVG `feGaussianBlur`, `feConvolveMatrix`, `feTurbulence`.
- Check: verified [Gaussian Blur 8, Sharpen 300, Deep Glow radius 500 exposure 1 frame and stack order]; later reduced values read from audio.

### Gritty duotone stack
- Makes: artwork that looks scanned, photocopied and gritty in one colour.
- AE (adjustment layer "Effects" over a white solid, top to bottom): Hue/Saturation (Channel Control Reds, Red Lightness about -60, so gums do not turn purple), Noise (40%, Use Color Noise, Clip Result Values), Curves RGB (hard S), Tint (black to black, white to purple, 100%), Posterize Time 15 (30 fps comp) or 12 (24 fps). Copy the layer into each scene comp so scenes preview finished. Punk variant: Curves black point to about 25-30% and white point in to about 75%, then Tint white to bright pink, torn cutouts tinted black and yellow with Preserve Underlying Transparency.
- Principle: colour fixes before Tint; noise before the contrast curve makes grit.
- Free: Blender Hue Correct, Noise into Mix (Overlay), RGB Curves, Color Ramp black to purple as gradient map, scene frame rate 15; Fusion Hue Corrector, Fast Noise, Color Curves, gradient-map duotone (node untested); web `feTurbulence` plus `feComponentTransfer` S-curve table plus `feColorMatrix`.
- Pitfall: noise below about 40% or the shape dies.
- Check: verified [Effects panel frames 6:55 and 7:30; Curves and Tint frame 2:20].

### Hand-animated finish stack (bloom, haze, displace, twos)
- AE (top comp): a duplicated comp with Gaussian Blur 25 px on Pin Light so light/dark edges glow; adjustment "RAMP" with Gradient Ramp on Overlay at 50%; adjustment "Displace - 12 FPS" with Turbulent Displace (Amount 30, Size 2, Complexity 1, Pin All, Antialiasing Low) then Posterize Time 12; texture layers on top.
- Principle: roughen edges, lock to a lower frame rate, then add haze and grit.
- Free: Blender Displace plus Glare for bloom plus Gradient with Mix Overlay; web SVG displace, `mix-blend-mode: overlay` ramp, Remotion frame hold.
- Check: verified [stack frame 13:32, displace and Posterize values; Posterize read 12.5 on frame, 12 in audio].

### Glow, noise, tint 80s stack
- AE (adjustment "Effects", order Glow, Noise, Tint): Glow (Based On Color Channels, Threshold 80%, Radius 200, Intensity 1.0, Composite Original Behind, Operation Add), Noise 10% (Use Color Noise, Clip Result Values: fixes banding), Tint (black to very dark blue, white to red, 100%). The neon-grid version adds three Glows (default, larger, much larger at lower intensity), Noise 20%, Curves to crush blacks and whites so grain lives in the greys, blue and red channel curves, Posterize Time 12.5.
- Principle: glow adds halation, noise dithers banding, tint collapses to a duotone so noise hides at a distance.
- Free: Blender Glare (Bloom or Fog Glow, threshold about 0.8) plus Noise Overlay plus Color Ramp gradient map; Fusion Glow then gradient map (untested); web `drop-shadow` or blurred screen copies, noise layer, SVG duotone.
- Check: verified [Glow values, Noise 10%, Tint, Posterize 12.5 frames].

### Blur then sharpen to degrade and unify
- AE: adjustment layer, Gaussian Blur 4 to 5 (Repeat Edge Pixels), Sharpen amount up to about 300 until as crisp as before (or Unsharp Mask Amount 100 to 150, Radius 4, Threshold 0); optionally paste the pair many times. Add Noise and texture on top (Noise 25% plus Posterize 12 plus Sharpen 200 gives a VHS-like cohesive look); a separate 6% Noise adjustment hides banding, with Curves adding blue to the shadows.
- Principle: sharpening a blurred image over-compensates and creates dark and light halos; reduced fidelity makes 3D models and stock look like they belong together.
- Free: Fusion Blur plus Unsharp Mask; Blender Blur then Filter > Sharpen; web SVG `feGaussianBlur` then `feConvolveMatrix` sharpen kernel (untested).
- Check: verified [Blurriness 5 with Sharpen typed; Unsharp 150/4/0; Noise 25, Posterize 12, Sharpen 200]; 300 heard.

### Match a flat character to a plate, then grade
- AE (in order): Hue/Saturation (Master Saturation -12 to -23, Lightness -10), Curves (slight brightness, Blue down in highlights so whites go yellow, up a little in shadows), Gaussian Blur 2 to 3, Noise HLS Auto (Grain, Lightness 4 to 5%, Speed 24). Then the shared grade on one adjustment layer: CC Vignette (Amount 75, Angle of View 45), per-channel Curves (Red up in highlights, Green down in shadows and back up, Blue up in shadows and down in highlights: purple shadows, yellow highlights), and Camera Lens Blur breathing (§11 in `~/workspace/custom-skills/video/2d-textures-blur-organic-licences-detail.md`).
- Principle: make the foreground match the plate, not the other way; fix the biggest first problem (too bright, too colourful) first.
- Free: Fusion Color Corrector, Curves, Blur, Fast Noise at low strength; Blender Hue Sat Val, RGB Curves, Blur, Noise plus Mix (Soft Light) at about 4%; web CSS `saturate()`, `blur()`, canvas noise overlay.
- Check: verified [frames 01:20, 04:30, 13:25, 22:30].
