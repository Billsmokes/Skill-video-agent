# Lighting, rain, buildings, water and camera — full recipes

Detail for `environments.md` (Blender environments). Exact steps and values for HDRI/sun lighting, the rain splash chain, Rain Kit, photo buildings, water/ocean, camera/render settings, tips and real-terrain GLB sources. Open for those builds.

Conventions from the main file apply: Blender 5.x name first, old name in brackets; free routes first, paid marked; `Check: verified` means the value was read on screen in the source video, `Check: unverified` means heard only or not shown. Values from older Blender versions are starting points — tune by eye.

## Lighting and world

**HDRI sunset light with rotation control.** One HDRI lights the scene and shows as the background.

Steps: World Properties > Surface > Surface = Background, Color = Environment Texture, open the .hdr (Linear, Equirectangular, Single Image). Z for rendered view. Shader Editor set to World. Add Texture Coordinate and Mapping (Node Wrangler Ctrl+T does both): Generated > Mapping Vector > Environment Texture Vector. Rotate in Z until the sun side sits right.
Strengths used: tunnel scene 0.3 (heard), fog forest scene 2.000 (`kiara_1_dawn_4k.hdr`), a third scene 0.3 with Z rotation -112 degrees (`kloppenheim_06_4k.hdr`), a fourth scene 2.0 with Z rotation 300 degrees (`signal_hill_sunrise`), a fifth scene 0.25 (`shanghai_bund_4k.hdr`). All are Poly Haven CC0.
Pitfalls: in the old EEVEE, turn Bloom off first. EEVEE (4.2+) has no Bloom checkbox, so use a Compositor Glare. In scene, hovering over the colour dot and pressing E picks Environment Texture.
Check: verified [7:35 node tree, fog forest 3:52 to 4:25, 5:45, 7:32 and 14:16]. Tunnel scene rotation values and the 0.3 strength are unverified.

**Strong sun with a dim HDRI.**

Steps: Sun Strength 25 (he says 25 to 35), Angle 0.526 degrees, Max Bounces 1024, Cast Shadow and Multiple Importance on. HDRI strength about 0.3. Sun Strength is in W/m² in 5.x, and 25 is still fine.
Check: verified [4:20, 5:45]

**Sun lamp plus HDRI without a paid add-on.** One build used a "Starlight Sun" from the paid Physical Starlight Atmosphere add-on with an HDRI. The free route is a Sky Texture (Single/Multiple Scattering) plus a Sun lamp, or any Poly Haven HDRI.
Check: the "Starlight Sun" name verified [9:00, 7:57]. The HDRI is never shown, so its name is unverified.

**Emissive inner tubes and a back light.**

Steps: give the ring two materials, Metallic (Principled, Metallic 1) and Emission (Strength 50, purple). In Edit Mode, Face select, Alt+click the inside faces, pick the emissive slot, Assign. Add a Point light behind the character (Size 0.25 m, Max Bounces 1024, Emission strength 100).
Use when: you need to separate a subject from a dark background. Alt+click can select the wrong side.
Check: verified [12:58 light]. The emission 50 is heard.

**Tunnel of rings with an Array modifier.**

Steps: Cylinder, Fill Type None, 50 vertices. R X 90, scale, Ctrl+A all transforms. Solidify then Apply. Bevel (Width 0.01 spoken, Segments 5, Limit Method Angle, Width Method Width), Shade Smooth. Add an Empty at the first ring. Array modifier: untick Relative Offset, tick Object Offset, pick the Empty. Move the Empty back and scale it slightly so each copy is smaller. Fit Type Fixed Count, about a dozen. Camera: Ctrl+Alt+Numpad 0 snaps it to the view. Put the camera on the tunnel's centre axis.
Check: verified [1:20 bevel panel, Width 0.1 m still being dragged]. Other values are from speech, unverified.

## Rain and weather

**Rain with an emitter plane and object particles.** The drops fall onto the road. The chain is: drops, Dynamic Paint splash, wet map, waves, material, splash cards.

