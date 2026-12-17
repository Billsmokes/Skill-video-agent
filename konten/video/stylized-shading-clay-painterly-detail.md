# Stylized shading detail — clay, painterly, outlines

Clay/plastic, painterly/brush, Paint Filter/Kuwahara, grass, Line Art and blueprint recipes. Blender 5.2 names; values from a video frame unless marked (heard).

## Clay and plastic

- **Clay material, fingerprints in roughness and bump**: a handmade clay look whose fingerprints read in the highlights.
  - Steps: material "clay", burnt-orange Base Color, Specular IOR Level 0.5 (old Specular 0.5). Image Texture with a fingerprint
    PNG (cgbookcase Fingerprints 01), Color Space Non-Color. With Node Wrangler on, Ctrl+T adds Texture Coordinate (UV) and
    Mapping (Type Point, Scale 1.5 on X, Y and Z, all equal or it stretches). Image Color -> Color Ramp -> Roughness (white is
    rough, black is shiny; move the black stop right until it looks less wet). Same ramp -> Invert Color -> Bump
    (Strength 0.5) Height -> Bump Normal into Principled Normal.
  - Principle: one grey map drives gloss variation and height, which is how clay shows fingerprints.
  - Other tools: three.js or Godot use the same map as roughnessMap plus a baked normal map (untested).
  - Pitfall: forget Non-Color and the map is gamma shifted; forget Invert and the prints stick out.

- **Clay to plastic switch for toy sets**: the same shader turned shiny for props next to a clay character.
  - Steps: on the clay material set the Bump node Strength to 0 and adjust Roughness; keep colours vibrant. Optional Noise
    Texture (3D, Scale 5, Detail 2, Distortion 0) into Bump Height for tooth. The plastic rocket variant: Principled red,
    Specular IOR Level 1.0, Color Ramp -> Roughness, Noise Texture (3D, Scale 250, Detail 16, Distortion 0) -> Normal Map
    (Tangent Space, Strength 0.1) -> Normal.
  - Principle: roughness variation reads as plastic; tiny normal noise adds tooth without looking like clay.
  - Pitfall: raising the Normal Map strength above about 0.1 ruins the toy look.

- **Soft noise displacement for clay and painterly silhouettes**: a perfect sphere or model becomes lumpy and hand-made.
  - Steps: Subdivision Surface (Catmull-Clark, Viewport 2, Render 2, Quality 3, Smooth Keep Corners), then Displace modifier
    with a new texture: Clouds with Noise Basis Improved Perlin for clay (Strength 0.05, Midlevel 0.5, Coordinates Local), or
    Voronoi for painterly (strength starts at 1.0, lower to about 0.045 (heard)). Direction Normal.
  - Principle: low-strength noise breaks the perfect shape.
  - Pitfall: complex models need lower strength or they distort.

- **Eevee preview for clay animation**: playback while animating.
  - Steps: Eevee, Render samples 64, Viewport 16, ambient occlusion on. Video used Bloom (Threshold 0.8, Knee 0.5, Radius 6.5,
    Intensity 0.010) and SSR; today use Raytracing in Render properties and a Glare node (Bloom) in the Compositor.

- **Stop-motion boil and stepped timing**: clay texture shifts a little every step, like real puppets.
  - Steps: key the Mapping node Rotation Z or Location every few frames (keys at 14, 20, 26, 32, 38 in the video), Constant
    interpolation, Cycles modifier. A free add-on panel "Stop-Mo" does it with Animate Texture > Add Animation, Step/Loop,
    and Apply Steps (Step Amount 2) for the object animation. No add-on: type `#floor(frame/8)` into a Seed or offset field.
  - Principle: low, steady change rate reads as handmade.
  - Other tools: step `texture.offset` every 2 or 3 frames in three.js (untested).
  - Camera for the miniature feel: Depth of Field on, Focus Object set, F-Stop about 0.5, Focal Length 250 mm.

## Painterly and brush looks

- **Painterly material: Voronoi position as faceted normals**: normals break into flat brush planes with wobbly edges.
  - Steps: Texture Coordinate Normal -> Voronoi (3D, F1, Euclidean, Scale 4, Detail 1, Roughness 0.5, Lacunarity 2,
    Randomness 1) Vector; Voronoi Position -> Normal Map node (Tangent Space, Strength 1) or straight into Normal. Roughen the
    edges: Mix (Color, Clamp Factor, Factor 0.15) before the Voronoi Vector, A = Normal coordinate, B = Noise Texture on
    Object coordinates. Principled Roughness 0.15, warm orange Base Color. Ctrl+Shift+click previews a node.
  - Principle: Voronoi cell positions as normals give flat facets; a little noise in the input makes edges wobble like paint.
  - Other tools: three.js ShaderMaterial can perturb normals with a Voronoi cell direction (untested).
  - Pitfall: use Object coordinates for the noise so it sticks to an animated object.

