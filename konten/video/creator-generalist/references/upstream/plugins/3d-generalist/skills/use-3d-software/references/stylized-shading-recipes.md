# Stylized shading, looks, hair and line art

Blender 5.2 names; values from a video frame unless marked (heard). Complements `shading-and-textures.md`,
`geometry-nodes.md`, `modeling.md`. Full node-by-node recipes are in the detail files at the end — open the matching
one before building that look.

Name changes that apply everywhere: Mix RGB is now Mix (Data Type Color); Principled BSDF v2 (4.0+) renamed Specular
to Specular IOR Level, Clearcoat to Coat, Transmission to Transmission Weight, Subsurface to Subsurface Weight, and
made Sheen and Specular Tint colours; Hair Info is now Curves Info; Musgrave is now Noise Texture (4.1+); Eevee Bloom
and Screen Space Reflections checkboxes are gone (Eevee Next, 4.2+: Raytracing panel, Glare node in the Compositor);
Eevee Blend Mode is now Material Settings > Render Method (Dithered or Blended); Grease Pencil is v3 since 4.3.

Engine limits: Shader to RGB is Eevee only; Bevel, Pointiness, the thickness AO/Raycast recipe and Is Shadow Ray
are Cycles (the AO node differs in Eevee Next — bake or use Cycles; Raycast also has an Eevee x-ray use below).
Eevee alpha needs Render Method Blended (Dithered for glass), Raytracing for transmission. Preview a node with
Ctrl+Shift+click.

## Clay and plastic

- **Fingerprints**: one grey fingerprint map (Non-Color, Mapping Scale 1.5 on X/Y/Z, all equal or it stretches)
  drives both gloss and height — Color Ramp to Roughness (move the black stop right until less wet), same ramp
  through Invert Color to Bump (Strength 0.5) to Normal. Burnt-orange Base Color, Specular IOR Level 0.5. Forget
  Non-Color and it gamma-shifts; forget Invert and prints stick out.
- **Clay to plastic toy**: Bump Strength 0, adjust Roughness, keep colours vibrant; optional Noise (3D, Scale 5)
  bump tooth. Plastic variant: Specular IOR Level 1.0, Noise (Scale 250, Detail 16) to Normal Map Strength 0.1 —
  above about 0.1 ruins the toy look.
- **Hand-made silhouette**: Subdivision (Viewport/Render 2) then Displace, Clouds/Improved Perlin Strength 0.05 for
  clay, Voronoi about 0.045 (heard) for painterly, Midlevel 0.5, Local, Normal. Lower on complex models.
- **Eevee clay preview**: samples Render 64 / Viewport 16, ambient occlusion on; old Bloom/SSR is now Raytracing
  plus a Compositor Glare (Bloom) node.
- **Stop-motion boil**: key Mapping Rotation Z or Location every few frames, Constant interpolation, Cycles
  modifier; or `#floor(frame/8)` in a Seed/offset field; free Stop-Mo panel does stepped timing. Miniature camera:
  Depth of Field on, F-Stop about 0.5, Focal Length 250 mm.

## Painterly and brush looks

- **Faceted normals**: Texture Coordinate Normal into Voronoi (3D, F1, Scale 4), Voronoi Position into Normal Map
  (Strength 1) or straight into Normal; mix a little Object-coordinate Noise into the Voronoi input (Mix Factor
  0.15, Clamp) so edges wobble like paint and stick to an animated object. Roughness 0.15.
- **Brush strokes**: brush normal/diffuse images Box-projected (Blend 1.0, Non-Color for the normal) — Flat
  projection swirls, Box seams unless Blend is up; blend stroke normal with facet normal (Linear Light 0.15, then
  0.3 with Voronoi position); Voronoi ramp mixes warm orange/dark purple to Base Color, second ramp to Roughness.
- **Broken outline shell**: Solidify (Simple, Thickness 0.015 m, Offset -1, Flip Normals, Rim Fill, Material
  Offset 1) with an outline material that is Transparent for shadow rays and backfaces (Light Path Is Shadow Ray,
  Geometry Backfacing, two Mix Shader); Noise (Scale 10) ramp near 0.233 into Alpha breaks the line. Forget
  Material Offset and the shell uses the body material.