Steps:
1. Drop mesh: Add Ico Sphere, in Edit Mode pull the top vertex up (G Z, Proportional Editing on Sharp falloff), scale thin, Shade Smooth. Material: delete Principled BSDF, add Glass BSDF (GGX, IOR 1.330, Roughness 0.000).
2. Duplicate the road plane and move it up in Z. A higher plane gives a faster fall.
3. Particles > New, Type Emitter. Number 1000 while testing, later 100,000 then 200,000. Seed 0, Frame Start 1, End 250, Lifetime 50 (about 36 to 37 so drops vanish after landing), Lifetime Randomness 0. Velocity > Normal -1 m/s, other velocity 0. Render As Object, Instance Object the drop, Scale 0.050, Object Scale on, random scale on. Untick Show Emitter.
4. Save the file, then Cache tab > Bake.

Pitfalls: bake after any change or the drops will not match the Dynamic Paint bake. Save the .blend first or the cache has no folder.
Check: verified [3:44, 4:05, 4:12, 4:22, 17:08]. The 100,000 and random scale are heard, and the vertex pull is heard. Glass is shown as Beckmann in the video and mapped to GGX by us.

**Dynamic Paint splash canvas and brush (step 2).** The falling drops paint white dots on the road that shrink, giving a splash texture sequence.

Steps:
1. Road > Physics > Dynamic Paint > Type Canvas. Surface "Surface": Format Image Sequence, Resolution 1024, Anti-Aliasing on, Frame Start 1, End 250, Sub-Steps 0, Surface Type Paint. Effects: Shrink on, Speed 0.60. Initial Color black. Dry off. UV Map UVMap. Output Cache path //Splash, PNG. Click Bake Image Sequence.
2. Emitter plane > Physics > Dynamic Paint > Type Brush. Paint Color white, Alpha 1.00, Wetness 1.00, Absolute Alpha on, Erase Paint off. Source Paint: Particle System, pick the drops settings. Effect Solid Radius 0.01 or 0.02, Smooth Radius 0, Use Particle's Radius off.

Pitfalls: run the particle bake first. Solid Radius sets the dot size, which sets the splash size.
Check: verified [5:24, 5:30, 5:42, 6:58]. The 0.01 versus 0.02 Solid Radius is a speech and frame conflict, so the final is unverified. Dry off and the folder name are heard.

**Wet map and Waves surfaces (step 3).**

Steps (wet): on the canvas add a second surface. Untick Paint Maps, tick Wet Maps. Shrink off, Spread on with Speed 0.06, Dry on with Time 140 to 150 frames. Output folder "wet". Bake.
Steps (waves): third surface "displace", Image Sequence, Resolution 1024, Sub-Steps 2. Surface Type Waves: Open Borders on, Timescale 0.80, Speed 0.30, Damping 0.04, Spring 0.20, Smoothness 0.30, Sub-Steps 1, Scale Influence 1.00, Radius 1.00. Output File Format OpenEXR (not PNG), folder "waves". Bake.
Pitfall: the waves bake looks empty in an image viewer because it is float data. The wet map drives roughness and darkening later.
Check: waves verified [8:00 to 8:18, 8:38]. Wet values are heard, unverified. The 8.3 Speed in the transcript is a mishearing of 0.3.

**Road material that reads the three bakes (step 4).**

Steps: Image Texture nodes set to Image Sequence with Auto Refresh and Cycles on. Splash: add the splash image over the colour with a Mix Shader, and a Color Ramp controls how much white shows. Wet: Image Texture > Invert > Mix (Multiply, Data Type Color) [Mix RGB] into Roughness, and a duplicate Multiply on Base Color to darken. Waves: Image Texture (EXR sequence) into the Height of a Bump node after the Normal Map node, with the strength turned down. Match each sequence's frame count to the bake (250).
Check: heard, node layout seen on sheets, exact values unverified

**Fluid splash sprite, render once and reuse as a card.**

