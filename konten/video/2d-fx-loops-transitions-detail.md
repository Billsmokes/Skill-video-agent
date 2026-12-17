# 2D FX detail: loops, kaleidoscopes and transitions

Full recipes for §3–5 of the main `2d-fx-type-and-compositing.md` reference (creator-generalist), which defines `verified`/`heard`/`untested`. Open before building a loop, kaleidoscope or transition.

## 3. Loops

### 3D grid tunnel loop from shape layers
- Makes: a spinning tunnel of squares, seamless.
- AE: Rectangle Path square with stroke and no fill, Size animated 0 to past the frame with an intense Graph Editor curve; duplicate, offset, layer marker (numpad *) on layer one at the spacing, trim with Alt+], shift-drag until layers snap to the marker; select all, Ctrl+D, Ctrl+Shift+] to the top, repeat; B and N set the loop work area (three seconds). Lines: pen line corner to corner, Repeater Copies 7, Rotation 45. Black square at centre. Null at centre, parent all, Rotation 90 over the loop. A simple grid with no loop is one Repeater on scale (strokes scale too).
- Principle: offset duplicates of one eased animation make seamless endless motion; the marker keeps spacing even.
- Free: Remotion `frame % period` with N rectangles offset in time; Blender Geometry Nodes instances with scale from `(frame + index) % period`; Fusion Duplicate or Replicate3D (untested).
- Pitfall: a spiral of filled segments breaks the loop; re-find the loop frames after changing rotation.
- Check: verified [Repeater 7 copies and rotation 45, Null master].

### Looped boil drawings and a posterized project
- Makes: a 3 to 4 drawing boil repeated for the whole comp, and one rhythm for all motion.
- AE: quick way: duplicate the four frames, Ctrl+Shift+] to top, drag into sequence. Tidy: shrink the work area, Trim Comp to Work Area, in the parent Time > Enable Time Remapping, keep a key on the frame before last, delete the last key, Alt-click the stopwatch and set `loopOut("cycle")`. Without deleting the last key it holds forever. Global: adjustment layer Effect > Time > Posterize Time 12 (24 fps) or 12.5 (25 fps), under the light texture and over everything else; Ctrl+K lowers the comp rate early for lighter renders. A hand-drawn intro finishes the same way: grit textures, boil, subtle shake (Transform Position 960.3, 540.5, Scale 101, Shutter Angle 0), comp at 12 fps.
- Principle: keyframed motion next to choppy art looks wrong; match twos or threes everywhere.
- Free: Remotion `frame % boilFrames`, `Math.floor(frame/2)*2`; CSS `steps(4)` sprites; ffmpeg `fps=12` then `fps=24`; Blender NLA strip repeat or F-curve Cycles modifier; Fusion Loop node.
- Check: verified [Time Remap expression, Posterize Time 6.0 and 12.5].

### Bricklayer repeat row warped into a cylinder
- Makes: rows of icons scrolling forever, bent like they wrap a drum.
- AE: one icon comp, a "Camera Row" comp, a "Camera Repeat" comp with 10 rows parented to one parent, spaced with Align distribute, every other row shifted half a cell. Key Position on the parent: a ruler marker at the left edge where one icon starts, final key where the next icon aligns, drag the last key back one frame so the loop point does not repeat. Make the comp far larger than the main comp. Adjustment layer "WARP": Bezier Warp, bend top and bottom handles into an arc.
- Principle: a seamless scroll is exactly one cell of travel; the arc fakes a cylinder cheaply.
- Free: Blender: real cylinder with a repeating texture offset by an F-curve Cycles modifier. Web: CSS `background-position` animation with `perspective` rotateX on a parent; Remotion `% cellWidth`. Fusion Tile plus Bender (untested).
- Check: verified [Camera Repeat comp, 10 rows, WARP layer, Position key].

### Infinite zoom (two nested copies, master null)
- Makes: a zoom that never ends, with an invisible loop point.
- AE: Illustrator art as a comp in a 1920x1920 comp. Null "Master Scale" at the zoom target, parent the art. Scale 100 to about 5900-6000% at about 2.5 s; work area to that point (N); Continuously Rasterize on; both keys > Keyframe Assistant > Exponential Scale. Duplicate the comp, clear its parent, go to the end of the work area and parent it back to Master Scale so it matches exactly; the lower copy is exactly one zoom cycle behind in time (layer marker at the work-area end slid to the start; 2 s offset, 2.5 s lead). Hide the pop-in with a reveal mask (feather 131 px) inside the art comp. Finish: grain in Dissolve mode, Turbulent Displace (Amount 30, Size 2), looping paper texture, Posterize Time 12, nest in a 1080 comp.
- Principle: two copies at a ratio equal to the zoom factor and exponential scale; the inner copy runs a full cycle behind.
- Free: Remotion/three.js: scale two stacked copies with `Math.exp`, show the second at `(t + cycle) % cycle`; Blender: camera dolly on an exponential curve through nested instances; Fusion Transform with an expression (untested).
- Pitfall: nested vector comps blur at 6000% unless Continuously Rasterize is on.
- Check: verified [Master Scale null, two keyframes, mask feather].

