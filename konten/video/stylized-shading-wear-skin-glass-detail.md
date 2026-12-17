# Stylized shading detail — wear, skin, glass and fabric

Wear/grime/mapping, Principled v2, skin/wax/thickness, glass/transparency and fabric recipes. Blender 5.2 names; values from a video frame unless marked (heard).

## Wear, grime and mapping

- **Dirty Vertex Colours plus AO grime mask**: crevice and edge dirt on a clean shader.
  - Steps: Vertex Paint, delete existing Color Attributes, Paint > Dirty Vertex Colors (Blur Strength 1.0, Iterations 10,
    Highlight Angle 90, Dirt Angle 0, Dirt Only off, Normalize on), run twice for thicker dirt, rename the attribute "Grime".
    Shader: Ambient Occlusion (Samples 16, Distance 1) -> Color Ramp, Attribute (Geometry, "Grime") -> Color Ramp, Mix Multiply
    Factor 1 -> Mix Shader Fac between the clean Principled and a duplicate with duller colour, higher roughness and no bump.
    Cavity only: tick Dirt Only and mix a bright and a painted wood.
  - Principle: wear sits in cracks, edges and where hands touch; the vertex noise gives a warbly grunge AO alone cannot.
  - Other tools: Substance smart masks do it automatically; in three.js bake the grime to vertex colour (untested).
  - Pitfall: needs dense meshes (65k verts in the video); AO node does not run in Eevee Next the same way, so use Cycles or bake.

- **Edge wear and cavity masks (Bevel dot, Pointiness, AO)**: Substance-style smart masks in nodes.
  - Steps: Bevel node (Samples 4, Radius 0.05; stronger around 0.25 to 0.75 (heard)) Normal -> Vector Math Dot Product with Geometry
    Normal -> Color Ramp (stops near 0.324 and 0.658). Alternative: Geometry Pointiness -> Color Ramp (stops 0 and 0.505). Combine
    with AO (cavity) in Mix Screen, break up with a grunge Mix, then Color Ramp -> Mix Shader Fac between two materials
    (painted and rusted, rough wood and dirt). Painted masks: Image Texture "mask" screened in after the ramp.
  - Principle: bevelled normal differs from the real normal only at edges; AO catches crevices; grunge breaks the clean mask.
  - Other tools: bake curvature and AO and mix in a shader (untested).
  - Pitfall: Bevel and Pointiness are Cycles only; Pointiness needs enough geometry.

- **Positional gradient broken by grunge**: roughness or paint amount that varies top to bottom.
  - Steps: Gradient Texture on Generated coordinates, Mapping Y rotation 90, Color Ramp B-Spline -> Roughness. Mix Multiply with a
    grunge image, second ramp to limit; Screen for an extra scratch layer. Bump Strength 0.015 from the grunge for dents.

- **Two full materials mixed by a grunge map**: paint with metal showing through, fabric on wallpaper.
  - Steps: Mix Shader with material A (paint) in the first slot and B (worn metal) in the second; Image Texture grunge Color (Non-Color)
    into Fac, a Color Ramp for contrast. Colour mask for dirt: Mix with dirty and clean colours, grunge as factor, multiplied by
    the dirty-vertex mask. Box-project grunge on meshes with no UVs.
  - Principle: any greyscale map is a mask; Mix Shader Fac blends whole materials.
  - Other tools: `mix(materialA, materialB, mask)` in any shader.

- **Box mapping with Blend (free tri-planar)**: stops stretching without unwrapping.
  - Steps: Image Texture Projection Flat -> Box, Blend 0.25 to 0.5; vector from Texture Coordinate Generated or Object through
    Mapping (Scale 0.25 in the house video). With Smart UV Project first, then Node Wrangler Ctrl+Shift+T and Box on every image.
    Mosaic UV mapping (free add-on) or paid scatter tools hide repetition (Mosaic: Scale 50, Aspect 1, Rotate 14.2).
  - Other tools: Godot Triplanar checkbox, Unity Triplanar node, three.js custom shader.
  - Pitfall: poor for directional wood grain.

- **Displacement that actually displaces (Cycles)**: real geometry from a height map.
  - Steps: height map -> Displacement node (Midlevel 0.5, Scale 0.05 to 0.1; default 1 explodes the mesh) -> Material Output
    Displacement. Material Properties > Settings > Surface > Displacement: Displacement and Bump (default Bump Only is why nothing
    happens). Subdivision Surface with Adaptive Subdivision (Dicing Scale 2 for coarse stylized textures). Keep Subdivision above Bevel.
    Notes disagree on the Feature Set Experimental switch (needed up to 3.x, removed by 4.2 according to one note): look in Render
    properties first (unverified for 5.2). If tears appear, copy the displacement strength into the Bump strength.
  - Other tools: bake the height to a normal map for engines; Nanite or tessellation elsewhere.
  - Pitfall: viewport stays low-poly until Rendered view.