Steps: default Cube is the Fluid domain. An Ico Sphere inside is a Fluid Flow, Type Fluid, initial velocity Z about -10 m/s. A flattened cube at the bottom is a Fluid pool. Domain: Final Resolution 100, Preview 45, Time Start 0, End 4.000, Speed 0.500, Generate Speed Vectors on, Boundary Type Partial Slip, Amount 0.200, Surface Smoothing 1.000, Subdivisions 2, Remove Air Bubbles on, Particles 0.2. Bake a few minutes and stop when the splash has peaked. Shade Smooth the mesh. Camera at the side. Untick Show in Renders and Show in Viewport for the sphere and pool. Water material: Glass BSDF IOR 1.33, Roughness 0. World `shanghai_bund_4k.hdr`. Render Properties > Film > Transparent on. F12 and save PNGs at two different frames (Splash1.png, Splash2.png).
Check: verified [12:02, 12:09]. The HDRI Mapping Z rotation (about 40) is unverified. The video used the old 2.81 Fluid. Mantaflow Fluid is the current route.

**Splash cards scattered with hair particles.**

Steps:
1. Shift+A > Image > Images as Planes with the PNGs. In Edit Mode put the origin at the bottom of the splash and scale up in Z. Material: Principled BSDF IOR 1.33, Roughness 0.1, then a Mix Shader at the end with Transparent BSDF in the second socket (Fac about 0.2) and a Hue/Saturation/Value node to lift Value. Duplicate the plane, make its material single user, use Splash2.png at another scale.
2. Ctrl+G the two planes into a collection "raindrops". Delete lamps so only the HDR lights the scene.
3. Road > Particles > New, Hair, Advanced. Render As Collection, Instance Collection raindrops, smaller Scale, random scale, Count 200,000. Rotation on, Orientation Axis Normal, a different Phase and Random Phase.
4. Particle Textures tab: New texture, the white-dot splash image sequence, Auto Refresh on, Mapping Coordinates UV. Influence: untick Time, tick Density.

Use when: you fake a 3D splash with 2D cards that each have a different rotation phase and scale.
Pitfalls: the viewport does not refresh the sequence per frame, so click Refresh in the texture panel (renders are fine). For alpha artefacts, untick Film > Transparent and set Light Paths > Max Bounces > Transparency to 64.
Check: verified [17:34 Transparency 64, Total 12, Diffuse 4, Glossy 4, Transmission 12, Volume 0, 17:08 count]. Fac 0.2 versus 0.22 is unverified.

**Rain Kit (Jepe, free).** A Geometry Nodes rain and splash add-on. Notes come from frames only. It was not downloaded because it sits behind an email form.

Steps: File > Append > rain_generator.blend > Collection > Rain Kit. It holds Droplet, Rain Splash and Rain Zone. Select Rain Zone > Modifiers > Geometry Nodes "Rain Zone". Droplet: Amount 3247, Scale 0.170, Fall Speed 0.500, Instance Droplet. Zone: Size X 8.550, Y 11.940, Z 8.680, Tilt X 4.130, Tilt Y 0.000, Outline on. Play the animation.
Splashes by weight: Shift+A > Mesh > Plane, scale, Ctrl+A > Scale. Add Modifier > Geometry Nodes > Rain Splash (Density 1.000, Z Limit 0.000, Drops/Splash 4, Power 1.000, Speed 0.700, Droplet Radius 0.019). Edit Mode, right-click > Subdivide, Number of Cuts 60. Vertex Groups: add "Density", set the modifier's Vertex Group to it. Weight Paint with Draw, weight 1.000, strength 1.000.
Use when: you raise Amount about 10x for heavy rain, and tilt slants it. The plane needs dense geometry or the stroke is blocky.
Check: verified [0:46, 1:10, 1:19]. Blender version and brush size unverified. In 5.x the modifier panel may differ.

## Buildings from photos

**Block the street, then light it early.**

Steps: block buildings with extruded boxes and edge loops. Decide the camera view. Add a point light in a doorway or alley and a night HDR at the same time.
Use when: you fix composition before texturing. Ian says to be lazy about detail.
Check: heard, unverified

**Facade photo by Cube Projection.**

Steps: select a building > New material > Base Color > Image Texture, load a facade photo. UV Editing workspace, load the image. Select all faces, U > Cube Projection. Move UVs until the photo lines up with the model. Back in modelling, add edge loops and extrude pieces in or out.
Pitfall: re-project stretched faces with U > Project From View, then line them up. The facade photos came from textures.com (free tier, not CC0, terms unverified). Use CC0 photos from Poly Haven or ambientCG textures when you can.
Check: verified [0:12, 0:16]

