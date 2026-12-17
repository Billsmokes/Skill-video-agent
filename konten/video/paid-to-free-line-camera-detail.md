# Paid-to-free detail: film/screen, line and markup, camera and transitions

Full step-by-step builds for the techniques summarised in `paid-to-free.md`. All mappings UNTESTED — run once and look at frames before relying on them. Open when building gate weave/CRT, pencil/marker/callout animation, parallax, maps, page turns or seamless cuts in free tools.

## Film and screen emulation

### Gate weave and exposure flicker
old-film jitter for stills and titles (Stranger Things).
  - Steps: Effect > Distort > Transform with a subtle `wiggle` on Position; Effect > Color Correction > Exposure with a tiny
    `wiggle` on Exposure; add grain: two expressions, one each. Example: `wiggle(24, 0.05)` on exposure.
  - Free equivalent: Remotion: `translate(random(`x${frame}`)*2-1 px, ...)` per frame plus `filter: brightness(1 + (random(`b${frame}`)-.5)*0.05)`; Fusion: Transform with a Perturb/Random expression, ColorCorrector Gain with `Perturb`/`Random` expression (Fusion modifier "Perturb").

### Screen treatment (monitor and CRT look)
web or laptop recordings feel like a screen.
  - Steps: adjustment layer "screen treatment": Venetian Blinds (Transition Completion about 5%, direction 90 for horizontal
    lines, width about 8, feather 1), Solid Composite with black background so the scan lines show black not transparent;
    duplicate with rotation 180 for a pixel grid; Quick Chromatic Aberration about 1.2; CC Lens for bulge (remove for flat laptop); Lumetri
    vignette; Exposure with expression `wiggle(240, 8)` style (spoken "240 8") for refresh flicker. Old TV: animate a soft black bar sliding top to bottom on loop and shift white balance for phosphor cast; film a real CRT on 50% grey as an overlay set to Overlay; vintage TV frame from Adobe Stock; slow camera move across the screen.
  - Free equivalent: Fusion: Background (black) with stripe via Rectangle repeat (`Duplicate`) or a procedural gradient Merge Multiply for scan lines; LensDistort for bulge; Remotion: CSS `repeating-linear-gradient(0deg, transparent 0 3px, rgba(0,0,0,.25) 3px 4px)` overlay, SVG chromatic offset, `filter: brightness()` flicker via `random(frame)`; Blender: Compositor Lens Distortion + Mix Multiply scan texture.

## Line and markup animation

### Pencil/pen line draw
hand-drawn underline or arrow.
  - Steps: Pen tool, draw a rough path (do not go end to end, nudge points up and down); stroke 5 px; Add > Trim Paths: keyframe End
    from 0 to 100 over 1 s, light easing (Motion plugin handles); Roughen Edges with border size about 3.5 (below stroke width,
    border 8 on a 5 px stroke erases it); pen look blend mode Multiply; edge boil: alt-click Random Seed and type `time*4`; Posterize
    Time 12 adjustment layer. Animate out: keyframe Trim Paths Start 0 to 100. Taper: Stroke Taper "End Length" tuned like a pen lifting; Turbulent Displace amount about 50, scale and complexity 2; Roughen Edges for graphite, Photocopy effect for ink (adjust border).
    Stronger edge boil: Turbulent Displace amount 80, size 2; duplicate with larger size and lower amount for more movement.
  - Use when / pitfalls: border size too large deletes the stroke.
  - Free equivalent: Remotion: SVG `<path>` with `strokeDasharray=len` and `strokeDashoffset` animated by `interpolate`, SVG filter `feTurbulence` seed changed every 3 frames (`seed={Math.floor(frame/3)}`) with `feDisplacementMap`; or `@remotion/paths` `evolvePath`; Fusion: Polyline mask with Start/End Stroke animation (Mask `Polyline` > "Write On" start/end) + Displace with FastNoise Seethe; Blender: Grease Pencil with Build modifier and Noise modifier (set Noise frame step 3).

### Marker highlighter
highlight lines of text.
  - Steps: path over the line, yellow stroke, scale about 25 px, blend Multiply so black text shows; Trim Paths End 0 to 100, minimal
    easing (viewer is reading along); duplicate and stagger to next line; Turbulent Displace size 2 (rough edges), duplicate with larger
    size and lower amount (inconsistent hand); copy effects; Posterize Time on top. Scale rule: a highlighter cannot cover a big header.
  - Free equivalent: Remotion: SVG path stroke with `mix-blend-mode: multiply` and `stroke-dashoffset` animation; Fusion: Polyline Mask + Merge Multiply.

