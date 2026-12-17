# Stylized shading detail — procedural effects, painting, hair and add-ons

Procedural effects/materials, texture painting, hair/fur and add-ons. Blender 5.2 names; values from a video frame unless marked (heard).

## Procedural effects and materials

- **Look versus light with Is Camera Ray**: glowing surface that lights the scene, or a shadeless unlit look that emits nothing.
  - Steps: Mix Shader, Fac = Light Path > Is Camera Ray; the camera side holds the visible look (Emission 1), the other side the strong
    light (Emission 50). Dust: Emission and Diffuse of one colour, second Mix with Transparent (0.5 to 0.75). Shadeless palette: Image
    Texture -> Emission on the camera side, nothing on the other. Toon water uses it too.
  - Other tools: add a point light and keep the material emissive modest.
  - Pitfall: Cycles; Eevee Next does not treat ray types the same way (unchecked).

- **Layer Weight rim and glow falloff**: fake rim light, fluorescent-tube fade.
  - Steps: Layer Weight Blend 0.5 Fresnel into Material Output (white rim), or Facing into Emission Strength so the glow fades at edges. Feather
    rim: Layer Weight -> Color Ramp (stop 0.14) -> HSV Factor with Value 5 on the colour.
  - Other tools: three.js `1 - dot(normal, viewDir)`; Godot VIEW and NORMAL; Unreal and Unity fresnel node.

- **Energy trail (Nintendo style)**: tapered, fading, animated glowing tube from a curve.
  - Steps: Bezier curve, Bevel Depth 0.16 m, Resolution 4. Noise (Scale 7.3, Detail 0) with Mapping X scale about 0.6 -> Color Ramp (0 and 0.51)
    -> Alpha. Wobble: Mix 0.25 with a second Noise (Scale 2.5). Move: Value `#frame` / 200 -> Combine XYZ -> Mapping Location. Tip fade:
    Gradient -> Ease ramp; Mix Multiply with the noise ramp -> Alpha. Colour: second ramp -> Mix of green and cyan -> Base Color and Emission.
    Taper with Alt+S in Edit Mode. Eevee Next: Render Method Blended and a Glare node instead of Bloom.
  - Other tools: ShaderMaterial with scrolling `uv.y`, additive blending (untested).
  - Pitfall: if noise stops following the curve use Texture Space > Match Texture Space.

- **Toon water**: flat cyan water with distorting foam lines.
  - Steps: Emission in a Mix Shader with Is Camera Ray. Two Voronoi (Distance To Edge, Scale 5), Noise (Scale 5, Detail 0.25, Distortion
    0.1) Fac into both Randomness. Each Voronoi -> Color Ramp Constant (water 30e3ca and 2ad3c9, foam black to white), Mix Screen. Two
    Mapping nodes (Point), bottom Y 90. One Value times three Math Multiply sets scales; key the last Multiply 0.75 to 1.25 to animate.
  - Pitfall: far foam gets busy: lower Voronoi scale, raise noise scale.

- **Animated hologram and light rays**: scan bands, see-through centre, sweeping beam; volume shafts.
  - Steps: Base Color and Emission blue, Strength about 25. Wave (Bands, X, Sine, Scale 15, Distortion 7.5, Detail 2) Phase Offset `#frame/2`
    -> Color Ramp Constant (0 and 0.225). Layer Weight Blend 0.05 Facing -> ramp Ease -> Alpha. Noise (Scale 150, Detail 15) -> Constant ramp (0.389).
    Beam: Gradient, Mapping rotation Y 90, Location X -1 to 1 over 60 frames, Graph Editor Shift+E Make Cyclic. Mix Multiply, Multiply, Add
    for the beam. Light rays: cylinder with Volume Emission, Noise 2D on Object coordinates -> ramp (0.525) x intensity -> Emission Strength.
  - Other tools: sin of world Y plus time, fresnel alpha, moving smoothstep in a three.js shader (untested).
  - Pitfall: Eevee needs Render Method Blended for alpha (inferred).