**Pop out details with Knife and Inset.**

Steps: K Knife to trace the shape on the facade. I Inset (Boundary on, Offset Even on) for panes, then extrude in or out. Offset random edge loops and vertices so nothing is perfectly straight.
Check: verified [0:27 panel]. The thickness value is unreadable, unverified.

**Window material.**

Steps: select the pane faces > New material "windows" > Assign. Image Texture colour into a Translucent BSDF into Material Output Surface (Glossy is the other option). Add point lights in windows if you want.
Use when: you want glowing windows without modelling interiors.
Check: verified [0:42 node link]. The Alpha use at 0:39 is unverified.

**Straighten crooked UVs with UV Squares (free add-on).**

Steps: enable the add-on in Preferences. In the UV Editor select the islands and use "To Grid By Shape". Other buttons: Snap to Axis, Snap with Equal Distance, To Square Grid, Rip Vertex, Rip Faces, Snap to Closest Unselected, V Join Stitch, I Toggle Islands. Do the same for the street unwrap.
Pitfall: its packaging for the 4.2+ Extensions platform is unverified.
Check: verified [0:45 to 0:50]

## Water

**Water as a second plane.** Transparent turquoise water with a fine ripple bump. Cycles.

Steps: duplicate the terrain plane at the same scale and move it up to sit in the canyon. New material "Water". Principled BSDF: Transmission Weight [Transmission] 1.0, Roughness 0.05, Specular IOR Level [Specular] 0.1, Base Color azure or cyan, IOR 1.450. Bump node Strength 0.35, Height from Noise Texture (3D, fBM, Scale 200, Detail 15, Lacunarity 2.0) [Musgrave Dimension 1.0]. Volume socket: Emission shader of the same colour (lighter green) at Strength 0.100.
Use when: the fog cube and sun are there to sell it. Transmission is heavy to render.
Pitfall: the video's Specular 0.077 became 0.100 later, so use 0.1. Specular IOR Level has a different scale (default 0.5), so compare by eye.
Check: verified [5:42, 6:16, 7:07]

**Ocean modifier with a foam mask.** Animated waves with foam driven from the modifier's own data layer. No add-on.

Steps: Add a plane, scale up. Add Modifier > Physics > Ocean (in the Generate group in older builds). Resolution Viewport to what the machine handles (frame: Viewport 30, Render 7), any Random Seed. Waves: Scale 3. Foam: tick Foam, Data Layer name `Ocean`, Coverage 0.2. Material: Principled BSDF and an Emission into an Add Shader into Material Output Surface. Attribute node (Type Geometry, Name `Ocean`) into a Color Ramp Fac into the Emission Color. Principled Base Color dark blue, Transmission Weight [Transmission] 1.0. The Color Ramp sets how much foam shows. Animate: hover Time in the modifier and press I, move the timeline, change Time, press I again.
Use when: a cheap animated sea with white caps. Choppiness raises sharp crests, Scale raises the swell, Wind Velocity down gives ripples.
Pitfalls: the Attribute name must match the Data Layer name exactly. The foam value `Time` for natural motion was heard as both 5 and 6 over 120 frames, so tune by eye. The `~/workspace/custom-skills/video/creator-generalist/references/upstream/plugins/3d-generalist/skills/use-3d-software/references/effects-fx.md` entry has more modifier values.
Check: verified [frames 00:12, 00:30: Scale 3.000, Foam on, Data Layer Ocean, Coverage 0.200, Attribute and Color Ramp wired]. `OCEAN` modifier exists in 5.2.

## Camera and rendering

**Depth of field with a focus empty.**

Steps: Add > Empty, move it to the subject, rename "focus". Camera properties > Depth of Field > Focus Object = focus. Aperture Type Radius, Size 0.04 m, Blades 20. Switch to rendered view and adjust Size until the blur looks right.
Use when: you want blur to hide detail on the floor. One build used a "Focus Master" empty (f-stop values not readable).
Check: verified [12:38]

**Low rain camera with pentagon bokeh.**