### Contrast callout (hard-cut focus)
dims everything but the target.
  - Steps: adjustment layer with Curves: pull the bottom (black) point up to lower contrast (faded look); pen mask around the target,
    Invert, feather; drop contrast to midpoint; hard cut it on with a circuit-breaker or mechanical click SFX; parent label, callout, map and
    texture (Multiply, below label) to a null "controller" and animate scale and position with an ease-in whose velocity peak lines up
    with the callout start (cut at the curve peak).
  - Text version: duplicate text, animate the lower copy opacity 100 to about 20, controller null scale up about 10%; reveal the top copy
    masked around key words with Linear Wipe: angle 270, completion 100 to 0, feather about 55, offset slightly after the zoom; paper texture on Screen.
  - Free equivalent: Remotion: `<div>` dim layer with `backdrop-filter`/`opacity` and an SVG `mask` (evenodd rect + path) with `feGaussianBlur` feather; Fusion: ColorCorrector on a Polygon-masked Merge; Blender: Compositor Mix + Ellipse Mask node with feather.

### Focal callout (focus pull on a map)
sharp pocket, blurred surround.
  - Steps: shape layer, full-size, radial gradient fill (hidden), rename "gradient map", compress the gradient's two stops closer; adjustment
    layer with Compound Blur: Blur Layer = gradient map, Effects and Masks, Invert Blur ticked; animate gradient start point between regions with long extreme easing. Also: Radial gradient Multiply + Compound Blur center point. Camera-search variant ("focus hunting"): adjustment layer Fast Box Blur keyframed like a DSLR refocusing, best on fast motion or zoom.
  - Free equivalent: Fusion: `Blur` node with Blend/Mask input = Ellipse mask animated (Soft Edge high), or `LensBlur`/`DepthOfField` fed by a Gradient depth; Remotion: two layers, sharp image under a `filter: blur()` copy masked with `mask-image: radial-gradient(circle at X Y, transparent, black)`; Blender Compositor: Defocus with Z-pass from gradient.

### Radio-wave call-out (location pulse)
expanding rings on a map.
  - Steps: new solid; Effects and Presets > Radio Waves (built in), white, start width about 8, end width 0 or 1; position keyframed to track the
    point; stroke profile Sawtooth In; 3D layer with orientation set flat for a 3D look; scale up to cover; add Compound Blur
    with the gradient map and Quick Chromatic Aberration about 0.8 to blend. Related built-ins: switchable cursor element (double click to get an
    animatable cursor), number counters (monospace so digits do not jitter).
  - Free equivalent: Remotion: N SVG `<circle>` with `r = interpolate((frame+i*10)%60,[0,60],[0,R])` and fading `opacity`; wrap in CSS `transform: rotateX(70deg)` for 3D; Fusion: Ellipse (Border Width) copies with offset Time via expression `Time%1`; Blender: Array of animated circles/Geometry nodes with Curve Circle and scale keyed by `frame`.

### Ink bleed reveal and logo reveal
crawling ink uncovers art.
  - Steps (luma mat): ink bleed overlay footage above the artwork; artwork layer track matte "Inverted Luma Matte" (bright overlay shows the design).
    Footprint-style spread: Simple Choker animated 100 to 0 then Roughen Edges; logo version: Simple Choker (positive down to 0), Roughen Edges, Posterize Time 12.
  - Free equivalent: Fusion: Loader (ink footage) > Luma Keyer/ChannelBooleans into Merge Effect Mask of the artwork; Matte Control node; Remotion: CSS `mask-image` with a video, `mask-mode: luminance` and `<OffthreadVideo>`; choker equals SVG `feMorphology operator="erode" radius` animated + `feTurbulence` displacement.

### Animated text presets (Vox typography)
Text Animator saved as presets.
  - Steps: Text layer > Animate > per-character properties: yellow brand colour pops then fades to charcoal for legibility; random letters appearing; odometer
    pop-in (letters arrive like a slot machine). Save to a preset. Keep one text animation at a time.
  - Free equivalent: Remotion: split string into `<span>`s, per-index `interpolate` with delay `i*2` frames, colour interpolate yellow to charcoal, slot machine via `translateY` through random glyph list; Fusion: Text+ Write On / Follower modifier with Range.

### Jitter (paper cutout motion) instead of wiggle
stop-motion snaps.
  - Steps: apply on position, rotation or scale via two lines of expression: values snap to a new random offset every few frames rather than smoothly oscillating (a wiggle oscillates, jitter steps). Useful on text for a paper-cutout feel. Equivalent: Posterize Time on the layer.
  - Free equivalent: Remotion: `const step = Math.floor(frame/4); const x = (random(`x${step}`)-.5)*8;` Fusion: Transform Center with a Perturb modifier plus Held Time Speed or Expression `math.floor(time/4)`; Blender: Noise F-Curve modifier + Stepped Interpolation.

