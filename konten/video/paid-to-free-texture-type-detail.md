# Paid-to-free detail: Vox art direction, texture and type

Full step-by-step builds for footage homogenization, layered backgrounds and texture/type looks; the analog Vox stack, posterize and texture blend/scale/frequency rules are in `paid-to-free.md`. All mappings UNTESTED — run once and look at frames before relying on them. Open when applying textures or making type/paper/print looks in Resolve/Fusion, Remotion or Blender.

## Footage and backgrounds

### Footage homogenization
makes mismatched archival clips look like one source.
  - Steps: adjustment layer 1: Fast Box Blur radius 6, radial mask, invert, feather (edges blur, eye goes to the middle);
    adjustment layer 2: CC Ball Action with grid spacing 0 (pixelation), Quick Chromatic Aberration about 2, Exposure with
    expression `wiggle(24, 0.05)`, Add Grain size 1.4 with viewing mode Final Output. Variants: force black and white,
    heavy grain, blur map, slight aberration. Rule: the exact effects matter less than identical treatment on every clip.
    The Short's own stack, numbered on screen at 0:20: 1. film grain, 2. blur map (edges soft, centre sharp),
    3. chromatic aberration. Its after shots also pull each clip's grade (orange phone sunset, teal cinema, beige home
    video) toward one muted, slightly cool look, so match the grade before the texture. It shows no editor panel, so
    it gives no values.
  - Free equivalent: Fusion: FastNoise grain Merge (Overlay) + Blur with a Ellipse mask + Brightness/Contrast driven by a
    Bezier expression `Time`-based noise; Resolve Color page: Film Grain OFX, Blur, Chromatic aberration in Fusion; Remotion:
    CSS `filter: blur() grayscale()` + an SVG `feTurbulence` grain layer at overlay + `opacity` jitter from `random(frame)`.

### Layered backgrounds instead of flat solids
gives a piece identity.
  - Steps: pull in 2 to 4 images that support the subject (capitol, newspaper scans, architecture), precomp them, add
    Tint on top: map blacks to dark grey (not pure black), whites slightly brighter so contrast stays subtle, add a texture.
  - Free equivalent: Remotion: `<Img>` layers with CSS `filter: grayscale(1) contrast(.7)` and `mix-blend-mode`; Fusion: Loader >
    ColorCorrector (Gain/Lift) > Merge; AE Tint equals Fusion `Duplicate`-free "Color Corrector" with Lift and Gain colours.

## Texture and colour (applying textures properly)

### Authentic texture from a physical source
scan a thrift-store magazine, apply a high-pass filter to isolate detail.
  - Steps: scan, Photoshop/AE high-pass, set to Overlay, Levels to tune strength, add Chromatic Aberration on text and
    graphics to mimic colour misregistration.
  - Free equivalent: Fusion: Loader > Blur (large) subtracted via Merge (Subtract/Difference) or Sharpen > ColorCorrector;
    Remotion/CSS: same high-pass with an SVG `feConvolveMatrix`; Blender Compositor: Filter node (Sharpen) + Mix Overlay.

### Make text sit in a textured surface
kills the pasted-on look.
  - Steps: (1) Turbulent Displace with size down to 2 (breaks sharp edges); (2) Displacement Map mapped to the texture layer
    beneath so the text bends with the surface; (3) Noise inside the text with grain size matched to the texture. Never use
    pure white or pure black text; nudge colours off. Text on Multiply.
  - Free equivalent: Fusion: Text+ > Displace (Reference = texture) > FastNoise masked in the Text+ shading > Merge Multiply;
    Remotion: SVG filter `feTurbulence` + `feDisplacementMap` on the text (`filter: url(#id)`), noise overlay with
    `mix-blend-mode: multiply`; Blender: Displace modifier or Shader Noise into text material.

### Print decay (ink bleed on type)
vintage magazine lettering.
  - Steps: Roughen Edges with the scale turned down; letterpress texture with Fractal Noise (lower brightness, reduce scale
    until ink looks pressed in); ink bleed = tiny Gaussian Blur plus a soft Drop Shadow.
  - Free equivalent: Remotion: SVG filter chain `feTurbulence` > `feDisplacementMap` (scale about 2) > `feGaussianBlur stdDeviation=.8`
    on text; Fusion: Text+ > Displace with FastNoise > Blur > Merge Multiply.

### Netflix-documentary typewriter text (full build)
macro paper, aged type, ink flecks, lens blur.
  - Steps: (1) paper texture (Texture Labs), crinkled area, Curves then Tint (sample shadows and highlights from reference for the oxidised look), re-add contrast with Curves; (2) text set to Multiply with letterpress blotch: Fractal Noise with raised contrast, lowered brightness, small scale (HLS Noise in grain mode works but is less controllable); (3) Roughen Edges, low scale and border; (4) ink bleed: Gaussian Blur 2.5 with Repeat Edge Pixels OFF, then stacked Drop Shadows: distance 0, opacity 50% softness 3; copy at lower opacity with more spread; third at 15% opacity more softness; copy all effects to the layer above, both on Multiply; (5) ink flecks: duplicate text, rename "ink fleck", turn fill off, black stroke 13, add Turbulent Displace (default) then Roughen Edges, raise border size, lower scale, raise sharpness; parent the fleck layer's Source Text to the main text; (6) precomp "macro paper", animate position left to right over 1.5 s, add adjustment layer Posterize Time 4 fps, add sound; (7) "sauce" adjustment layer: Quick Chromatic Aberration 0.5, Camera Lens Blur 8 to 13 with a blur map (shape layer, linear gradient black-white-black, layer hidden, Invert Blur Map ticked), then CC Vignette. Camera Lens Blur is very heavy: disable while working.
  - Use when / pitfalls: keep the paper moving with the text (the reference left it static and looked uncanny). Transition: shoot chaotic
    camera shake at the slowest shutter (Blackmagic Camera app) as a flash cut between two similar text comps.
  - Free equivalent: Fusion: Text+ > Blur 2.5 > Merge Multiply + DirectionalBlur/LensBlur node (`LensBlur` in Fusion Studio, Resolve "Lens Blur" OFX) with a Gradient-based Depth map; Remotion: stacked CSS `text-shadow` at 0 offset with increasing blur for ink bleed, SVG filter for roughen, `mask-image: linear-gradient` + `backdrop-filter: blur()` for the lens falloff; Blender: Compositor Defocus node (Z-buffer = gradient image) with Bokeh.

