# Stylized shading detail — comic toon and pixel art

Eevee comic toon shader (cell shade, screen tone, hatch, outline, rim, glow, Grease Pencil ink) and pixel-art recipes. Blender 5.2 names; values from a video frame unless marked (heard).

## Comic toon shader: cell shade, screen tone, outline, rim light, glow (Eevee)

Checked in a headless 5.2.2 build (cell shade, screen tone, backface outline, rim, Bloom glow all rendered). Eevee only: Shader to RGB does
not work in Cycles. Rim and outline here ignore light colour.

- **Scene rig**: Sun light Strength 5, Angle 50 degrees (softens the terminator), Cast Shadow off (on, the lit side turns noisy).
  A camera is required (the dots follow it). World Strength 0 so shadows are true black; in the viewport Lighting popover untick Scene World
  and set 0 so the background stays readable. View Transform Standard, not AgX, or flat colours wash out. Principled base colour pure white.
- **Mask method** (every effect below): a grey mask drives the Factor of a Mix node (Data Type Color, Clamp Factor on); Factor 0 gives A, 1 gives
  B. A is the result so far, B is the effect colour. Chain: base, shadow, screen tone, outline, rim. Group each effect (Shift P frame, F2 name);
  keep Material Output outside groups. Node Wrangler: Ctrl+Shift+click a node previews it.
- **Cell shading**: Principled BSDF -> Shader to RGB -> Color Ramp (Constant; black stop 0, white stop about 0.45 to 0.56, frame showed 0.564) ->
  Factor of Mix (A shadow colour, B lit colour). B-Spline interpolation instead gives a soft ramp.
- **Screen tone (halftone dots)**: Camera Data View Vector -> Voronoi Texture (2D, F1, Euclidean; Detail, Roughness, Lacunarity, Randomness all 0)
  Distance -> Math Less Than, Value 1; Value 2 = Color Ramp output fed by Shader to RGB of a Glossy BSDF (Roughness 0.8 widens the highlight;
  ramp stops 0 and 0.9, Linear). Math result is the Factor of a Mix (B = dot colour). Dot size follows the ramp: lower is smaller.
  - Scale: the View Vector changes only about sensor/focal across the frame, so cells across the frame is about Scale x 0.42 at 85 mm. Use
    Scale 200 or more; the video's 5 is a first test value and gives a few blobs. Judge from the camera view.
  - Rotate or move the dots: Mapping node (Type Texture) after Camera Data, Z rotation and X/Y location.
- **Hatch shadow**: the same setup with a Wave Texture (all values 0 except Scale; Profile Sine changed to Triangle). Invert the ramp so the
  lines sit in the dark areas, and use it as the shadow mask.
- **Flat or one-small-shadow chibi shading**: flat = a Color node alone. Small shadow = Principled or Diffuse -> Shader to RGB -> Color Ramp
  -> Math Less Than (threshold 0.02, heard) -> Mix Factor (A main colour, B shadow). Rotate the light so only a thin crescent is dark. Make
  the shadow more saturated (pink on white), not just darker; with a texture in A use blend Multiply. Eyes are dark brown, not black, and the
  line colour must equal the eye colour.
- **Backface outline (geometry)**: object gets two material slots, outline last. Outline material: Settings > Surface > Backface Culling >
  Camera on, flat Color node. Solidify: Offset 1, Thickness 0.03 to 0.04 (outline width), Normals > Flip on, Materials > Material Offset 1.
  Link materials to other objects: select them, the source object last, Ctrl-L > Link Materials. Variable width: Solidify Thickness vertex
  group. Uniform and works on low poly, but doubles vertices and self-intersections show. Python names: `material.use_backface_culling`,
  `modifier.use_flip_normals`, `modifier.material_offset`.
  - Fresnel outline (cheap): Layer Weight Fresnel (Blend 0.5) or Facing (thicker) -> Color Ramp Constant -> Mix Factor. Fails on flat and low-poly surfaces.
