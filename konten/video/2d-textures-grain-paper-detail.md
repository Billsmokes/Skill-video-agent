# 2D textures detail: Grain, paper and texture loops (§1–2)

Full recipes for the main textures/retro/shading reference (`~/workspace/custom-skills/video/creator-generalist/references/upstream/plugins/2d-generalist/skills/2d-generalist/references/textures-retro-and-shading.md`), which defines `verified`/`heard`/`untested` and the rules that repeat across recipes. Open before adding grain, stipple, paper/speck/grit loops, per-piece texture or watercolour shadow.

## 1. Grain and noise

### Gray-solid overlay grain and Noise HLS Auto
- Makes: film or print grain without blurring what is underneath.
- AE: Layer > New > Solid, exactly 50% gray, blend mode Overlay (invisible on its own). Add Noise (about 10) or Noise & Grain > Noise HLS Auto (Noise Grain, Lightness 5 to 10, Grain Size 2, Noise Animation Speed 12 or 24) plus Gaussian Blur if softer grain is wanted. Optional Posterize Time 12 on the solid slows the crawl. Built-in alternative: Noise & Grain > Add Grain (Intensity 0.5, viewing mode Final Output; heavy to render). Plain Noise as the last effect: 6% (crime title), 8% (book cover), 10% (moody grade), 20% with Use Color Noise off (neon 80s). Noise on a bare effects adjustment layer softens everything below, hence the gray solid.
- Principle: Overlay leaves mid-gray unchanged, so only the noise variation adds contrast. Add grain last so it unifies stacked elements.
- Free: Fusion Fast Noise plus Blur, Merge Apply Mode Overlay (untested); Blender compositor Noise Texture, Blur, Mix set to Overlay; web `mix-blend-mode: overlay` on a gray `feTurbulence` layer (baseFrequency about 0.8, seed stepped 12 times a second); canvas `globalCompositeOperation = "overlay"`.
- Pitfall: scale the noise layer up (350% seen) so grains are visible at video size; do not stack grain on every layer.
- Check: verified [Noise HLS Auto values, Noise 6% and 20% frames]; the gray-solid Overlay method heard.

### Noise against banding, and grain to match footage
- Makes: dark or full-range gradients without visible steps; a flat element that carries the same grain as a photo or plate.
- AE: project depth 16 bits per channel (Alt-click the depth label in the Project panel), then Noise at 1% (2 to 3% if banding persists, Use Color Noise and Clip Result Values on) above the gradient. To match footage, skip Match Grain: add Noise by eye at 1 to 2%. Gritty red look: Noise HLS Auto (Grain, Lightness 100, Speed 24, Grain Size 1.0), Tint (black to black, white to red), then Levels with the input black dragged right to crush noise in the blacks. Photoshop equivalent: new 50% gray layer, Smart Object, Overlay, Filter > Noise > Add Noise (5 is enough; 10 is too much) with a Screen paper texture above.
- Principle: noise trades visible steps for invisible dither; the colour count is unchanged.
- Free: Blender Output properties > Post Processing > Dither (0 to 1); Fusion low-strength Fast Noise on top (untested); web add 1/255 random offset before quantising, or a tiny noise PNG overlay.
- Pitfall: add noise before compression; a title on noisy footage looks pasted in without it.
- Check: verified [Noise HLS Auto, Tint and Levels frame; Noise 3.0% banding example; Photoshop Add Noise frame]; the 16 bpc step heard.