Steps: second camera near the ground: Focal Length 80 mm, Depth of Field on, Focus Distance 1.8 m, Aperture Blades 5 for pentagon bokeh (with a small f-stop). HDR strength 0.25. Motion Blur on, shutter about 0.5 to 0.6 (Render > Motion Blur). Color Management: the video used Filmic with Look High Contrast, so use AgX with a contrast look in 5.x. Compositing: Render Layers > Filter > Denoise > Composite. Test with 128 render samples and 32 viewport samples. The final was said to be about 1000 samples.
Pitfall: Film > Transparent must be off for the final or the splash cards break.
Check: verified [18:30, 17:34, 18:48 Film Transparent off]. The Look High Contrast and the 1000 samples are heard, unverified.

**Second camera with markers.**

Steps: copy the camera. In the Timeline with the camera selected press Ctrl+B (Bind Camera to Markers) at the first position, jump to the second frame range, press Ctrl+B again. Delete the copy's keyframes and change its angle.
Check: heard, 7:36 to 7:46 sheets. The DoF values are unverified. The 5.x keymap is unverified.

**Final render settings used by the grass and tunnel videos.**

Steps: Cycles, Device GPU Compute, viewport Noise Threshold 0.1, Max Samples 1024 viewport, 128 final. Output 1920 x 1080 at 100%, 30 fps, PNG, RGBA, Depth 8, Compression 15%. F12.
Steps: 1920 x 1080, 24 fps, PNG RGBA, 128 samples on the GPU while working, 500 final (spoken), denoising on, "maybe 1000 if still noisy".
Check: verified [14:30, 13:08 and 11:50]. The 128 final samples and 500 are heard, unverified.

**Handheld camera.** The free Camera Shakify add-on (EatTheFuture, GitHub) adds handheld motion. One build used a top-down camera with a raised Dicing Scale to keep render time sane.
Check: unverified (listed in the description, "CameraShakify.v2" seen in the Outliner)

## Tips and tricks

- Fake detail with ground fog: it hides weak grass in a client scene (heard).
- Cheat the camera angle and scatter far less geometry (heard).
- Use premade assets instead of modelling or scanning everything (heard).
- Trees raise the ground they grow on. Lift the terrain under them (heard).
- While you work, keep children low and the Render Preview on, then return to 100% (heard).
- Black-and-white grading suits fog scenes (heard).
- In Photoshop or Resolve, Screen or Color Dodge for fog cards, then curves (heard).
- A fake EEVEE volume with a light flare comes from a Gleb Alexandrov tutorial (heard, node tree never shown).
- Link materials between planes: select the new one, Shift+click the textured one, Ctrl+L > Link Materials (verified at 5:00).
- Weight Paint a vertex group to place splashes or grass, and subdivide the plane first (verified at 1:19).
- Hide fluid helper objects by unticking Show in Renders and Show in Viewport (heard).
- Photos that do not look like photos: break up straight lines with small random edge and vertex offsets (heard).
- Add a story prop (a swing, a figure) to a quick nature scene (heard).
- Hotkeys: Ctrl+A apply, Ctrl+T Node Wrangler texture setup, Shift+A add, V keyframe handle type, Ctrl+Shift+B bevel vertices, Shift+D duplicate, Ctrl+Alt+Numpad 0 camera to view, Ctrl+B bind camera to markers, O proportional editing.

## Real terrain and cities as GLB

- **Real city blocks**: [codepawl/plateau-city-glb](https://huggingface.co/datasets/codepawl/plateau-city-glb) has 797 Japanese city tiles from PLATEAU (CC BY 4.0) with a [viewer](https://huggingface.co/spaces/codepawl/plateau-city-glb-viewer) to pick tiles. Import the `engine/` tier into Blender, then add fog, scatter and lighting from the main `environments.md`.
- **Real terrain**: [codepawl/mars-hirise-terrain](https://huggingface.co/datasets/codepawl/mars-hirise-terrain) has 320 Mars HiRISE tiles ([viewer](https://huggingface.co/spaces/codepawl/mars-hirise-terrain-viewer)). Credit NASA/JPL/University of Arizona as the card says. Recolour and scatter rocks on it for any desert or alien landscape.
- More free GLB packs (props, scans, robots, anatomy, mocap): the CodePawl table in the `3d-generalist` asset reference, or https://huggingface.co/codepawl.