## 4. Kaleidoscopes and radiating shapes

### Radio Waves plus CC Kaleida
- Makes: endless psychedelic loops from two effects and almost no keys.
- AE: solid (1920x1920, 24 fps, 10 s). Effect > Generate > Radio Waves: Wave Type Polygon (Sides 9, tick Star, tune Star Depth and Curve Size) or Mask (radiates a drawn shape). Wave Motion: Frequency 1.6, Expansion 5, Spin 3, Lifespan 10 s. Stroke: Profile Square, Fade-in 6.2, Fade-out 5, different Start and End Width for a taper. Drag the layer start left so shapes fill the frame at time 0. Key Spin -3 to 3, Star Depth -0.2 to -0.51, Curve Size 0 to 1.0. "Parameters are set at": Birth (only new rings change) or Each Frame (all change; used here). Then Effect > Stylize > CC Kaleida: Size 20 at Mirroring Flower, Size 75 at Starlish, Center keyed with 3 keys. Stack two copies with different keys and colour; optional Ripple.
- Principle: a generator of expanding outlines plus a mirror fold gives complex motion from few parameters.
- Correction: the auto transcript says "CC Collider"; the effect on screen is CC Kaleida.
- Free: web shader: draw concentric polygons with time offset, then fold the angle `a = abs(mod(a, TAU/n) - TAU/(2n))`. Blender: Geometry Nodes spawning scaled rings, kaleidoscope by polar coordinates in the shader or compositor. Fusion: repeated Polygon/Ellipse with Transform feedback (untested).
- Pitfall: too many layers turn to noise; a seamless loop needs Lifespan = comp length.
- Check: verified [Radio Waves defaults, Kaleida Flower and Starlish with keys].

### Mosaic and Twirl pattern (noise into blocks, five-colour toner)
- Makes: a warping coloured pixel pattern from one solid, a background.
- AE (order: Fractal Noise, Mosaic, CC Toner, Twirl, on a 3840x2160 solid): Fractal Noise Contrast 150, Scale 300, Complexity 3, Evolution `time*400` (800 = twice as fast). Mosaic Horizontal Blocks 50, Vertical Blocks 8, Sharp Colors on. CC Toner Pentone with five colours eyedropped from a palette PNG, Blend w. Original 0%. Twirl Angle 50 to 250, Radius 38 (heard); duplicate the layer and delete Twirl on the lower copy to fill the peeled edge. Slow push-in with Scale 50 to 100%.
- Principle: noise sampled into blocks is a random cell pattern; toning maps grays to the palette; twirl bends it with one number. A looser variant: Fractal Noise, Mosaic 8x1, Sharp Colors, driven as a column selector (Loki shuffle, §6 in `2d-fx-kinetic-type-detail.md`).
- Free: web shader `floor(uv*vec2(50,8))`, noise, `palette[int(n*5)]`, polar rotation `angle = k*(1-r/radius)`. Blender: Noise (4D) into Pixelate or Math Floor quantise into a 5-stop constant Color Ramp; Twirl needs a vector Warp, untested. Fusion: FastNoise > Pixelate > gradient map > Vortex (untested).
- Check: verified [Contrast 150, Scale 300, Complexity 3, Evolution, Mosaic, Pentone]; Twirl values heard.

## 5. Transitions

### Fractal noise dissolve
- Makes: soft clouds that cut a hole in everything underneath.
- AE: black solid; Effect > Noise & Grain > Fractal Noise: Fractal Type Basic, Noise Type Soft Linear, Contrast 464 (about 500), Scale 155, Brightness animated from near white to about -1.7; blend mode Stencil Luma on the solid cuts through all layers below.
- Principle: an animated threshold (contrast plus brightness) turns smooth noise into an organic dissolve mask.
- Free: Fusion FastNoise plus an animated Threshold into a Merge mask; Blender Noise Texture plus Color Ramp (animate the stop) into Alpha Over; web SVG `feTurbulence` plus `feComponentTransfer` threshold as a mask.
- Check: verified [Contrast 464, Soft Linear, solid name].

### Shape-matte wipes: silhouette, spiral and soft feathered mask
- Makes: the next shot revealed through a moving shape.
- AE: Silhouette: duplicate a spinning character pre-comp over the next comp, scale 100% to about 20%, set the next comp's Track Matte to Alpha Matte of it, black background so values contrast; split the layer and remove the matte at the start so no holes show; Liquify (Effect > Distort) pushing the shape the way the next shot enters, applied only on the last two frames (slow render); slide-in by a few position keys; a feathered mask path wipes top to bottom. Spiral: footage under a growing spiral layer (stroke width 252.7, tapers 0.2) with Alpha Matte; the footage must start under the spiral before it grows. Soft wipe: ellipse mask, Mask Feather 100 px, Mask Path keyed 7 times left to right and back, trimmed with Alt+[ and Alt+]. Mask-path reveals use Easy Ease on two keys at 12 frames.
- Principle: tie transition direction to the next shot's motion; limit expensive effects to the frames that need them. A match cut tied to motion is the one tasteful default ("a cut is fine in any context").
- Free: web CSS `mask-image` with animated `mask-size` or `mask-position`, SVG `<mask>` with an animated spiral path; Blender compositor Set Alpha or Alpha Over; Fusion Merge with the shape as mask (untested). A glow Threshold animated over time as a light wipe was only suggested, not built (heard).
- Check: verified [Baby Spin scale keys and Alpha matte, spiral values, Mask Feather 100]; match-cut and glow idea heard.