- **PBR set in one keystroke (Node Wrangler)**: Principled wired from a folder of maps.
  - Steps: Node Wrangler is a bundled extension (Preferences > Get Extensions). Select the Principled node, Ctrl+Shift+T, pick the
    maps (skip Opacity and the DirectX normal; use the OpenGL normal), Principled Texture Setup. Base Color sRGB, every other map
    Non-Color, normal through a Normal Map node, height through Displacement. AO is never imported: Mix Multiply it. One Value
    node into Mapping Scale resizes all maps. Prefix and suffix names are set in Node Wrangler preferences.
  - Principle: the preset only builds nodes; file suffixes decide the socket.
  - Other tools: same map convention in three.js MeshStandardMaterial, Godot and Unity.
  - Pitfall: metal-roughness maps only; lower Specular IOR Level to 0.25 on a washed-out part.

- **Principled BSDF v2 reference**: what each socket means and which value to try.
  - Steps: Distribution Multiscatter GGX (no energy loss at high roughness). Subsurface Random Walk; Fixed Radius for thin curved
    parts, weight by a mask rather than one global value. Metallic as a map. Roughness noise matters most. Base Color without baked
    lighting. Coat for pottery and car paint, Sheen Weight on every fabric, Anisotropic under Specular for brushed metal, IOR 1.45
    default. Normal Map strength near 1 (v2 no longer shows black artefacts at high values). Emission: coat now renders above it.
    Frosted glass uses Roughness (Transmission Roughness is gone). The IOR-to-Specular helper group is obsolete: set IOR directly.
  - Principle: realism comes from variation and honest base colour, not single sliders.
  - Other tools: maps to glTF KHR_materials_sheen, clearcoat, ior, anisotropy.

## Skin, wax and thickness

- **Thickness mask for subsurface**: light shows only through thin parts, so ears glow and cheeks do not.
  - Steps: Ambient Occlusion with Inside and Only Local on, Invert Color after it, lower Distance until thick areas are black; Invert -> Subsurface
    Weight. Or Raycast (5.1+): Geometry Incoming -> Vector Math Scale -1 -> Raycast Direction; Hit Distance -> Map Range (From 0 to 0.08,
    To 1 to 0, later Smoother Step 0 to 0.1) -> Subsurface Weight (Random Walk, Radius 1, 0.2, 0.1, Scale 0.05 m). Wax: dark yellow
    Base Color, Layer Weight -> Color Ramp -> Subsurface (heard). Tint Subsurface Radius orange-red for skin.
  - Principle: a ray fired inward measures wall thickness; invert so thin means bright.
  - Other tools: thickness baker in Substance; Unreal subsurface profile opacity map; Godot Transmittance map.
  - Pitfall: this thickness recipe (Raycast and AO) is Cycles only — Raycast in Eevee is the separate x-ray entry below; the effect breaks if the object is not at real scale.

- **Raycast depth and hit-normal glow in Eevee**: x-ray look, rounded cube shows what sits inside, glowing egg.
  - Steps: Raycast Hit Distance -> Map Range (From Max 2.35) -> Emission mixed with Transparent BSDF (Mix Shader 0.999); Render
    properties > Raytracing on, Screen Trace, Render Method Blended. Hit Normal -> Layer Weight Normal; Facing -> Subtract 1 ->
    Power 3.5 -> Map Range (From Max 0.2); second Layer Weight (Blend 0.5) -> HSV (Hue 0.570) -> Color Ramp -> Base Color.
  - Pitfall: needs some transparency or ray data is invalid (possibly a beta quirk); factor must stay below 1.

- **Fake SSS in Eevee with Layer Weight**: warm rim on ears and nose.
  - Steps: duplicate the head material as "SSS" for ears and nose; Base Color -> HSV (Hue 0.475, Value 1.25 to 2) into B of a Mix, A =
    original; Layer Weight (Blend about 0.7) as the factor.
  - Other tools: `mix(base, warm, pow(1 - dot(N, V), p))` in a three.js shader.

- **Skin shader with painted blush and per-area pores**: a reusable skin group with a painted layer.
  - Steps: skin group (Scale 5, Skin Color, Subsurface off, Subsurface Color). New Image 2048, copy the skin colour into it
    (Ctrl+C on the swatch, Ctrl+V on the image), image Color -> Skin Color; paint blush and freckles. Pores: scale a UV island down
    to about a quarter for bigger pores on the nose. Thin-skin mask: image -> Color Ramp (stops near 0.417 and 0.9) -> Invert ->
    Subsurface (set to 1 in the group).
  - Pitfall: overlapping UV islands show seams; without the mask the whole head glows.

## Glass and transparency

