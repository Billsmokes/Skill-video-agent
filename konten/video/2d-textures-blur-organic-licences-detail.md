# 2D textures detail: Blur, organic FX and licences (§11–12)

Full recipes for the main textures/retro/shading reference (`~/workspace/custom-skills/video/creator-generalist/references/upstream/plugins/2d-generalist/skills/2d-generalist/references/textures-retro-and-shading.md`), which defines `verified`/`heard`/`untested` and the rules that repeat across recipes. Open before gooey/rounded blur, depth of field, breathing focus, ink bleed, light leaks, scan lines, or checking paid/free status of an item.

## 11. Blur (shape, depth, look)

### Rounded corners and gooey merge (blur plus Levels on alpha)
- Makes: uniform round corners on any shape (inner corners too), and shapes that melt together when close.
- AE: Gaussian Blur about 20, then Levels, Channel Alpha: move the input black and white triangles toward the middle until the edge is crisp (leave a slight gap or it goes jagged). Paste the same pair on an adjustment layer named "Effects" for a gooey merge; different colours mix into a gradient. More blur means a larger radius; re-tighten Levels. Consistent when scaled.
- Principle: blur softens corners, thresholding the alpha re-crisps at a rounded contour (a metaball); Levels does not know about separate shapes so overlapping blurs merge.
- Free: SVG `feGaussianBlur` then `feComponentTransfer` with a steep alpha table (the goo filter); CSS `filter: blur(10px) contrast(20)` on a parent; Blender Blur then Color Ramp (constant) on the alpha; Fusion Blur then threshold on alpha (node names untested).
- Pitfall: crush too far and it goes jagged.
- Check: verified [Blurriness 20 and Levels Alpha frame, rounded star]; adjustment-layer gooey merge is the same stack.

### Depth of field from a blur map
- Makes: shallow depth of field and rack focus from a gray layer.
- AE: duplicate the main comp and make the map: fill the top layer white (Fill effect), paste the Fill onto layers beneath with opacity about 4% and blend Add so layers stack to white in the middle and darker out, plus an adjustment Curves for contrast. In the main comp add Camera Lens Blur (Blur Radius 50) on an adjustment layer: Blur Map Layer = the map comp, Channel Luminance, Placement Center Map, Iris Hexagon, Highlight Threshold 204; tick Invert Blur Map if the wrong areas blur. White is maximum blur, black none; animate Blur Focal Distance for a rack focus. Hide the map.
- Principle: a grayscale map drives blur per pixel, equal to a depth map.
- Free: Blender compositor Defocus with a Z input (a custom mask can be used as Z); Fusion Lens Blur or Variable Blur with a depth input (untested node names); three.js `BokehPass` or a shader blur with a depth texture.
- Pitfall: high render time; Compound Blur takes maps too but looks worse.
- Check: verified [Camera Lens Blur panel with Blur Map layer, Luminance, Center Map, Threshold 204, blurred tunnel result].

### Breathing focus and blurred echo backgrounds
- Camera Lens Blur breathing: Blur Radius 0 at the start, about 4 px at 1 s, back to 0, Easy Ease; repeat with 6 and 8 px at later beats (a shadow passing, a look at camera). Hexagon highlights where Gaussian Blur blurs evenly; renders slower (1.03 s a frame at 75 px). Moody title grade: Glow Radius 100 Intensity 0.5, per-channel Curves (Blue highlights up, RGB and Red highlights down), Hue/Saturation Reds (Saturation 90, Lightness 85), Camera Lens Blur 10 at the start, 1 at 0.5 s, 10 at the end (never fully sharp), Noise 10% last. Free: Blender Defocus (Polygon, 6 blades) plus Glare; web animated CSS `filter: blur` (hexagon bokeh needs WebGL, untested). Use Gaussian Blur when render time matters. Check: verified [Camera Lens Blur panel, Hue/Saturation 90/85, Noise 10%].
- Blurred echo of the subject behind it: Strata-cut clay in `~/workspace/custom-skills/video/2d-textures-colour-cutout-detail.md` (§10) — blurred duplicate scaled up with radial blur, rotated opposite.

## 12. Organic FX