### Spotify Wrapped 2025 look
repeating outlines, ripple, difference overlays.
  - Steps: shape layer with stroke, Offset Paths to expand concentric outlines; adjustment layer Wave Warp to ripple the whole frame; stack comps and set the top to Difference for trippy overlays; keep artwork in black, white and 50% grey then Tritone to map to the palette in one pass (mask and invert for variation); scribbles: Turbulent Displace with animated Evolution.
  - Free equivalent: Remotion: loop of SVG paths with `stroke` and CSS `transform: scale()` (or `offsetPath` via `polygon-offset` library) plus SVG `feDisplacementMap` with `feTurbulence`; CSS `mix-blend-mode: difference`; Fusion: Rectangle border copies, Displace, Merge Difference, Color Gradient map via `ColorCurves` or `GradientMap`-style `Gradient` with `Map Range`.

### Audio visualizer (stylised)
reactive waveform.
  - Steps: new solid, Audio Waveform effect, Audio Layer dropdown to the track, display analog lines, dots or digital, raise Maximum Height; duplicate several times with
    different styles and colours, slightly offset; two Glow effects stacked, grain on top.
  - Free equivalent: Remotion: `@remotion/media-utils` `useAudioData` + `visualizeAudio({fps, frame, audioData, numberOfSamples})` drive SVG bar heights; Fusion: no audio waveform node natively but use Fusion's Audio Waveform via Fuse/“Bar” expression with `Audio` modifier; Blender: Bake Sound to F-Curves (Graph Editor > Channel > Bake Sound to F-Curves) driving scale.

## Camera, depth and transitions

### Cutting the curve (seamless cut at peak velocity)
invisible hard cut between two scenes or photos.
  - Steps: keyframe scale/position of the first object with heavy ease in and out; parent the second object to the first so they share the same movement and
    position; open the Graph Editor, find the peak of the velocity curve, make a hard cut there; for Vox look add Posterize Time 12. Gradient sweep plus card rotation
    version (Google-style ads): extreme ease curves (fast acceleration and deceleration), cut mid-curve keeping the same direction. Cut on action: cut wide to tight mid climb of a bar; avoid cutting on stillness.
  - Free equivalent: Remotion: single `interpolate` curve using `Easing.bezier`, reuse the same transform value for the next `<Sequence>` start (`from=cutFrame`); Fusion: Transform keys with Spline velocity at peak then Dissolve with 0 frames; Blender: same F-curve on an Empty parent, camera cut via Timeline marker bound (Ctrl+B).

### 2.5D parallax from a still
depth in a flat photo or design.
  - Steps: choose an image with clear foreground, midground, background; separate layers in Photoshop and patch hidden areas with Clone Stamp (or Generative Fill); AE: enable 3D
    on all layers and space in Z; the free Depth plugin has a one-click Disperse; slowly dolly or pan the camera. Glow on text: free Saber plugin plus Four-Colour Gradient set to Hue (Google ad).
  - Free equivalent: Fusion: Loader per layer > Transform with Z in `Transform3D` (ImagePlane3D) > Merge3D > Camera3D > Renderer3D; Remotion: `@remotion/three` with `ThreeCanvas` planes at different Z and a `PerspectiveCamera` animated, or CSS 3D `perspective` with `translateZ`; Blender: image planes via Import Images as Planes add-on, camera dolly, Shader Principled with alpha.

### Vox-style map animation
clean map with highlighted regions and reveal.
  - Steps: source a clean map (OpenStreetMap, Library of Congress, or Google Earth Studio for non-commercial; B/W map render); shape layer tracing regions, colours per region, blend Overlay
    (drop map saturation first); reveal with CC Burn Film animated 100 to 0; texture overlay; animated clouds/smoke video for depth; match client brand themes; overlays built in Photoshop and revealed with smoke video.
  - Free equivalent: Remotion: SVG regions (`d3-geo` projecting GeoJSON) with `mix-blend-mode: overlay` and a `clip-path`/mask from a noise video for burn reveal; Fusion: Polygon masks, Merge Overlay, Dissolve via noise Luma matte; Blender: BlenderGIS import + emission material.

### Page turn on documents
tactile newspapers and archival photos.
  - Steps: CC Page Turn on the layer; animate Fold Position from one corner to the other; raise Fold Radius to soften; Posterize Time 8 fps on top for stop motion.
  - Free equivalent: Blender: plane with Subdivision + Simple Deform (Bend) or Cloth; Fusion: no built-in page curl, use a Warp/Displace on a Grid3D (Grid3D > Displace3D > Renderer3D); Remotion: CSS 3D with `transform: rotateY()` and `transform-origin: left`, split into strips for curl.