### Paper that looks real
paper assets in animation.
  - Steps: drop paper layer opacity about 5% (real paper leaks light; or two page layers with the top at about 90% so the
    second page shows through); never pure white: Curves, pull highlights down about 10%; tint slightly warm or cool to
    match lighting; add paper fibres or noise; add paper sound effects. For collage: tint paper and push highlights off-white.
  - Free equivalent: Remotion: `opacity: .95`, `filter: sepia(.1) brightness(.92)`, SVG `feTurbulence` fibre overlay; Fusion: Merge
    Blend 0.95 > ColorCorrector Gain highlights.

### Risograph overprint
misaligned ink layers in limited palette.
  - Steps: split animation into two comps (ink one, ink two); tint each with a different ink colour; set both to Multiply
    (overprint); inside each comp add halftone texture on Hard Mix at about 50% opacity; add slight offset between the two
    comps and animate the texture.
  - Free equivalent: Remotion: two `<AbsoluteFill>` layers with CSS `mix-blend-mode: multiply`, `filter` for tint, small
    `translate`, SVG halftone `<pattern>`; Fusion: two Merges (Multiply) with a Dither/Halftone via ColorCorrector Threshold on FastNoise.

### Halftone and moire
printed dots that shimmer.
  - Steps: high-res halftone texture (Texture Labs) over footage, Overlay or Linear Light, strength via Curves; reduce dot size
    with CC RepeTile; add slow camera movement so the overlay "dances" and moire appears.
  - Free equivalent: Fusion: Loader (halftone) > Transform (slow animated Size/Angle) > Merge Overlay; Remotion: CSS
    `radial-gradient` dot pattern with `background-size` animated and `mix-blend-mode: overlay`; Blender: Mix Overlay with tiled Image Texture.

### Collage cohesion and hiding low-res images
unify photos from different sources.
  - Steps: colour system (colour pick from strong references); Tint effect to map whites to one colour and blacks to another
    (dial back for subtle); hide low quality with a halftone or fine grain: use the texture as a luma mat for the photo and tweak Levels;
    less contrast in the background layers, more in the foreground (fake depth); cardboard texture over everything; fragment a photo into overlapping pieces with changed opacity and weave text/shapes between.
  - Free equivalent: Fusion: ColorCorrector Lift/Gain per layer, Merge with Loader as mask via Matte Control; Remotion: CSS `mix-blend-mode`
    and `mask-image` from a halftone PNG.

### Analog crunch (blur plus unsharp)
scans-like edges.
  - Steps: Gaussian Blur 2 px on an adjustment layer (ink bleed), then Unsharp Mask on top, radius about 5, amount to taste.
  - Free equivalent: Fusion: Blur (2) > UnsharpMask node (Size 5); Remotion: SVG `feGaussianBlur` then `feConvolveMatrix` sharpen.

### Animated shadow pattern
window or tree light moving across a still.
  - Steps: white solid, shape layers for window panes and an organic tree cutout; animate slightly; blur; tint cool shadows and
    warm highlights; precomp, layer over the image, Linear Burn, tune opacity.
  - Free equivalent: Fusion: Polygon/Rectangle masks on Background > Blur > Merge (Multiply) with animated Transform; Remotion:
    SVG shapes with `feGaussianBlur`, animated `translate`, `mix-blend-mode: multiply`; Blender: gobo on a Spot Light (Shader Editor image mask on light node).

### Movie title look (halation, grain, softness)
plain text becomes a film title.
  - Steps: halation = reddish glow via Inner and Outer Glow; animated Add Grain; low Gaussian Blur for optical softness.
  - Free equivalent: Fusion: Text+ > Glow (red tint) > Blur > Merge with FastNoise grain; Resolve Color page Halation OFX; Remotion:
    CSS `text-shadow: 0 0 8px rgba(255,60,40,.6)` and `filter: blur(.4px)`.

### Fractal-noise light streaks behind titles
premium moving light.
  - Steps: new solid, Fractal Noise; Transform > turn off Uniform Scaling, compress scale width to get thin streaks; Evolution
    expression `time * 200`; Levels to crush contrast; texture on top.
  - Free equivalent: Fusion: FastNoise with non-uniform Size X/Y, animate Seethe/Detail via Time expression, then Brightness/Contrast;
    Remotion: SVG `feTurbulence` with `baseFrequency="0.002 0.08"` and animated `seed`/`baseFrequency` by frame; Blender: Noise Texture with Mapping scale.

### Photo depth treatments (three-layer)
documentary photo that never looks flat.
  - Steps: fringe blur (soften frame edges, subject sharp), film dust from Texture Labs, vignette, slow zooms. Variant: dust
    overlay or shadow overlay from Adobe Stock in Premiere with a slow keyframe drifting light.
  - Free equivalent: Resolve Edit/Fusion: Blur with Ellipse mask inverted, Loader dust Merge Screen, Vignette node, Transform Size keyframes; Remotion: CSS `mask-image: radial-gradient` + `backdrop-filter`.