- **Anime speed lines shader**: streaks for motion backgrounds.
  - Steps: Noise (3D, fBM, Normalize, Scale 15, Detail 15) via Mapping Scale X 0.05, Y 5, Z 1 -> Color Ramp Constant (two blues). Key Mapping
    Location X 0 to 1 over 10 frames, Graph Editor T Linear, Shift+E Linear Extrapolation.
  - Principle: extrapolation gives endless uniform motion you can retime by dragging keys.

- **Fake caustics in Eevee**: moving light patterns driven by an empty.
  - Steps: Texture Coordinate Object (the empty) -> Mapping -> Noise (Detail 0) and Voronoi (2D, Distance to Edge) with Value-driven scales ->
    Color Ramp -> Mix Add over the colour. Move the empty to animate.

- **Clay cartoon flame**: low-poly flame whose top wobbles.
  - Steps: Round Cube (Extra Mesh Objects extension) Quad Sphere, 8 divisions, pull the top up with proportional editing. Displace with a Clouds
    texture (size about 0.75, depth 0), Coordinates Object with an empty, Strength 0.3, vertex group "Fire" smoothed (Weights > Smooth, 30
    iterations). Empty Z `#frame/5`, flame Z `#frame/100`; parent to a control empty; Subdivision on top.
  - Other tools: vertex shader with noise at position + time masked by vertex colour (untested).

- **Stylized rock from masks**: blue-grey rock with worn edges, divots and strata.
  - Steps: two AO nodes (Distance 0.1 and about 0.2) -> Color Ramps -> Mix Screen -> Mix factor between stone and lighter worn colour. Divots:
    Voronoi Smooth F1 Scale 13.9 -> ramp black stop 0.211, plus Scale 50 Multiply. Strata: Wave (Bands, Diagonal, Saw, Scale 2.5, Distortion 7.5).
    Detail x strata Mix Multiply 0.8 -> Roughness and Displacement (Scale 0.015); Base Color Multiply 0.4; final AO.
  - Pitfall: needs dense mesh; AO does not run the same in Eevee Next, so bake or use Cycles.

- **Stylized wood node group from one image**: colour, roughness, bump and displacement from one hand-painted tile.
  - Steps: image Color -> Base Color; three Color Ramps: roughness (inverted so raised boards are shiny, stops 0.25 and 0.35), bump (stop 0.691)
    -> Bump, displacement -> Displacement (Midlevel 0 to stay level, Scale 0.25). Ctrl+G "Wood" exposing Hue, Saturation, Value, Scale, Strength.
    Aged wood: wear mask into a Mix Shader of two Wood groups (heard).
  - Pitfall: fine adaptive dicing shows every stroke; stylized textures want a coarse Dicing Scale (2).

- **Coffee, leaf and ground from one image**: one image driving colour, roughness and relief.
  - Steps: coffee photo -> two Color Ramps (roughness; eased bump), Hue/Saturation 1.2. Leaf: image plane with alpha, Subdivide, proportional
    edit, Color -> Color Ramp -> Roughness and Bump. Ground splat: two Node Wrangler PBR sets, mask (Non-Color) -> Color Ramp -> Mix Shader Fac and
    displacement Mix.
  - Other tools: alpha-tested cards with normal maps; Unity and Unreal landscape layers; three.js two-set mask shader.

- **Dynamic colour palette**: one object's custom properties recolour every material.
  - Steps: plane with material "Dynamic Color Palette", delete Principled and Output. Object properties > Custom Properties > New > gear: Float Array,
    Length 3, Subtype Linear Color. One RGB node per colour, Ctrl+G "Dynamic Palette", outputs named in the group Interface panel (N panel > Group in
    3.x). Hover the property colour, right click R, Copy as New Driver, then Paste Driver on each RGB channel. Save the palette object as an asset.
  - Other tools: Godot global shader uniforms, Unity `Shader.SetGlobalColor`, Unreal Material Parameter Collection.
  - Pitfall: three drivers per colour; non-linear subtype looks washed out.