- **Believable glass**: not a perfect pane; thick, tinted, dirty, slightly warped.
  - Steps: model about 0.5 cm thickness (Solidify), Glass BSDF or Principled Transmission Weight 1, IOR 1.45 to 1.5, Multiscatter.
    Stains and a grunge image through a Color Ramp into Roughness, a scratch normal map into Normal Map (Strength 0.25) or Bump. Faint
    yellow tint, darker edges. Brighter: Mix Shader with Light Path Is Shadow Ray as Fac, Transparent BSDF on one input. Visor
    micro-bump: Noise (Scale 1000, Detail 2) -> Normal Map (Strength 0.15, never straight into Normal), Roughness 0.15 (heard).
    Robot screen: Glass (Roughness 0, IOR 1.45) mixed 0.5 with Transparent.
  - Pitfall: zero-thickness panes refract wrongly; Is Shadow Ray trick is Cycles only.
  - Other tools: three.js MeshPhysicalMaterial transmission, thickness, roughnessMap, normalMap.

- **Eevee glass bottle with Layer Weight alpha**: see-through but not ghostly.
  - Steps: Material Settings Render Method Dithered, Raytraced Transmission on; Layer Weight (Blend 0.1) Facing -> Color Ramp (white
    stop 0.462, left stop raised from black to grey) -> Principled Alpha.
  - Pitfall: needs Raytracing on to see transmission; raising the black stop stops the glass being knocked out.

- **RGB split iridescent glass group**: fake dispersion from three layers.
  - Steps: three Principled BSDFs, Base Color red, green, blue, Transmission Weight 1, Roughness 0, IOR 1.45 and +0.05, +0.1 through Math
    Add inside the group; two Add Shader nodes. Ctrl+G "RGB Glass Base", expose three colours, Roughness, IOR, Transmission Weight; grunge
    roughness; Bump Strength 0.015.
  - Other tools: three.js MeshPhysicalMaterial dispersion (r166+) and iridescence. Blender Thin Film is a built-in alternative.
  - Pitfall: Cycles only and noisy.

- **Thin Wall transparency (new in 5.2)**: one checkbox for single-sided planes, glass, foliage, paper.
  - Steps: Principled BSDF, tick Thin Wall below Alpha; remove any Solidify. The subsurface radius is ignored, so put the tint in Base
    Color. A direction slider (-1 to 1, default 0) picks the lit side. Foliage dropped from 26.3 s to just over 2 s render; windows stop
    eating light; a sphere reads as a bubble film. Frosted horror glass: Thin Wall on, Transmission Weight 1, stretched noise Mix
    Multiply 0.25, scratch grunge into Roughness and Bump (Strength 1, Distance 0.001), coloured area lights in front, Cycles 150 samples.
  - Other tools: three.js `thickness = 0`; Unity HDRP thin refraction; Unreal Substrate thin translucent.
  - Pitfall: not for thick glass; Eevee support untested.

- **Air bubbles in goo, and cartoon tears**: bubbles trapped inside glass or goo; clear drop with a cartoon highlight.
  - Steps: Principled Transmission 1, Noise (Scale 5000, Detail 2) -> Bump (Strength 0.05) -> Normal, Color Ramp -> Roughness. Bubble:
    UV Sphere with Flip Normals, same material, named "Particle"; hair particle system with Render As Object, Instance Object
    Particle, Source Volume, Scale 0.15, Scale Randomness 1, Number 150. Tear: Transmission 1, Roughness 0.1 (heard), HDRI in the world,
    a point light parented beside it with power keyed from 0.
  - Pitfall: legacy particles at 4 m default length explode the viewport until Render As is Object; refraction in Eevee needs Raytracing.

## Fabric

- **Fabric that reads as fabric**: Sheen, fuzz, mixed colour, shaped geometry, stitches.
  - Steps: import a fabric PBR set (Node Wrangler Ctrl+Shift+T), Sheen Weight 1 and Sheen Tint (colour in v2; 0.5 old value). Fuzz:
    a hair system on the clothes only (Fabric fuzz in `stylized-shading-procedural-hair-detail.md`). Mix several close colours; sculpt seams; stitch with a stretched
    stroke or geometry nodes.
  - Principle: sheen is a roughness lobe for cloth that lights grazing edges; fuzz catches light lighter than the cloth.
  - Other tools: three.js sheen, sheenColor, sheenRoughness; Unreal Cloth model; Unity HDRP Fabric; Godot Rim.
  - Pitfall: Sheen is not physically exact; kept for a stylized look.

- **Cotton character: gradient, weave and painted face**: pink-to-cream body with a painted face over the weave.
  - Steps: Texture Coordinate -> Mapping -> Separate XYZ (Z) -> Gradient -> Color Ramp (HSV Near so the middle does not grey out) ->
    fabric group colours; cotton group Scale 10. Face: new image 4096 with alpha 0, two Mix (Color) nodes with image Alpha as Factor,
    Texture Paint with F for brush size; save the image.
  - Principle: painting into a transparent layer keeps the weave under the paint.