### Dissolve-mode grain and stipple gradients
- Makes: a soft shadow or rim light turned into one-pixel stipple that follows a light direction (the inside of an iris, a background gradient).
- AE: duplicate the shape layer, fill black, draw an Ellipse mask where the light comes from, tick Inverted, Mask Feather 55 to 65 px, blend mode Dissolve. Add a top adjustment layer with Turbulent Displace (Amount 30, Size 2, Displacement Turbulent) to smudge the pixels. Rim light: duplicate, white, expand the mask, feather 20. For a background: yellow solid with Fill, a feathered Mask Path animated with hold or eased keys, mode Dissolve over a blue solid. For infinite zoom: use tiny feathers (about 6 px); the dissolve grain stays pixel-sharp when scaled, and rendering the result downscaled into a 1080 comp removes harsh noise.
- Principle: Dissolve turns opacity into random per-pixel on/off, so a soft gradient becomes a dither; a little displacement breaks the pixel-perfect look. It re-seeds every frame, so it reads animated; hold keys if a still grain is wanted.
- Free: Krita Dissolve blend mode with Alpha Lock (same method as Photoshop Dissolve brush at size 300 on a 3200 px canvas; canvas size sets grain size); Blender compositor Noise Texture compared to a gradient with Math Greater Than; Fusion Fast Noise through Threshold on a soft Ellipse mask (untested); web `step(noise, gradient)` in canvas, or `feTurbulence` plus `feComponentTransfer` with a discrete table.
- Pitfall: Turbulent Displace on an adjustment layer bumps clean lines too.
- Check: verified [Dissolve layers with inverted mask feather 65; Turbulent Displace 50/100 before change and 30/2; yellow Dissolve gradient layer; 400% grain close-up].

### Animated stipple grain inside the art only
- Makes: a dancing speckle visible only where the artwork is.
- AE: solid exactly 50% gray named "Grain Texture" below the Effects layer. Noise HLS Auto (Noise Uniform, Lightness 100%, Hue 0, Saturation 0, Speed 24). Scale 100 to 350%, blend Overlay, enable Preserve Underlying Transparency (T switch).
- Principle: gray in Overlay does nothing; preserving transparency limits it to the art.
- Free: web SVG noise tile with `mix-blend-mode: overlay` and `mask` of the art; Blender Noise to Mix (Overlay) multiplied by the art alpha; Fusion Merge Overlay with Fast Noise and the art alpha (untested).
- Check: verified [frame 5:20].

### Grain shading with Roughen Edges and Set Matte
- Makes: a halftone-like grainy shadow made from a flat shape, hand-printed riso shading that boils.
- AE: Pen shape for the shadow, parented to the body. Effect order: Set Matte (Take Matte From Layer = body layer, Use For Matte = Alpha Channel, Composite Matte with Original and Premultiply on; both layers Continuously Rasterize), then below it Roughen Edges: Edge Type Roughen, Border 100 to 200 (150 typical, 50 for a highlight), Scale 10, Edge Sharpness 1, Fractal Influence 1, Complexity 2. Roughen must sit below Set Matte so it roughens the shape, not the matte (Set Matte instead of a track matte keeps the stack reorderable). Crush the alpha with Levels, Channel Alpha: black input about 33, white about 215. Boil: Alt-click Random Seed (Evolution Options) and use `time*4`. Rim light: duplicate, fill white, new path, Border 50 to 100. Highlights duplicate the shading path nudged to the edge. Edge Type Spiky or Rusty change the texture.
- Principle: roughening the alpha edge of a gradient shape turns a soft gradient into stipple; stepping the seed makes it boil, which hides that the gradient moves while the texture does not.
- Free: Fusion gradient plus Fast Noise through Threshold, seed `floor(time/4)` (untested); Blender compositor gradient or mask plus Noise Texture and Math Greater Than; web SVG `feTurbulence` plus `feComposite` or `feComponentTransfer` discrete, `seed={Math.floor(frame/4)}` in Remotion.
- Pitfall: longer renders; no effect on adjustment layers (needs alpha); the path must be re-nudged whenever the main shape changes. Pair with 12 fps.
- Check: verified [Set Matte plus Roughen Edges Border 150 and 10 Scale, Levels Alpha, Border 100 and 50 frames].

### Hand-drawn grain loop clipped per part
- Makes: painted grain shading for characters, looping and moving with each part.
- AE: draw dark arcs on 4 to 5 frames with a grain brush in Photoshop, import as Composition with Retain Layer Sizes, set each frame 2 frames long, enable Time Remapping, key the frame before the last, delete the last key, `loopOut()`. Per part: Fill with a darker version of the part colour, Set Matte (part layer, Alpha Channel), Continuously Rasterize, parent to the part, mask out regions with the Pen tool. Shy the grain layers (about 36 on a full character).
- Principle: grain in a darker tone of the local colour reads as shading; a looped texture clipped to a shape travels with it.
- Free: Fusion Loader loop with matte (untested); Blender image sequence texture, cyclic, mixed with Multiply through the part alpha; web CSS `steps(5)` sprite animation with `mask-image`, or `feTurbulence` grain `feComposite in2=part operator=in`.
- Pitfall: many layers slow Ram Preview.
- Check: verified [Fill plus Set Matte plus parent frame]; loopOut heard.