- **Per-brick colour with Random Per Island**: each brick its own colour without splitting objects.
  - Steps: select the bricks, UV > Unwrap > From Active Quads; Geometry > Random Per Island -> Color Ramp Constant -> AO colour mix. Noise (Scale 500) bump.

- **Gaussian splat material (5.3 beta, not 5.2)**: lights on a scanned splat.
  - Steps: New material, replace Emission (Attribute `radiance`) with Principled BSDF fed by the colour; add a point light. Baked lighting cannot be removed.

## Texture painting

- **Painterly paint brush**: strokes that read as bristles.
  - Steps: Texture Paint, duplicate Paint Hard, Falloff last preset, Texture Mask new texture from a black-and-white grunge, Strength 1, Radius about 23 px,
    Blend Mix. Paint a lighter colour for highlights. Brush into the Normal map with a layer add-on for relief.
  - Other tools: Krita and Procreate grunge-alpha tips.

- **Sticker on a second UV map and projected logo**: decals without touching the main UVs.
  - Steps: Object Data > UV Maps > + "sticker", U > Project From View, align in the UV editor; shader UV Map node (sticker) into the image Vector. Logo
    by stencil: Texture Paint, brush texture Mapping Projection (heard).

- **Painted details over a base, flat cartoon eyes**: stripes, pupils, soot sprite, set-in eyes.
  - Steps: image Color -> Hue/Saturation/Value (tint without repainting). Soot sprite: charcoal not pure black, off-yellow eyes, Roughness 0.75, Specular IOR
    Level 0.15, hard-edge brush. Eyes as floating filled pills: Circle, extrude to a pill, F to fill, nearly black material, just in front of the face.
  - Principle: a slightly lifted black and a hard brush give a clean cutout look; a pill casts a small real shadow.
  - Pitfall: a circle is invisible until filled; avoid z-fighting.

## Hair and fur

- **Hair assets stack (Quick Fur)**: editable geometry-nodes hair on a Curves object.
  - Steps: Object > Quick Effects > Quick Fur or drag from Essentials > Hair. Stack top to bottom: Set Hair Curve Profile (Radius 0.001, Shape 0.5), Interpolate Hair Curves
    (UV map needed, Guides 4, Poisson Disk, Follow Surface Normal, Density 100000 or lower), Trim, Noise (Distance 0.005), Curl (Guide Distance 0.02, Factor 0.5,
    Radius 0.02, Frequency 4), Clump (Guide Distance 0.005), Frizz (Distance 0.005, Shape -0.5), Surface Deform, Rotate. Density masks come from vertex groups.
  - Pitfall: armature or shape keys above Surface Deform; Surface Deform near the end; hair is not dynamic. Names of assets should be confirmed in 5.2.

- **Needle-felted fur**: fluffy puppet from curve hair plus tiny particle fuzz.
  - Steps: clean UV (seams, Unwrap, Pack Islands), F3 Quick Fur. Stack: Set Profile, Interpolate (Interpolation 4, Poisson, Follow Normal), Curl (Factor 1, Frequency 4, Radius 0.28,
    Random Offset 0.25, Guide Distance 0.1), Noise and Frizz (Preserve Length, Distance about 0.05), Surface Deform. Fuzz: particle Hair with tiny length, B-Spline, Render
    steps 6, Brownian 0.05 to 0.2.
  - Other tools: card fur or shell fur shader.
  - Pitfall: density is the real cost; keep viewport amount low.

- **Fabric fuzz with a hair particle system**: short hairs on the clothes only.
  - Steps: vertex group Cloth; Particle > + > Hair; Number 1000, Hair Length 0.1 (default 4 m), Segments 5, Emit From Faces, Density = Cloth. Children Simple 25, Length 0.15,
    Clump 0.05, Roughness Uniform 0.1, Kink Curl Amplitude 0.05, Frequency 2. Material: Principled Hair BSDF (Direct Coloring, lighter colour, Roughness 0.3, Radial 0.3, IOR 1.55).
  - Other tools: shell fur in shaders.
  - Pitfall: shorten before anything else; particle count times children explodes; Principled Hair is Cycles only.

