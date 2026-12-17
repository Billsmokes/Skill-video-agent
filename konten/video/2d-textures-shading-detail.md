# 2D textures detail: Flat shading, shadows and reflections (§8, first half)

Full recipes for the main textures/retro/shading reference (`~/workspace/custom-skills/video/creator-generalist/references/upstream/plugins/2d-generalist/skills/2d-generalist/references/textures-retro-and-shading.md`), which defines `verified`/`heard`/`untested` and the rules that repeat across recipes. Open before shading flat art: four-step formula, feathered masks, layer styles, form/contact/reactive/stacked shadows, reflections.

## 8. Lighting and shading

### Four-step flat shading formula
- Makes: volume on flat vector animation with four layers: form shadow, ambient occlusion (AO), reflected light, highlights, plus an optional gel layer.
- AE: Form shadow: duplicate the main layer, Fill dark gray with Invert (fills everything not the shape), move up, Preserve Underlying Transparency, blur; for a simple shape duplicate, darken, mask, feather. AO: dark solid with Preserve Underlying Transparency, blend Multiply, Pen mask feathered, a second mask on Subtract where there is no shadow, vary feather along the path with the Mask Feather tool (under the Pen tool group). Reflected light: duplicate to the top, fill black, layer style Inner Glow, blend Screen. Highlights: rounded strokes with Path animated over a few frames; sharp for juicy surfaces, blurred for rough ones. Gel (translucent): Gradient Ramp blue to cyan, a feathered bright cyan solid at the bottom with Turbulent Displace, a white one on that; a blurred duplicate under it is a "magical drop shadow".
- Principle: light cannot reach creases (occlusion), bounces back in the colour of the nearby surface (reflected), glints on glossy parts; translucent objects glow on the side away from the light.
- Free: Blender renders it natively (Ambient Occlusion, Principled BSDF Transmission and Subsurface) or Grease Pencil Shader FX (Rim, Shadow); Fusion Merge Multiply for AO, Soft Glow for reflected light; CSS `box-shadow: inset 0 -10px 20px`, `mix-blend-mode: multiply|screen`, SVG `feGaussianBlur` plus `feComposite operator="out"` for the inverted fill.
- Pitfall: do not shade everything; some projects skip steps.
- Check: verified [layer stack with modes, AO mask feather, gloss sphere, gel with glitter]; feather amounts not given.

### Feathered-mask lighting
- Makes: soft cel shading, rim lights, vignettes and spotlights from masks, no painting.
- AE: duplicate the character layer, Fill a darker palette colour, Pen mask, F for Mask Feather (12 px for a rim on Subtract; 55 to 100 px for head shadows; 500 px for a blob on a circle with a small Rotation key; 1000 px for a passing shadow). Several masks on one layer cover both eyes. Highlight: same with a white fill. Highlight on a sphere: three white layers with different feathering (very soft, medium, tight). Vignette: black solid, double-click Ellipse for a comp-size mask, Inverted, Feather, shape with the Pen, optional Turbulent Displace for grit (more control than the Vignette effect). Spotlight behind a subject: white solid, Ellipse mask with a huge feather, a second solid with a smaller mask and less feather for a brighter centre (not one radial gradient).
- Principle: layered gradients with different softness read as natural falloff; one feathered shape per light or shadow is cheaper than painting.
- Free: Fusion Polygon or Ellipse mask with Soft Edge into a Merge; Blender Grease Pencil with Blur FX, or compositor Ellipse Mask, Blur, Mix; web blurred SVG `<path>` clipped to the shape, stacked CSS `radial-gradient`, `filter: blur(250px)`.
- Check: verified [Mask Feather 500 frame, Shading solids and halo, Vignette and Circle layers, Shading comp with highlight layers]; vignette ellipse steps heard.