- **Brush strokes from a paint-brush normal map**: directional strokes on the facets.
  - Steps: Image Texture (brush normal PNG), Non-Color, Projection Box, Blend 1.0; vector from Texture Coordinate Object ->
    Mapping with Scale driven by one Value node. Image Color -> Normal Map -> Mix (Linear Light, Factor 0.15) with the facet
    normal; second Mix (Factor 0.3) with the Voronoi position. Colour: brush diffuse (Box, Blend 1) in a Mix Multiply (Factor
    0.7) with a Color Ramp of the Voronoi; ramp -> Factor of a Mix between warm orange and dark purple -> Base Color; a second
    ramp -> Roughness.
  - Principle: a tangent-space normal from a hand-made tile gives strokes; Box avoids Object-coordinate swirl.
  - Pitfall: Flat projection swirls; Box can show seams unless Blend is up.

- **Outline shell cut with Is Shadow Ray and Backfacing**: a flipped-normals outline that is also broken like a painted edge.
  - Steps: second material slot "outline". Solidify (Mode Simple, Thickness 0.015 m, Offset -1, Flip Normals on, Rim Fill on,
    Material Offset 1). Outline nodes: Principled, Transparent BSDF, Light Path (Is Shadow Ray), Geometry (Backfacing), two Mix
    Shader. Mix 1: Fac = Is Shadow Ray, top = Principled, bottom = Transparent. Mix 2: Fac = Backfacing, top = Mix 1, bottom =
    Transparent. Messy line: Noise Texture (Scale 10) -> Color Ramp (stop near 0.233) -> Principled Alpha. Thickness is line width.
  - Principle: the shell shows only behind objects; ray tricks keep it out of shadows and the front.
  - Other tools: three.js and Godot use an inverted hull scaled along normals.
  - Pitfall: forget Material Offset and the shell uses the body material; in Eevee Next check the material's backface settings.

- **Compositor Paint Filter (new in 5.2)**: turns a render into a painting; strokes can stick to objects.
  - 5.2.2 check: Paint Filter is NOT a built-in node (no `CompositorNodePaintFilter`; it is a downloadable node-group asset, so
    it cannot be added by bpy headless or without the cloud download). Its socket names are therefore unverified here. The built-in
    `CompositorNodeKuwahara` has sockets Image, Size, Type, Uniformity, Sharpness, Eccentricity, High Precision (Type is a socket, no
    `variation` property) and works as a plain stand-in. The 5.2 compositor is a node group (`scene.compositing_node_group`): there
    is no Composite node, end in Group Output.
  - Steps: Compositing workspace, asset shelf (Compositor, Creative) > Paint Filter (cloud asset), Download Asset, drag onto the
    Render Layers Image link. Defaults: Texture Watercolor, Size 20, Simplification 4.0, Accidental Colors 0.2, Pooling 0.1,
    Sharpness 0.6, Seed 0, Edge Breakup 1, Scale 2, Overlay Texture 0.15. Texture presets: watercolor, oil, digital geometric
    (heard: works for nearly everything), custom. Smaller Size means finer strokes; Simplification is a Kuwahara pre-pass (4 is
    the sweet spot, 50 loses form); keep Accidental Colors and Pooling low; Sharpness 0.6 to 0.65 restores clarity.
  - Principle: small strokes near the focus, big strokes far away, paint stuck to the surface rather than a static overlay.
  - Other tools: a Kuwahara pass plus a stroke texture sampled in object space is a post shader in three.js or Unreal (untested).
  - Pitfall: flat colour swatches do not read as paint; give surfaces colour and texture variation.

- **Paint Filter stroke tracking, layers, halo and eye mask**: strokes that follow the character, big on the set, sharp on the eyes.
  - Steps: View Layer > Passes > Data: tick Depth and Position, re-render, plug Position into the filter and tick Use Tracking
    (Depth plugged in gave poor results). Layers: Foreground and Background collections, first view layer "Foreground", New Scene >
    Linked Copy for "BG"; Render Layers plus Paint Filter per scene, Alpha Over (Background = BG, Foreground = character, Factor 1).
    Foreground example: Size 10, Simplification 4, Accidental Colors 0.05, Pooling 0.25, Sharpness 0.6, Seed 12, Edge Breakup 2.
    Halo (heard): a coarse over-simplified copy behind the sharp one, no Position. Eye mask: a separate material with an AOV
    Output node (name ID_Eyes, Color white), View Layer > Shader AOV add ID_Eyes, re-render; Alpha Over with Factor = ID_Eyes
    through Blur (about 30 px), Foreground = raw image. Custom canvas (heard): Canvas Custom plus a brush-stroke Image Texture.
    Handmade jitter: Seed field `#floor(frame/8)` (4, 6 or 8) in every filter, with stepped character keys.
  - Principle: composite separately painted layers so stroke size follows depth; an AOV is a motion-proof mask.
  - Pitfall: passes and AOVs only appear after a fresh render.

