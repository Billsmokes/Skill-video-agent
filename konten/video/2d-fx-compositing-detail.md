# 2D FX detail: putting graphics into footage

Full recipes for §7 of the main `2d-fx-type-and-compositing.md` reference (creator-generalist), which defines `verified`/`heard`/`untested`. Open before compositing graphics into a shot.

## 7. Putting graphics into footage

### Track the camera and place graphics in the shot
- AE: select the footage, Effect > Perspective > 3D Camera Tracker (or Tracker panel > Track Camera; Detailed Analysis optional, about 30 s for 6 s); frame settings Shot Type Fixed Angle of View, Show Track Points 3D Solved. Create Camera, make the graphic 3D, drag Z (Shift = 10x). Or right-click a track point > Create Text and Camera. Works for simple camera moves only.
- Principle: solve a camera from parallax, then place 3D layers in that space.
- Free: Blender Movie Clip Editor: Detect Features, Track, Solve Camera Motion, Set Scene Tracking, then place objects (confident). Fusion Camera Tracker is Studio-only; free Resolve has the Planar Tracker. Mocha AE ships with AE.
- Check: verified [tracker panel and 3D Tracker Camera view]; match grain afterward (next entry).

### Match the plate (tint, blur, noise, grade)
- AE: Tint (Map Black To a dark eyedropped from the plate, Map White To the sky white), Gaussian Blur 6 keyed to 10 as the graphic recedes, Noise 10% (color noise on, Clip Result Values on); final adjustment layer "Grade": Hue/Saturation (saturation 23) and Curves on the Blue channel.
- Principle: matching blacks, whites, blur and grain makes the graphic belong; the solve places it.
- Free: Blender compositor Color Balance, Blur, Noise; Fusion Color Corrector, Blur, FilmGrain; web SVG `feTurbulence` grain, CSS `filter: blur()`.
- Check: verified [Tint, Gaussian plus Noise stack, Grade values].

### Reflections: water pool, tracked graphic and sphere
- AE pool: Pool = rectangle with a Linear Gradient fill (Alt on the Fill label cycles fill type); duplicate the background, Fill with an eyedropped colour, bottom corners masked, feather 600. Pre-comp text as "Object", duplicate, Layer > Transform > Flip Vertical, mask the top with feather 286, mode Screen. Turbulent Displace twice: horizontal Amount 500, Size 3; vertical Amount 25, Size 20; animate Evolution and Offset; or Wave Warp Direction 0 for a stylised ripple. Limit to a pond: a pond layer above set as Alpha Matte. Nudge the reflection down for a gap. Tracked graphic: flipped copy slid under the waterline, rectangle mask with feather, Gaussian Blur vertical 50, Turbulent Displace Amount about 470, Size about 5. Spill: duplicate, Fill rich green, inverted beam mask, Mask Feather 307. Sphere environment reflection: a matted copy of the plate under the graphic's alpha, rotated 180, Gaussian Blur 15, Bulge (Horizontal Radius 102, Vertical Radius 101, Height 1 to 4, heard), keyframed several times, Screen.
- Principle: reflection is flip, fade, ripple (horizontal squash with a big amount, tiny size); a spherical reflection is a blurred, bulged copy of the scene inside the object's alpha.
- Free: CSS `-webkit-box-reflect: below 0 linear-gradient(transparent, rgba(255,255,255,.4))`; SVG `feTurbulence baseFrequency="0.02 0.3"` into `feDisplacementMap scale="30"`; Blender Principled glossy material with the plate as environment gives it for free; compositor Flip plus Displace (X only); Fusion Transform Flip Y plus Displace (untested).
- Pitfall: the bulge centre is not tracked, so it drifts; key centre and radius about five times.
- Check: verified [Fill and mask, both displace dialogs, Mask Feather 286, Gaussian 15, blend mode Screen]; Bulge Height 4 heard.