### Layer styles for volume
- Makes: a 3D-looking ball, glossy tube or glowing character from layer styles only (Layer > Layer Styles, not Effects; they follow the alpha).
- AE (ball): Inner Shadow (Multiply, black, 75%, Use Global Light off, Angle 120, Distance 85, Size about 100); Inner Glow (Choke 20%, Size 100, a mint slightly greener than the shape); Bevel and Emboss (Inner Bevel, Smooth, Depth 100%, Direction Up, Size 215 and not higher, Soften 0, Angle 120, Altitude 30, Highlight Screen white 75%, Shadow Multiply 75% recoloured bright pink so it multiplies to a blue near the background); Gradient Overlay set to Overlay (Normal goes muddy).
- AE (glossy tube): Inner Shadow white, Normal, 100, Angle -60, Distance 15, Size 15, then Bevel and Emboss Size 75 with the shadow recoloured purple.
- AE (art already animated): on a precomp, Inner Glow Overlay (not Screen, which overexposes linework), 100%, Technique Softer, Source Edge, Size 75, Range 50%, pale yellow; Outer Glow 100%, Size 120 to 125, colour eyedropped from the art.
- Principle: light direction and a tinted multiply shadow carry more colour than gray; each style is a soft layer that flips on and off; changing the base colour re-shades everything.
- Free: Blender Fresnel or Layer Weight with a Color Ramp, or a matcap on a sphere; CSS `box-shadow: inset -20px -20px 60px rgba()`, `radial-gradient(circle at 30% 30%, ...)`; SVG `feSpecularLighting`; Fusion Bump plus Soft Glow (untested).
- Check: verified [Inner Shadow, Bevel, Inner Glow panel values and finished sphere; bevel panel at 8:58].

### Form shadow clipped to the body
- Makes: a drawn shadow shape clipped to the body with a lit rim at the clipped edge and slow drift.
- AE: Pen a loose shadow on the bottom-right, overextending past the edge, named "Body - Shadow" above the body. Stack top to bottom: Wave Warp (Sine, Height 5, Width 80, Direction 60, Speed 0.3, Pinning None), Set Matte (body layer, Alpha Channel, Stretch Matte to Fit, Premultiply), Simple Choker (Choke Matte 20, after Set Matte so the matted edge rounds off while the open edge stays sharp for rim light). Parent the shadow to a light-source null in a controller rig so moving the light lights different parts.
- Principle: clip the shadow to the body alpha, then erode so a thin band of the lit body shows; animate the warp, not the shape.
- Free: SVG shadow `<path>` inside a `clip-path` or `<mask>` of the body with `feMorphology erode` and `feTurbulence` drift; Blender Alpha Over with a body-masked shape and Dilate/Erode; Fusion Merge Operator In then Erode/Dilate (untested).
- Check: verified [Set Matte frame, Wave Warp values and Choke 20, rig comp].

### Stacked drop shadows (paper, text, global light)
- Makes: believable raised paper, layered soft text shadows, and shadows whose direction is one control.
- AE (paper): Drop Shadow 1: 30%, Distance 3, Softness 10; 2: 15%, Distance 6, Softness 25; 3: 10%, Distance 10, Softness 50; Direction 125 to 135; Bevel Alpha above: Edge Thickness 1, Light Intensity 0.20, Light Angle `effect("Drop Shadow")("Direction")+180`. Pickwhip the other Directions to the top shadow. Select all, Edit > Copy with Relative Property Links, paste onto the others so one layer drives the look.
- AE (natural, four shadows, direction 0): 30% distance 2 softness 4; 30% 10 50; 25% 40 140; 20% 80 300. A Slider Control on a "Controller" adjustment layer drives Direction through a pickwhip; keyframe 0 to `360*4` for loops.
- AE (text): Drop Shadow (50%, Direction 135, Distance 5, Softness 0), duplicate and keep raising Distance and Softness; tint the shadow towards the background (a cool dark blue); Bevel Alpha Edge Thickness 1 (never above 2; at 9 it looks like WordArt) Light Angle -30, Intensity 0.40. Paid stand-in: Shadow Studio 2 (Angle 128, Distance 250, Softness 250, Opacity Start 20 End 50, Samples 32).
- Principle: a good shadow is many shadows with growing distance and blur (a falloff), slightly tinted, with a faint edge light; link values so one layer controls all.
- Free: CSS `filter: drop-shadow(0 3px 10px rgba(0,0,0,.3)) drop-shadow(0 6px 25px rgba(0,0,0,.15)) drop-shadow(0 10px 50px rgba(0,0,0,.1))` with x/y from `cos`/`sin` of one `--angle` variable; stacked `text-shadow`; Remotion computes the four offsets from one interpolated angle; Blender area light on a shadow catcher rotated by one driver; Fusion chained Drop Shadow nodes with a linked angle (untested).
- Pitfall: three or four layers is enough; render time rises fast; Bevel Alpha above about 1 px looks bad.
- Check: verified [three-shadow frames with Direction 135 and 125, relative links menu, four-shadow stack, text drop shadow stack and Bevel values].