- **Kuwahara filter inside a material (closures and repeat zones)**: stylises any texture per material, 5.x only.
  - Steps: delete Principled, plug the colour straight into Surface. Put the Image Texture in a Closure zone (input Vector,
    output Color and Alpha). "Filter Base" group: Repeat zone, Iterations 25 (5x5), Truncated Modulo (Iteration, 5) and floor of
    Iteration / 5 build the UV offset, Evaluate Closure samples it; sum colour, luminance and luminance squared. After the loop
    divide by 25 (scale 0.04), variance = mean of squares minus square of mean, clamp at 0. Four copies of the group with X and Y
    axis offsets (one pair with -1); per pair keep the colour of the lower variance with Less Than and Mix; compare the two
    winners. A 45 degree pass (offsets times 0.707) averaged 50 percent with the 0 degree pass removes blockiness. Inputs: Image
    closure, Intensity (about 20 px), image width and height typed by hand.
  - Principle: look at four neighbouring areas, pick the one with least colour variance, replace the pixel by its mean.
  - Other tools: the same filter is a 5x5 loop in a three.js ShaderMaterial or an Unreal Custom node (untested).
  - Pitfall: needs Blender 5.0 or later; sockets stay red until the closure is connected. Wiring from frames only partly seen.

- **Painterly grass with attributes read in the shader**: cartoon blades take the ground's colour and have brush-shaped edges.
  - Steps: in Geometry Nodes store "is_grass" (Float, Point, 1) and "hill_normal" (Vector, Point) with Store Named Attribute, and
    expose Set Material. Shader: Image Texture (grass) straight into Surface. Attribute nodes: Instancer "is_grass" as Fac,
    Geometry "UVMap" (ground) as A, Instancer "UVMap" (blade card) as B in a Mix feeding the texture Vector. Scroll a Mapping
    Location with `#frame/-15000` for slow cloud shadows. Blade alpha: card alpha -> Multiply -> Add (Clamp) with 1 minus
    is_grass -> Mix Shader Fac with Transparent BSDF. Lower Minimum Distance (0.08 to 0.007) to keep blades dense.
  - Other tools: instanced mesh with per-instance colour sampled from the terrain plus alphaTest (untested).

## Outlines and line art

- **Line Art modifier toon outlines, with light contour and priority**: real-time outlines drawn as Grease Pencil strokes.
  - Steps (5.2 is Grease Pencil v3; the 2.93 menus differ, so re-check names): Add > Grease Pencil with a Line Art preset (video:
    Shift+A > Grease Pencil > Stroke, then delete its points), modifier Line Art. Source Type Object (Collection or Scene also work),
    Target Layer Lines, Target Material black. Edge Types: Contour, Material Borders, Edge Marks, Intersections, Crease (140;
    30 draws few lines, 180 draws polygon edges). Thickness 25 is heavy, 10 is technical. Edge Marks: Edge > Mark Freestyle Edge.
    Object Viewport Display > In Front. Baking panel: Bake Line Art, then disable (not hide) the modifier in the viewport.
    Light Contour: Light Reference > Light Object, Illumination Filtering, Cast Shadow (needs a receiver plane), Create >
    Silhouette; per-material Intersection Priority makes the higher level win.
  - Principle: line extraction from the camera view onto a stroke layer, styled by the stroke material.
  - Other tools: three.js OutlineEffect or inverted hull; Unity and Unreal post-process edge detection.
  - Pitfall: lines smear in the viewport but are right in camera view; bake before previewing animation.

- **Blueprint look (white lines on blue)**: a white line drawing of any model on a blueprint grid.
  - Steps: Line Art as above with a white Target Material and Crease 140. Model: delete extra materials, one Emission "Blue"
    (HSV 0.630, 0.964, 1.0), copy the colour and paste it into the World colour so surfaces vanish. Stroke data > Layers: Use Lights
    off. Grid: plane subdivided (25 cuts), Wireframe modifier, white emission, a faded second blue (H 0.619, S 0.929, V 0.952).
    Turn the stroke modifier off in the viewport while editing.
  - Other tools: three.js EdgesGeometry plus LineBasicMaterial on a blue background and a GridHelper (untested).