- **Compositor Paint Filter (5.2)**: not a built-in node — a downloadable node-group asset (no
  `CompositorNodePaintFilter`, cannot be added by bpy headless, sockets unverified). Built-in Kuwahara
  (`CompositorNodeKuwahara`: Image, Size, Type, Uniformity, Sharpness, Eccentricity, High Precision) is the plain
  stand-in. The 5.2 compositor is a node group (`scene.compositing_node_group`), no Composite node, end in Group
  Output. Defaults: Watercolor, Size 20, Simplification 4.0 (sweet spot; 50 loses form), Accidental Colors 0.2,
  Pooling 0.1, Sharpness 0.6–0.65, Edge Breakup 1. Flat colour swatches do not read as paint.
- **Stroke tracking/layers**: tick Depth and Position passes, plug Position in and tick Use Tracking (Depth alone
  gave poor results); paint Foreground/Background scenes separately and Alpha Over; an AOV (`ID_Eyes`, white)
  through Blur (about 30 px) masks sharp raw eyes over the painting; Seed `#floor(frame/8)` for handmade jitter.
  Passes/AOVs appear only after a fresh render.
- **Kuwahara in a material (5.x)**: Closure + Repeat zones sample a 5x5 neighbourhood, keep the lowest-variance
  quadrant's mean; a 45-degree pass averaged 50% removes blockiness. Needs 5.0+, image width/height typed by hand.
- **Painterly grass**: GN attributes `is_grass`/`hill_normal`; shader mixes ground/blade UVs by `is_grass`;
  `#frame/-15000` scrolls cloud shadows.

## Outlines and line art

- **Line Art modifier**: Grease Pencil v3 in 5.2 (re-check old menu names). Source Object/Collection/Scene,
  Target Layer Lines, black material; Edge Types Contour, Material Borders, Edge Marks, Intersections, Crease 140
  (30 draws few lines, 180 draws polygon edges); Thickness 25 heavy, 10 technical; Mark Freestyle Edge for manual
  lines; object In Front. Bake Line Art, then disable (not hide) the modifier. Light Contour needs a Light Object,
  Illumination Filtering and a shadow receiver; per-material Intersection Priority, higher wins. Lines smear in
  the viewport but are right in camera view.
- **Blueprint**: white Line Art (Crease 140), Emission blue (HSV 0.630, 0.964, 1.0) copied to World, Use Lights
  off, Wireframe grid plane.

## Comic toon shader: cell shade, screen tone, outline, rim light, glow (Eevee)

Checked in a headless 5.2.2 build (cell shade, screen tone, backface outline, rim, Bloom glow all rendered).
Eevee only; rim and outline here ignore light colour.

- **Scene rig**: Sun Strength 5, Angle 50 degrees, Cast Shadow off (on, the lit side turns noisy); camera required
  (dots follow it); World Strength 0; View Transform Standard, not AgX; Principled base colour pure white.
- **Mask method** (every effect): grey mask drives Factor of a Mix (Color, Clamp Factor); A is the result so far,
  B the effect colour. Chain: base, shadow, screen tone, outline, rim. Frame/name each group; Material Output
  stays outside groups.
- **Cell shade**: Principled to Shader to RGB to Color Ramp (Constant; black 0, white about 0.45–0.56) to Mix
  Factor (A shadow, B lit). B-Spline ramp gives a soft terminator instead.