### Reactive shadows from a light position
- Makes: soft long shadows streaking away from a moving light (also light leaking through windows).
- AE: shape layer: Fill (very dark red), CC Radial Fast Blur (Amount 86 to 94, Zoom Brightest), CC Composite (Composite Original In front, RGB Only on). Alt-click the blur Center stopwatch and pickwhip the Position property (not the layer) of a LIGHT circle. Reuse via Edit > Copy with Property Links. For a gritty edge add Noise Alpha (Amount about 75, Original Alpha Edges).
- Principle: a radial zoom blur on Brightest keeps only the dark smear; compositing the shape back restores it, so it reads as a cast shadow. Strength is Amount.
- Free: Fusion Directional or Radial blur with the centre linked to the light (untested); real shadows in Blender with a Point light and shadow-only geometry (3D route); web canvas stepping N scaled, offset, low-alpha copies along the light-to-object vector (long shadow), or SVG `feGaussianBlur` with `feOffset` from pointer position.
- Pitfall: needs a dark fill; 2D only, no real depth.
- Check: verified [Radial Fast Blur Center and Amount frames, light pickwhip, Fill plus CC Composite]; Noise Alpha step heard.

### Contact shadow and reflections by duplicate layer
- Makes: a ground shadow fading with distance, a passing shadow, a bottom reflected light, and a plate reflection.
- AE (contact): duplicate the character, 3D layer lying flat, effects removed, Fill dark brown, Rectangle mask Feather about 480 to 500, Gaussian Blur 100 to 200 with Repeat Edge Pixels off, opacity 50%, below the character.
- AE (shading layer): duplicate again "Shading", keep Gaussian Blur 3 and Fill (shadow colour). Masks: "Passing Shadow" (Add, Feather 1000, Mask Opacity 50%), "Bottom Shading" (Add, Feather 800), "Bottom Reflected Light" (Subtract, Feather 100, Opacity 36%). Key the Passing Shadow path, copy the key pair per passing shadow, park the mask off-screen between passes. Simple Choker (Choke Matte 0.80) on the main layer removes a light rim from double soft edges.
- AE (reflection): duplicate, Layer > Transform > Flip Vertical, Overlay, rectangle mask Feather 1000, opacity 50%, Gaussian Blur about 50, noise removed.
- Principle: a shadow on an object is the absence of light so it never darkens twice; reflected light lifts the underside but stays below plate brightness; a shadow is soft because the scene light is bounced.
- Free: Blender Cycles shadow catcher or dark flipped blurred copy; Flip node plus Blur plus Mix Overlay plus gradient mask; web CSS `filter: blur() brightness(0)` on a flipped clone with a `mask-image` linear gradient, `-webkit-box-reflect`; Fusion duplicate branch with gradient matte (untested).
- Check: verified [shadow layer feather 478, opacity 50%, mask feather values, reflection Overlay 50%].

### Reflected light and fake sphere reflection (Set Matte plus blur)
- Makes: environment reflection or neighbour bounce light on a circle.
- AE: duplicate the neighbouring layer ("Triangle Pink Reflection", keeps its Gradient Ramp), Set Matte (Take Matte From Layer = the circle, Alpha Channel, Stretch Matte to Fit, Composite Matte with Original, Premultiply on), Gaussian Blur 87 to 150, then a second Set Matte copy below the blur to clip it to the circle. Realistic stack: Set Matte, Gaussian Blur, Set Matte 2. Stylised: blur above Set Matte. Move the neighbour closer so light grows with proximity. Optional Screen or Add blend.
- Principle: blurred, edge-faded copies of nearby colours fake wrapped environment reflection; order matters (matte then blur gives softer edges with less original colour at the rim).
- Free: Blender real sphere with environment, or compositor Blur plus Mix mask; Fusion Blur on a copy then Multiply with the object matte (untested); CSS `backdrop-filter: blur()` with `mask-image: radial-gradient`.
- Check: verified [Set Matte, Gaussian Blur 87.1 and 150, Set Matte 2 stack frames].