- **Stylized curve hair**: chunky teardrop strands, sculpted.
  - Steps: Add > Curves > Empty Hair, Curves sculpt Add brush (Sphere falloff). Stack: Surface Deform, then a node tree: Set Curve Radius, Curve to Mesh (Fill Caps, Curve Circle
    resolution 5 for chunky), Set Shade Smooth off. Radius: Spline Parameter -> Color Ramp (third stop for teardrop, raise tip). F3 "Convert Curves to Particle System" for children.
  - Pitfall: low-resolution profile with flat shading gives the blocky anime look; turn the modifier off while grooming.

- **Feather and fur balls with custom normals**: instanced feather cards that shade as one smooth shape.
  - Steps: Quad Sphere (Extra Mesh Objects Round Cube), Scatter on Surface: Density 150, Scatter on Instances, Align Rotation to Y, Rotation X -25, Y 15, Z 15, Scale 0.15. Normals proxy:
    subdivided copy "Normals"; Object Info -> Sample Nearest Surface (Vector, Normal) -> Set Mesh Normal Mode Free. Shader: Gradient on UV Y -> B-Spline ramp, Noise (Scale 2, Distortion
    1.1, Mapping X 5), random colour "rancolor" attribute, rim by Layer Weight.
  - Pitfall: Eevee ray tracing with Fast GI off or 1 ray; use simple proxies for complex characters.

- **Per-strand hair colour**: broken colour like real hair and wool.
  - Steps: Principled Hair BSDF (Roughness 0.75, Radial 0.5, Random Roughness 1; Coat about 0.75 (heard)). Curves Info Random -> Color Ramp Constant (3 to 4 stops) -> Mix; Intercept
    -> ramp for darker roots (HSV Hue 0.475, Value 0.5). Baked hair colour: Bake Diffuse Color only (Direct and Indirect off) into the UV map and read it in the hair material.
  - Other tools: per-instance random colour in Unreal and three.js (untested).
  - Pitfall: Curves Info replaced Hair Info; bake only Color or lighting is baked in.

- **Legacy particle hair and combing**: thick curly hair that renders fast.
  - Steps: model the hair mass as icospheres, vertex group "Hair" for Density, Particle > Hair, Length 0.25, Number 1000, Segments 6, Children Simple (Display 10, Render 100),
    Diameter Root 0.25, Roughness 0.025, Kink Curl (Amplitude 0.1, Frequency 3), Principled Hair BSDF in Render > Material. Particle Edit: Comb, Smooth, Add, Length, Puff, Cut.
  - Pitfall: combing locks settings; armature above particles; legacy route, rebuild with Curves hair if possible.

- **Hair dynamics with a loopable cache**: simulate on mocap and bake.
  - Steps: Hair Dynamics, Quality Steps high, Stiffness 1. Paste the first dozen keys before the start, set Start -50 and End 394, Bake, Delete bakes before changes.
  - Pitfall: only approximates a loop.

## Add-ons

- Pixel Blender Kit: pixel art tools. Free (Superhive).
- Stop-Mo panel (stepped timing and Animate Texture): free.
- Crafty Asset Pack: materials, fabric, grunge maps; free sample, full pack paid.
- Scattershot (CG Cookie): image scattering and tri-planar; paid. Free alternatives: Box mapping with Blend, Mosaic UV mapping.
- Mowgli toolbox: free array, fields and falloffs paid.
- Substance 3D add-on: .sbsar materials; free add-on, assets from Substance Source and Share. Status in 5.2 unchecked.
- Ucupaint: paint layers; check Extensions.
- Node Wrangler: bundled extension.