## 2. Paper and texture loops

### Looping paper, speck and grit texture
- Makes: a scanned-paper or speck overlay that crawls like film; the single most reused element of the style.
- AE: scan paper (best painted black) at high resolution. In a 4K comp make 4 layers of 2 to 4 frames each, each a different crop or rotated 90/180 degrees (two different sheets hide repeats). Loop it: Enable Time Remapping, key the frame before the end, delete the last key, Alt-click the stopwatch, Property > Loop Out, giving `loopOut(type = "cycle", numKeyframes = 0)`. In the shot: blend Screen (light specks, black vanishes) at 50% for retro film, or Multiply at about 40% for dark patches. Curves outside the texture comp (steep: black point near 6, white point near 46% input) set strength. Alternatives: import a numbered JPEG sequence, Interpret Footage > Main > frame rate 6, Loop 50 times; Time Stretch 200% to slow the jitter; texture comps trimmed to the work area first. For poster loops, copy and paste the sequence to fill the comp, since a loop expression can drop frames. Single paper frames flashed for one frame at transitions add impact.
- Principle: a few different-looking frames cycled at 6 to 12 fps read as moving physical media; keep control (Curves) outside the comp so one texture serves light, heavy and tinted uses.
- Free: Fusion Loader with Loop, Merge Apply Mode Screen, Color Curves; Blender compositor Image Sequence into Mix (Screen or Multiply) with RGB Curves; Remotion `images[Math.floor(frame/2) % 4]` with `mix-blend-mode: screen`; CSS `animation: grain 0.33s steps(4) infinite` on `background-position` with `transform: rotate()`; ffmpeg `blend=all_mode=screen`.
- Pitfall: crops must differ enough; commercial texture packs are paid, so scan your own.
- Check: verified [four rotated Paper Scan layers; Time Remap loopOut cycle expression; Interpret Footage rate 6 and Curves plus Invert plus Screen at 35% scale; Light_Texture Screen with steep Curves]. Film emulsion double exposure (grayscale Screen texture inside an Alpha Matte of the subject) verified on frame.

### Texture control: Curves, dark twin, recolour
- Makes: sparse specks, light and dark grain from one source, and grain in palette colours instead of black or white.
- AE: above a Screen texture add Curves: pull the black end right (to about 0.2) and the top handle steep (about 0.25) until only speckles remain. Dark twin: duplicate, Multiply, Effect > Invert, rotate 180 so the two do not cancel. Recolour: (a) palette-colour solid under the texture with Track Matte Luma; (b) VC Color Vibrance (free from Video Copilot, pay what you want) with Matte Alpha set to Alpha Matte Only, then Fill; (c) Tint (black to a colour, white to another). Extract (Effect > Keying > Extract, drag the histogram window to keep the brightest values) then Fill in any colour gives controllable density and beats blend modes for colour freedom. Tint dark specks purple (palette-tinted) rather than black.
- Principle: a tone curve decides how much texture shows; luminance can become alpha, then any colour is applied.
- Free: Blender Color Ramp or RGB Curves into Mix, Color Ramp with first stop alpha 0 then Mix with colour; Fusion Luma Keyer or Custom Tool into Background (untested); web `filter: contrast(3) brightness(.8)` then `mix-blend-mode`, SVG `feColorMatrix` luminance-to-alpha (`0 0 0 0 r  0 0 0 0 g  0 0 0 0 b  .3 .6 .1 0 0`), `mask-mode: luminance`.
- Check: verified [Curves values and Tint panel; Fill, VC Color Vibrance and Curves effect list; Extract histogram visible]. The blend mode on the second light texture was unsettled between frame and narration; check on your build.