### Multiply art onto a wall
- AE: art layer Multiply, base aligned to the subject; Corner Pin for angled walls. Mask out windows and floor: solid with pen masks set to Subtract (M), art's Track Matte = Alpha Matte of that layer. For a subject on a white wall, duplicate the wall on top, rough-mask the person (not the shadow), then Extract (drag the white point left past the histogram spike) or Color Key (tolerance 21). Colour match: opacity 85%.
- Principle: Multiply keeps only dark values, so art takes the wall's texture; a matte hides it where it must not sit.
- Free: CSS `mix-blend-mode: multiply`, `clip-path` or `mask-image`, `transform: matrix3d` for corner pin; Fusion Merge Multiply, Polygon mask, Luma Keyer, CornerPositioner; Blender Mix Multiply plus a Corner Pin node.
- Check: verified [Extract panel, 85% opacity, composite].

### Ink under the skin (tattoo)
- AE: comp: skin plate at the bottom, tattoo pre-comp above with Gaussian Blur 6 (a duplicate at 20), Curves on Blue lifting blue in shadows, Multiply. On top a skin copy (Screen) with Track Matte Alpha from the animated anchor art, its Curves steep so only highlights remain, black and white, Gaussian Blur 20 on the matte. Fresh ink: more contrast in the top Curves, less blur, a duplicate with Fill red, blur 25, opacity 70%, another at blur 150, opacity 30%. Swap the art inside pre-comps with Alt-drag.
- Principle: tint and soften ink so it sits below the surface, then show only the skin's highlights through the ink shape.
- Free: Blender Alpha Over of blurred line art, Mix Multiply, a second Mix Screen with a thresholded skin copy; Fusion Merge Multiply and Screen, Blur, Color Curves; CSS `mix-blend-mode: multiply` plus `mask-image`.
- Check: verified [Blur 20, Curves, red glow stack, finished frame].

### Growth matte title reveal (veins, ink, light)
- AE: vein texture (white on black) grown by the paid Autofill plug-in from an origin, Time Remapping with a speed ramp, a darker slightly delayed copy for a gradient; CC Toner Pentone (pale pink, red-brown, dark red, navy, black), Outer Glow and Drop Shadow. Logo: stacked vein comps under the text at Stencil Alpha, gaps filled with an ink reveal matte. Final adjustment layer: Quick Chromatic Aberration 3, CC Lens, Transform to hide warped edges, Camera Lens Blur (Hexagon, Radius animated to rack focus, Highlight Threshold 204, Repeat Edge Pixels on), Noise HLS Auto (Grain, Lightness 3%, Grain Size 0.50).
- Principle: a growth sim becomes a matte, one matte stack reveals text, one lens-artefact layer glues it.
- Free: Blender Geometry Nodes branching growth (untested); canvas space-colonisation branches with `destination-in` and text; chromatic aberration by offsetting R and B 1 to 3 px, grain 3%, barrel distortion.
- Check: verified [vein matte, Pentone colours, Stencil Alpha reveal, final stack].

### Cinematic title stack (crime documentary)
- AE (5 s): light gray solid; vignette = black solid with an ellipse mask, mode Subtract, Mask Feather 750; wide-tracked title; paper texture Screen with steep Curves, scale 85 to 100, a duplicate rotated 64 degrees from about 140 to just over 200 with Gaussian Blur 2; light leak Screen, opacity 100 at 1 s, 10 at 2 s, back up for the last second; fingerprints Screen with Time Stretch 400%; stock clips Inverted, desaturated, Multiply. Adjustment layer: Curves per channel (red up in shadows, blue down in highlights), Camera Lens Blur (Radius 5 to 2 over 1 to 3 s, Hexagon, Highlight Threshold 204, Repeat Edge Pixels on to avoid pale halos), Noise 6%.
- Principle: a few cheap Screen or Multiply overlays, one grade, then blur and grain, so type and stock feel like one shot; animate layers in opposite directions for depth.
- Free: Fusion Merge Screen and Multiply, Vignette, ColorCurves, LensBlur, FilmGrain; Blender Mix Screen and Multiply, Ellipse Mask plus Blur, RGB Curves, Bokeh Blur, Noise; web `mix-blend-mode`, radial-gradient vignette, SVG grain.
- Pitfall: Camera Lens Blur renders slowly; light leaks and stock footage are not shipped.
- Check: verified [vignette 750, Curves, layer stack, Lens Blur].