- **Screen tone**: Camera Data View Vector to Voronoi (2D, F1, all detail values 0) Distance to Math Less Than;
  threshold from a ramp fed by Shader to RGB of a Glossy BSDF (Roughness 0.8). Cells across frame is about
  Scale x 0.42 at 85 mm — use Scale 200 or more (the video's 5 gives blobs); judge from camera view. Mapping
  (Type Texture) rotates/moves dots. **Hatch** is the same with Wave Texture (Triangle profile), ramp inverted so
  lines sit in the dark.
- **Flat / chibi**: flat is a Color node alone; one small shadow is Diffuse/Principled to Shader to RGB to Ramp
  to Less Than (0.02, heard) to Mix, light rotated for a thin crescent. Shadow more saturated, not just darker;
  eyes dark brown, not black, and line colour equals eye colour.
- **Backface outline**: two material slots, outline last, Backface Culling Camera on, flat Color; Solidify
  Offset 1, Thickness 0.03–0.04, Flip Normals, Material Offset 1; Ctrl-L Link Materials to reuse; vertex group
  for variable width. Uniform on low poly but doubles vertices. Cheap Fresnel outline (Layer Weight Blend 0.5 or
  Facing to Constant ramp) fails on flat/low-poly surfaces.
- **Rim light**: outline mask Layer Weight Fresnel (Blend 0.5) to Greater Than 0.25, times light mask (Diffuse
  white Roughness 0 to Shader to RGB), Mix rim colour over the chain.
- **Glow**: Compositor Glare, Type Bloom, Size 0.9, Quality High, Strength 1, Threshold 1 (default Size gave no
  glow); rim colour Value above 1 (1.7). Alpha Over for backdrop, Multiply tint for night.
- **Grease Pencil ink outline**: Line Art modifier (`LINEART`), one modifier/layer per part, Use Lights off,
  Contour only (Silhouette if artefacts; Loose for face detail), Thickness 0.03, Depth Offset 1 m, then Length
  (Absolute, negative ends), Thickness curve thin-thick-thin (ends not zero for limbs), Simplify Iterations 2.
  Interior lines: white layer with Silhouette invert. Duplicate the GP object and swap collections to reuse.

## Pixel art

- **Render small**: Eevee Diffuse to Shader to RGB to Constant ramp (about 0.159) to Brightness/Contrast
  (-0.25/-0.5), small hard area light (about 500), straight-on camera, 64x64 (16–256), Film Transparent, Filter
  Size 0.01 px, PNG RGBA; enlarge with Images as Planes, Emission, Interpolation Closest. Darken back limbs.
  Two-colour shading blobs together; big soft lights flicker.
- **Pixel Blender Kit** (free): pixel/isometric cameras, Nearest preview, outline 2, Flat/Toon materials
  (ramp 0.333/0.66, dither from 128 px), Flat UV palette.
- **Pixel texture node** (checked 5.2.2): Voronoi (3D, F1, Randomness 0, Scale 128) on UVs, Position output as
  the image Vector; posterise with Separate Color, three Math Snap (Increment 0.05, below 0.1 best), Combine
  Color. Needs clean UVs, UV Map node, Interpolation Closest.

## Wear, grime and mapping

- **Grime mask**: Dirty Vertex Colors (Blur 1.0, Iterations 10, Highlight Angle 90, Dirt Angle 0, Normalize on;
  run twice) renamed "Grime", multiplied with an Ambient Occlusion ramp, drives Mix Shader between clean and a
  duller, rougher, no-bump duplicate. Needs dense mesh (65k verts in the video).
- **Edge/cavity masks**: Bevel (Samples 4, Radius 0.05; stronger 0.25–0.75 heard) Normal dot Geometry Normal,
  ramp stops near 0.324/0.658; or Pointiness ramp 0/0.505; combine with AO (Screen), break up with grunge, ramp
  to Mix Shader Fac (painted/rusted, wood/dirt).
- **Positional gradient**: Gradient on Generated coordinates, Mapping Y rotation 90, B-Spline ramp to Roughness,
  Multiply grunge, Screen scratch layer, Bump 0.015 for dents.
- **Two materials by grunge**: Mix Shader A/B, grunge image (Non-Color) to Fac through a contrast ramp;
  Box-project grunge on UV-less meshes. Any greyscale map is a mask.
- **Box mapping**: Projection Box, Blend 0.25–0.5, Generated/Object coordinates — free tri-planar, poor for
  directional wood grain. Mosaic UV mapping (free) hides repetition.
- **Real displacement (Cycles)**: height to Displacement (Midlevel 0.5, Scale 0.05–0.1; default 1 explodes) to
  Material Output; Material Settings Displacement must be Displacement and Bump (default Bump Only is why nothing
  happens); Adaptive Subdivision Dicing Scale 2 for stylized; Subdivision above Bevel; viewport stays low-poly
  until Rendered view. Notes disagree on the old Experimental feature-set switch — check Render properties
  (unverified for 5.2).
- **Node Wrangler PBR**: select Principled, Ctrl+Shift+T, skip Opacity and the DirectX normal (use OpenGL);
  Base Color sRGB, all other maps Non-Color; AO is never imported — Mix Multiply it; one Value into Mapping
  Scale resizes all maps. Metal-roughness maps only.
- **Principled v2**: Multiscatter GGX; Subsurface Random Walk (Fixed Radius for thin curved parts, weight by
  mask); Metallic as a map; roughness noise matters most; Base Color without baked lighting; Coat for pottery/car
  paint, Sheen Weight on every fabric, Anisotropic for brushed metal, IOR 1.45 default, Normal Map strength near
  1; coat renders above emission; frosted glass uses Roughness; set IOR directly (helper group obsolete).

## Skin, wax and thickness

- **Thickness mask**: AO Inside + Only Local, inverted, Distance lowered until thick areas are black, to
  Subsurface Weight; or Raycast (5.1+) inward, Hit Distance Map Range 0–0.08 to 1–0, Random Walk Radius
  (1, 0.2, 0.1), Scale 0.05 m. Tint Subsurface Radius orange-red. Breaks off real scale.
- **Raycast Eevee x-ray/glow**: Hit Distance to Emission/Transparent Mix (0.999, below 1) with Raytracing,
  Screen Trace, Render Method Blended; Hit Normal through Layer Weight for the glow falloff. Needs some
  transparency or ray data is invalid.
- **Fake SSS in Eevee**: duplicate material for ears/nose, Base Color through HSV (Hue 0.475, Value 1.25–2) mixed
  by Layer Weight (Blend about 0.7).
- **Painted skin**: 2048 image seeded with the skin colour (Ctrl+C swatch, Ctrl+V image), paint blush/freckles;
  shrink a UV island to about a quarter for bigger nose pores; image ramp (0.417/0.9) inverted as thin-skin mask
  or the whole head glows; overlapping UV islands seam.

## Glass and transparency

- **Believable glass**: model about 0.5 cm thickness (zero-thickness refracts wrongly), Transmission Weight 1,
  IOR 1.45–1.5, Multiscatter, grunge ramp into Roughness, scratch normal/bump, faint yellow tint, darker edges;
  Is Shadow Ray to Transparent brightens (Cycles).
- **Eevee bottle**: Render Method Dithered, Raytraced Transmission on, Layer Weight (Blend 0.1) Facing ramp
  (white stop 0.462, left stop raised to grey) into Alpha.
- **RGB split glass**: three Principled (red/green/blue, Transmission 1, IOR 1.45/+0.05/+0.1) through two Add
  Shader; Cycles only and noisy; Thin Film is the built-in alternative.
- **Thin Wall (5.2)**: one Principled checkbox for single-sided planes/glass/foliage/paper; remove Solidify,
  subsurface radius ignored so tint goes in Base Color, direction slider -1 to 1 picks the lit side; foliage
  26.3 s to just over 2 s. Not for thick glass; Eevee support untested.
- **Bubbles/tears**: Transmission 1, Noise (Scale 5000, Detail 2) Bump 0.05, ramp Roughness; flipped-normal
  sphere instanced by a hair particle system (Volume, Scale 0.15, Number 150) — shorten legacy particles first,
  4 m default length explodes the viewport.

## Fabric

Sheen Weight 1, Sheen Tint colour (old 0.5), fuzz on clothes only, close colours mixed, sculpted seams, stitches.
Cotton character: Z-gradient ramp (HSV Near) plus 4096 transparent painted face mixed by Alpha over the weave.

## Procedural effects and materials

- **Is Camera Ray**: Mix Shader — camera side the visible look (Emission 1), other side the scene light
  (Emission 50); also shadeless palette and toon water. Cycles; Eevee Next ray types unchecked.
- **Layer Weight rim/falloff**: Blend 0.5 Fresnel as rim, Facing into Emission Strength so glow fades at edges;
  feather with ramp stop 0.14 and HSV Value 5.
- **Energy trail**: Bezier Bevel Depth 0.16, Noise (Scale 7.3) ramp to Alpha, `#frame`/200 scrolls Mapping,
  gradient tip fade multiplied in, green/cyan ramp to Base Color and Emission, Alt+S taper; Render Method
  Blended + Glare. If noise stops following the curve, Match Texture Space.
- **Toon water**: two Voronoi Distance To Edge (Scale 5) with Noise into Randomness, Constant ramps (30e3ca,
  2ad3c9, foam), Mix Screen, one Value scaling all, keyed 0.75–1.25 to animate; far foam busy — lower Voronoi
  scale, raise noise scale.
- **Hologram/light rays**: blue Emission about 25, Wave Bands Phase Offset `#frame/2` Constant ramp scan bands,
  Layer Weight Facing to Alpha (see-through centre), sweeping gradient beam; rays are a Volume Emission cylinder
  with 2D noise on Object coordinates.
- **Speed lines**: Noise (Scale 15, Detail 15) stretched by Mapping (X 0.05, Y 5) to Constant ramp; key Location
  X 0 to 1 over 10 frames, Linear Extrapolation for endless motion.
- **Fake caustics (Eevee)**: empty's Object coordinates drive Noise + Voronoi Edge ramps, Mix Add over colour;
  move the empty to animate.
- **Clay flame**: Quad Sphere pulled up, Displace Clouds (Object coordinates, empty, Strength 0.3, smoothed "Fire"
  vertex group), empty Z `#frame/5`.
- **Rock/wood/coffee/leaf/ground**: masks from two AO nodes, Voronoi divots and Wave strata (rock); one painted
  image driving Base Color plus roughness/bump/displacement ramps in a "Wood" group (coarse Dicing Scale 2);
  one image to colour/roughness/bump (coffee, leaf); two PBR sets mixed by a mask (ground splat). AO masks need
  Cycles or a bake.
- **Dynamic palette**: custom properties (Float Array, Length 3, Linear Color) driving RGB nodes by Copy/Paste
  Driver per channel; save the palette object as an asset. **Per-brick colour**: Random Per Island to Constant
  ramp. **Gaussian splat (5.3 beta, not 5.2)**: swap Emission `radiance` for Principled; baked lighting stays.

## Texture painting

Painterly brush: duplicate Paint Hard, last Falloff preset, grunge Texture Mask, Strength 1, Radius about 23 px.
Sticker/logo: second UV map ("sticker", Project From View) read by a UV Map node, main UVs untouched. Painted
details: image through HSV to tint without repainting; soot sprite charcoal (not pure black), off-yellow eyes,
Roughness 0.75, Specular IOR Level 0.15, hard-edge brush; cartoon eyes as filled extruded pills just in front of
the face (a circle is invisible until filled; avoid z-fighting).

## Hair and fur

- **Quick Fur stack** (Curves hair): Set Hair Curve Profile (Radius 0.001, Shape 0.5), Interpolate Hair Curves
  (UV map needed, Guides 4, Poisson Disk, Density 100000 or lower), Trim, Noise, Curl, Clump, Frizz, Surface
  Deform, Rotate. Density from vertex groups; armature/shape keys above Surface Deform, which sits near the end;
  not dynamic. Confirm asset names in 5.2.
- **Needle felt**: clean packed UVs, Quick Fur with stronger Curl (Factor 1, Radius 0.28) and Noise/Frizz about
  0.05, plus tiny particle fuzz (B-Spline, Brownian 0.05–0.2). Density is the real cost — keep viewport low.
- **Fabric fuzz**: vertex group Cloth, particle Hair Number 1000, Length 0.1 (default 4 m — shorten first),
  Children Simple 25, Principled Hair BSDF lighter colour (Cycles only). Count times children explodes.
- **Stylized curve hair**: Empty Hair sculpted, Surface Deform, Set Curve Radius by Spline Parameter ramp
  (teardrop), Curve to Mesh (Fill Caps, Circle resolution 5), Shade Smooth off for the blocky anime look.
- **Feather/fur balls**: scattered cards (Density 150) with normals sampled from a smooth proxy (Sample Nearest
  Surface to Set Mesh Normal Free) so they shade as one shape; Eevee Fast GI off or 1 ray.
- **Per-strand colour**: Curves Info Random to Constant ramp (3–4 stops), Intercept ramp for darker roots;
  bake Diffuse Color only (Direct/Indirect off) or lighting is baked in.
- **Legacy particle hair**: icosphere mass, Length 0.25, Number 1000, Children Display 10 / Render 100, Kink Curl;
  combing locks settings — rebuild with Curves hair if possible. **Dynamics**: bake with Start -50, first keys
  pasted before the start for an approximate loop; Delete bakes before changes.

## Add-ons

Pixel Blender Kit (free, Superhive), Stop-Mo panel (free), Node Wrangler (bundled extension).
Crafty Asset Pack (free sample, full paid), Scattershot (paid; Box mapping/Mosaic UV are free alternatives),
Mowgli toolbox (array free, fields/falloffs paid), Substance 3D add-on (.sbsar, free add-on, 5.2 status unchecked),
Ucupaint paint layers (check Extensions).

## Detail Files

Full recipes. Open with `muse.read` before building that look:
`~/workspace/custom-skills/video/stylized-shading-clay-painterly-detail.md` — clay, painterly, Paint Filter/
Kuwahara, grass, Line Art, blueprint.
`~/workspace/custom-skills/video/stylized-shading-comic-pixel-detail.md` — full comic toon chain and pixel art.
`~/workspace/custom-skills/video/stylized-shading-wear-skin-glass-detail.md` — wear/mapping, Principled v2, skin,
glass/Thin Wall, fabric.
`~/workspace/custom-skills/video/stylized-shading-procedural-hair-detail.md` — procedural effects, texture
painting, hair/fur, add-ons.