### Per-piece paper texture and displacement by the paper
- Makes: a texture that moves with each cut piece, and art that bends as if glued over a paper photo.
- AE: per piece, a 50% gray texture on Overlay copied per piece, Effect > Channel > Set Matte (Take Matte From Layer = piece, Alpha Channel, Stretch Matte to Fit, Composite Matte with Original, Premultiply on), Continuously Rasterize on both, parent to the piece; use a second paper source on every other copy (Alt-drag a project item onto selected layers). Pale layers: Brightness & Contrast; very dark layers: Screen plus Curves. Poster warp: duplicate the paper loop as "displacement map" (hidden), Curves to push white up and black down with mid-gray in the middle, then Displacement Map on the effects layer (Map Layer = it, Source Effects & Masks, horizontal and vertical Luminance, Max Horizontal -2 and Max Vertical -2, Center Map, Expand Output on), plus Turbulent Displace Amount 3 Size 30, Random Seed `time*4`, Transform with Position `wiggle(6,1.5)`, Posterize Time 6.
- Principle: gray means no move, white and black push opposite ways; sync the posterize rate (6 fps) with the texture's change rate (every 4 frames at 24 fps) so everything moves on one beat.
- Free: Fusion Displace or Texture node fed by a blurred paper photo (untested); Blender Displace node with the paper as vector, Mix Multiply and Screen; web SVG `feDisplacementMap` fed by `feImage`, `mix-blend-mode`, CSS `steps()`.
- Pitfall: too much map contrast gives fuzzy edges; soften the curve.
- Check: verified [Set Matte panel and Texture 01 on Overlay; six trimmed layers, Curves, Turbulent Displace 3/30, Displacement Map -2/-2, Posterize 6].

### Texture fills: hole-punch wear, Motion Tile, jittering plastic
- Makes: worn paint, tiling fills, a still texture that looks like a new sheet every few frames.
- AE: hole-punch wear: paper texture with Curves (steep, black plus a few white specks), blend mode Silhouette Luma, check on a pink comp background; more contrast gives more holes. Too-small texture: Effect > Stylize > Motion Tile with Mirror Edges and larger Output Width and Height instead of scaling up. Jitter: one cling-wrap image re-seated every 4 frames at a new Position, recoloured copies, an inverted Alpha Matte so it shows only on the art.
- Principle: a luma matte from a texture erodes the art under it; re-seating the same texture at a new offset reads as a fresh sheet.
- Free: Fusion Luma Keyer into Matte Control or a Multiply on alpha (untested); Blender texture as Factor of a Transparent BSDF, stepped Mapping node (F-curve Constant); web `mask-image` with a speckle PNG and `mask-mode: luminance`, `background-position` with `steps(1)`.
- Check: verified [hole-punch checkerboard frame]; Motion Tile Mirror Edges and jittering plastic heard.

### Watercolour shadow and clipped texturing
- Makes: a painted shadow tucked inside a flat shape; texture painted only inside layers.
- AE: four watercolour blobs painted in Photoshop (darker in the middle), imported as a composition with Retain Layer Sizes, stacked above the wall, a duplicate of the wall as Alpha Track Matte; Curves on the Red channel to lift red in the shadows so the texture reads as a warm shade of the wall, not black; opacity 25 to 35%; key Position up while the house is airborne; roof gets curves almost to the bottom. Photoshop: one layer per element, Alt-click between layers for clipping masks, paint texture only on the side away from the light (top-left light means bottom-right shading), rim light on the right edges, Color Overlay to recolour, a scanned paint texture clipped on Multiply with Curves, a distress texture on Screen above everything.
- Principle: clip a layer to a shape so detail never spills; split shading into one layer per light type.
- Free: Krita Inherit Alpha toggle and grain brushes; Fusion Merge with a Matte from the wall (untested); Blender compositor Set Alpha plus Mix Multiply, Grease Pencil layer mask (untested); web CSS `mask-image`, SVG `clip-path`.
- Check: verified [Curves Channel Red on Alpha-matted watercolour layer; clipped layer stack with Alt+Tab; clip layer shadow; Multiply scan with Color Overlay].