### Gradient map (CC Toner) to recolour everything
- AE: keep the comp grayscale and colour on one top adjustment layer. CC Toner (Pentone: Highlights, Brights, Midtones, Darktones, Shadows), then Hue/Saturation and Curves. In a pre-comp, give shapes exact fills of 100%, 75%, 50%, 25% and 0% white, then apply CC Toner per instance so each gets its own palette while the animation stays editable. Tint or Tritone give less control.
- Principle: separate value from colour, so the palette is one swap.
- Free: Blender Color Ramp (5 constant stops) on luminance; Fusion Color Curves or a Gradient map (untested); SVG `feComponentTransfer type="table"` or `discrete`.
- Check: verified [CC Toner Pentone panel, grey fills]; per-instance setup panel not captured.

### Small effects and shadow tricks
- AE: Radial Wipe (pie charts; Wipe Center = circle centre); CC Sphere; Mesh Warp; CC Power Pin (corner-pin a video to a screen); Bezier Warp; CC Bend It after Grow Bounds; Mirror; Transform effect (second scale and position without a null); Simple Choker (rounded corners, Fill after); Roughen Edges x2 (large and small); Timecode plus Time-Reverse for a countdown; CC Ball Action (Grid Spacing 0 or 1 gives an LCD look); Mosaic; Checkerboard (Width 16); CC RepeTile; Echo (Echo Time -0.033, Number of Echoes 1, Decay 1.0, Add); CC Radial Fast Blur with CC Composite. Shadow: duplicate the pre-comp, Fill with the shadow colour, CC Slant to flatten, put behind.
- Free: Fusion Grid, Mirror, Tile; Blender Mix, Translate, Lens Distortion; SVG `feTile`; CSS `perspective` for corner pin.
- Check: verified for Ball Action, Mosaic, Checkerboard, Echo, Radial Fast Blur; the rest heard.

### EbSynth style change, face swap and tracker repair
- Makes: one painted keyframe propagated through a shot by motion.
- Steps: render the shot as a PNG sequence; paint a keyframe that matches one frame (largest face; Liquify-distorted keyframes give bad results); in EbSynth pick the Keyframes folder, Video folder and output, press Run All (about 30 min for 5 s of 1080p); more keyframes fix teeth, turned heads, pupils. Repair: new null; Window > Tracker > Track Motion with Position and Scale on two stable high-contrast points; apply to the null, parent the painted still to it; a second mask around eyes, nose and mouth set to Subtract, Mask Feather 30 px, lets the EbSynth blinks show through. Hide seams with Screen embers, a shake null with `wiggle(12,3)` (heard) and Scale 101%, and a warm Curves grade.
- Principle: use a still for stable parts and the propagated result for moving features. It transfers texture along motion, not a new look.
- Free: EbSynth is free; Fusion Planar Tracker plus Transform; Blender Movie Clip Editor, two markers (location and scale). Optical-flow warping in code is untested.
- Pitfall: cleanup needed, one painted frame took about an hour; the result "wouldn't hold up in a studio setting".
- Check: verified [tracker panel, Add/Subtract masks, shake layer]; the EbSynth window itself was not on a frame, so its steps are heard.

### Project hygiene (nest, parent, rasterize, prerender)
- AE: Pre-compose (Ctrl+Shift+C) for reuse and effects shared by all layers; Copy with Property Links; parent layers to one animated layer (Parent scale 95 to 100% over 1 s is a gentle push) or to a null and delete the null after; Continuously Rasterize on imported vectors; Viewer Lock (padlock above the Comp panel) lets you edit a nested comp while watching the parent; Tab shows the mini-flowchart of parent and child comps; prerender a heavy static background (for example a 4K Wave Warp ocean) and re-import it.
- Principle: nesting equals a component; effects and transforms apply once; cache what does not change.
- Free: Fusion Group or Macro; Blender node groups or Collection instances; Remotion components; Blender bake to image sequence or EXR; Fusion saved Loader of a rendered clip.
- Check: verified [pre-comp instances, Project panel folders, flowchart]; Viewer Lock heard.