### Cyberpunk glitch transition (block noise displacement)
- Makes: text or any layer glitches out, cuts, glitches back in as coloured LED pixels.
- AE: pre-comp "Text". Solid with Fractal Noise, pre-composed as "Fractal Noise Comp": Noise Type Block, Contrast 400, Uniform Scaling off, Scale Width 600, Height 50, Complexity 6, Evolution `time*500`. On the text: Displacement Map (layer = Fractal Noise Comp, hidden; Red horizontal, Green vertical, Center Map, Expand Output on); key Max Horizontal 0 at about 1 s up to 500 at the start (a spike to about 200 before the end), vertical only 0 to 35 and back; layer markers (numpad *) on the cuts with about 150 horizontal keyed there to hide the change. CC Ball Action (Ball Size about 55, Grid Spacing 0, the default is 5) for LED pixels, Posterize Time 12, Glow (threshold 20%, Radius 3, Intensity 0.5, heard) plus three duplicates at larger radii (12, ...) and lower intensity (0.3, ...). Constant life: the noise comp at 50% opacity inside the text comp with Preserve Underlying Transparency. Glitch in from nothing: Simple Choker, Choke Matte high to 0 over 1 s. Colour: Colorama on top of the stack (above the glows, or colours go wrong), Input Phase Get Phase From = Fractal Noise Comp, Add Mode Wrap, cycle palette. Variants: Gaussian Blur 15 on the noise for curvy analogue glitches; Noise 10% for granular ones; VHS overlay screened.
- Principle: one chaotic grayscale field drives displacement and colour; keying its maximum is the only authored curve (big, settle, kick).
- Free: SVG `feTurbulence` (`baseFrequency="0.001 0.1"`) into `feDisplacementMap` with an animated `scale`; LED grid with a radial-gradient mask at `background-size: 4px 4px`; canvas sliced bands offset in x. Blender compositor: stretched Noise or Checker texture into Displace, stacked Glare nodes, Color Ramp. Fusion: FastNoise (Block) into Displace, stacked Glow (node settings untested).
- Pitfall: keep vertical displacement small.
- Check: verified [Block noise values, Displacement Map settings, effect stack, Colorama Get Phase]; Glow values and Grid Spacing 0 heard.

### Luminance-slice glitch (Extract, Difference, Colorama)
- Makes: a thin band of footage, selected by brightness, sliding through the tonal range and recoloured.
- AE: pre-comp the footage, duplicate; top copy gets Extract (Channel Luminance; the histogram bar between Black and White Point is the slice shown), Black and White Point both keyed 0 to 250 over about 4 s with offset keys, Easy Ease; then Invert, Hue/Saturation (Master Hue +180, Saturation 71), Colorama preset Horizon, blend mode Difference. A second copy offset in time and scaled 100 to 200% adds a ghost; try Exclusion, Subtract, Divide too.
- Principle: a moving luminance slice, inverted, recoloured and difference-blended against the original.
- Free: Blender compositor: Greater Than and Less Than on a Separate Color Value for the slice, Hue Saturation Value, Mix (Difference). Fusion: Luma Keyer, Color Gradient, Merge Difference (untested). Web: canvas luma threshold, `mix-blend-mode: difference`.
- Check: verified [Extract 93 to 166, Hue 180, Sat 71, Colorama Horizon, three-layer stack].

### Noise-mapped lens blur (patchy defocus)
- Makes: patchy defocus so a glitch or title looks shot in camera.
- AE: adjustment layer: Gaussian Blur 5 (Repeat Edge Pixels on), Noise 10% (color noise on), optional Tint, then Camera Lens Blur: Blur Radius 5 to 10, Iris Shape Hexagon, Blur Map Layer = a hidden solid with Fractal Noise (Basic, Soft Linear, Complexity 2, Contrast 100 to 150, Scale 400, Evolution `time*100`), Channel Luminance, Center Map, Repeat Edge Pixels on. White = blurred, black = sharp.
- Principle: a grayscale map decides where blur is strong.
- Free: Blender Defocus or Bokeh Blur with a Z input from a Noise Texture; web layered CSS `filter: blur` with an animated noise `mask-image`; Fusion Lens Blur or Variable Blur with a noise map (untested).
- Pitfall: very slow in AE; keep noise complexity low.
- Check: verified [blur map settings, Camera Lens Blur settings].