### Ink and watercolour bleed
- Makes: text or footage that diffuses like ink on wet paper, re-rollable with one value.
- AE: precomp "Ink Base"; Camera Lens Blur on it; map layer: solid with Fractal Noise (Fractal Type Smeary, Noise Type Soft Linear, Contrast 250, Brightness 0, Scale 500, Complexity 6). On Ink Base, Blur Map Layer = the map, Source Effects and Masks, Blur Radius keyed 0 to 150 over about 2 s with F9, map hidden. New Random Seed gives a new pattern; a Subtract mask on the map (Feather 99 and 300) keeps letters legible. Paper: black-on-paper texture twice (Screen with brightened Curves above; Multiply with Invert above Curves, Rotation 90 below), plus an adjustment layer with Find Edges on Multiply so pigment pools at the edges.
- Principle: spatially varying blur from a noise map looks like pigment diluting; edge pooling is the missing cue of real watercolour.
- Free: Fusion Variable Blur with a Fast Noise mask (untested); Blender Defocus or Bilateral Blur with a Noise texture as depth, Sobel filter for edges; web SVG `feTurbulence` into `feDisplacementMap` or WebGL blur with a noise texture; CSS alone cannot do it.
- Pitfall: high render time.
- Check: verified [blur map dropdown, Fractal Noise values, masked map, dark pigment rims].

### Procedural light leaks
- Makes: fast red and blue colour flashes with organic motion.
- AE: solid, Fractal Noise (Scale 600, Contrast 50, Complexity 1 reduced from 6), Tint (white to pure red), Screen; Ellipse mask Feather 1000, Mask Path keyed about 6 frames following a real leak reference; blue duplicate with changed tint, new Random Seed, shorter; slower corner leak at 50%; real leak footage at 5% optional.
- Principle: use noise, not flat colour, so the light has turbulence; copy real leak timing.
- Free: Fusion Fast Noise plus Color Corrector plus soft Ellipse mask with Screen; Blender Noise Texture, Color Ramp, mask, Mix Screen; CSS animated radial-gradient with `mix-blend-mode: screen`.
- Check: verified [Light Leak Red stack with Fractal Noise, Tint, Mask feather 1000].

### Scan lines and dirt patches
- Makes: a surface that is never clean (titles, screens).
- AE: solid with Fractal Noise (Contrast 200, Brightness -50, Scale 300) plus Venetian Blinds (Transition Completion about 50 to 59%, Direction 90, Width 4, Feather 0), Gaussian Blur 4, Multiply; a second solid with Fractal Noise only on Multiply (Scale 300, slightly higher brightness).
- Principle: stack tiny structured noise and random noise so no layer is clean.
- Free: Fusion Fast Noise plus a Lines pattern on Multiply; Blender Noise plus Wave texture; CSS `repeating-linear-gradient` scanlines with `mix-blend-mode: multiply`.
- Check: verified [Fractal Noise and Venetian Blinds panels, Width 4, Direction 90].

## Licences, paid items and plugin stand-ins

- Free from the source: project files with texture loops, dither patterns and Hand Drawn setups are given behind the creator's email form or description links, with third-party textures removed. Open them yourself; they are not downloaded here, and license terms are the creator's. Photoshop brushes named in the notes (a free grain brush, Kyle T. Webster watercolour, "BM Grain") live behind the creator's links or Adobe; Krita brushes are a free route.
- VC Color Vibrance (Video Copilot) is free, name your price.
- Paid, ideas only: Deep Glow (use stacked Glows or Blender Glare), Trapcode Starglow (use Directional Blur at +45 and -45 or Glare Streaks), Shadow Studio 2 (use stacked Drop Shadows), Retro Dither and Pix Dither (use Bayer plus Threshold), Yellow Images 360 heads and pre-lit bust packs, stock texture packs, Epidemic Sound lightning SFX, the paid engraving project, the Kyle T. Webster brush pack (Adobe subscription).
- AE item status: Lightning is in the Obsolete group (still present); Advanced Lightning is the current one. CC Ball Action, CC Kaleida, CC Lens and CC RepeTile are bundled Cycore effects that still ship. Posterize Time, Turbulent Displace, Roughen Edges, Camera Lens Blur, Noise HLS Auto and layer styles all ship today.