- **Rim light**: outline mask = Layer Weight Fresnel (Blend 0.5) -> Math Greater Than (0.25; the threshold is the rim thickness). Light mask =
  Diffuse BSDF (white, Roughness 0; reuse the material's own BSDF for accuracy) -> Shader to RGB. Rim mask = Math Multiply (light x outline),
  optionally Greater Than 0.1 for a hard edge. Mix: Factor rim mask, A previous result, B rim colour. Works over any texture if the chain is
  turned into colour with Shader to RGB first.
  - Backface variant (unproved in the render): in the outline material multiply Normal by -1 (Vector Math Multiply, then BSDF Normal), because
    the flipped shell inverts the light; then Shader to RGB, Greater Than, Mix.
- **Glow**: Compositor Glare node between Render Layers and the output (5.x: a node group stored in `scene.compositing_node_group`; set
  `render.use_compositing`). Type Bloom, Size 0.9, Quality High, Strength 1, Threshold 1 (default Size gave no glow). Raise the rim colour
  Value above 1 (1.7 in the video, type it in the colour field). Sun Beams and Streaks are the other types.
  - Backdrop and night: Alpha Over for a solid background colour; Mix (Multiply) with a tint colour for a night variant.
- **Grease Pencil ink outline for a flat character**: Add > Grease Pencil > Blank, camera required. Modifier Line Art (Python id `LINEART`),
  Source Type Collection or Object, one modifier and one layer per part (Body, Face, Limbs; layer Use Lights off). Edge Types: Contour only (if
  artefacts, Silhouette); face detail drawn as loose edges: Loose on, Contour off. Thickness 0.03; Depth Offset 1 m stops clipping. Then Length
  (Absolute, negative Start and End so strokes stop short), Thickness with a custom curve (thin, thick, thin; ends not zero for limbs), and
  Simplify Iterations 2 for a hand-drawn wobble. Interior lines: a second layer with a white material and the Silhouette invert button. Manual
  lines: edge select, Ctrl-E > Mark Freestyle Edge, Edge Marks on. Reuse on a second character: duplicate the GP object, swap collections.
  Frame values: Line Radius 0.002 (interior pass), Crease Threshold 140, Uniform Thickness 0.030. Python ids: GREASE_PENCIL_LENGTH, _THICKNESS, _SIMPLIFY.

## Pixel art

- **Render small, then enlarge with nearest**: pixel art from a 3D model.
  - Steps: Eevee, Diffuse BSDF -> Shader to RGB -> Color Ramp (Constant, about 0.159) -> Brightness/Contrast (Bright -0.25,
    Contrast -0.5). Small hard area light (power about 500). Camera straight on. Output 64 x 64 (range 16 to 256), Film >
    Transparent on, Filter Size 0.01 px, PNG RGBA sequence. Enlarge: new file, import as Images as Planes, Image Color -> Emission,
    Interpolation Closest. Darken back limbs so the silhouette reads.
  - Principle: few flat colours, tiny resolution, no filter, nearest sampling.
  - Other tools: three.js render target with NearestFilter drawn as a quad; Godot SubViewport 64 x 64 with Nearest; Unity point filter.
  - Pitfall: Shader to RGB works in Eevee only; two-colour shading blobs together; big soft lights flicker.

- **Pixel Blender Kit (free add-on)**: pixel and isometric cameras, live pixel preview, outline, toon with dither.
  - Steps: Edit > Preferences > Add-ons > Install from disk; N-panel tab "Pixel Kit". Set up Render Settings (Eevee, Pixel Filter 0,
    sRGB), Pixel Camera or Isometric Camera (Orthographic, Create Camera), Set up Viewport Preview (Transform nodes with Nearest down
    and up), Outline (Line Thickness 2), materials Flat, Toon (Constant ramp, 3 stops near 0.333 and 0.66, dither from 128 px
    up), Image to Pixel, Flat UV palette.
  - Other tools: same downscale and upscale chain as above in any engine.

- **Pixel texture node: Voronoi quantised UVs and Snap posterise**: any texture becomes chunky pixels with a crushed palette.
  - Steps: Voronoi (3D, F1, Euclidean, Randomness 0, Scale 128) with the UV as Vector; its Position output is the image Vector.
    Posterise: Image Color -> Separate Color -> three Math Snap nodes -> Combine Color, one Math Add (0 + 0.05) feeds all
    three Increment inputs (below 0.1 looks best). Ctrl+G as "Pixelation" (Scale) and "Color Limiter".
  - Other tools: `floor(uv * res) / res` plus a colour quantise in a shader (untested).
  - Pitfall: needs clean UVs. Feed the Voronoi Vector from a UV Map node, and set the Image Texture to Interpolation Closest.
  - Checked in 5.2.2 by script (Snap increment 0.2 gave a clearly crushed palette, 0.05 as above is subtler): works as written.
