# Fog, volumes and cheap backgrounds — full steps

Detail for `lighting-render-and-gn-recipes.md`. Checked against Blender 5.2: routes use 5.2 names, older names after "was". `(heard)` = no value seen on a frame; `untested` = route only inferred.

## Fog and volumes

**Cheaper camera-only volume**: a real volume without the cost of tracing its bounces.
- Steps: cube around the scene. Principled Volume (Density 0.003, teal) into the Volume input of a Mix Shader; Light Path > Is Camera Ray as the Factor; Transparent BSDF in the other slot.
  Object Properties > Visibility > Ray Visibility: leave only Shadow on. Render Properties > Light Paths: Transmission, Volume and Transparent bounces 2. He measured
  42 s normal, 27.5 s no volume, about 15 percent of the volume cost saved.
- Principle: stop the volume from tracing bounce rays.
- Pitfall or use when: the existing fog entry in environments.md covers the basic Is Camera Ray fog; this adds the bounce and ray-visibility settings.

**Array-sphere fake fog**: translucent shells instead of a volume (adds 2 to 3 s).
- Steps: 3D cursor at the focal point; UV Sphere big enough to contain the camera, Ctrl+1, Shade Smooth, name it. Array modifier: Relative Offset off, Object Offset with an Empty at the cursor; scale the Empty to grow the spheres outward; Count 2. Material: Principled, Specular 0, Roughness high, Alpha 0.05 to 0.1 and a colour.
- Principle: stacked translucent shells accumulate density with distance.
- Pitfall or use when: no light shafts.

**Camera-parented plane fog**: layered translucent planes, camera rays only.
- Steps: select the camera, Shift+S > Cursor to Selected, Shift+A > Plane, R 90 on X, Ctrl+A apply rotation, name it, move it forward, Ctrl+P > Object (Keep Transform) to the camera. Edit mode S 100. Array modifier: Relative Offset off,
  Constant Offset on, Y about 10 m, raise Count. Material Principled, Alpha near 0.05; Noise Texture > Color Ramp > Alpha to break it up. Object Properties > Visibility: untick everything except Camera.
- Principle: density accumulates with distance like fog at a fraction of volume cost.
- Other tools: layered alpha planes are the classic real-time fake fog; three.js FogExp2 or sprites.

**Gradient fake fog in emission**: colour-only atmospheric perspective.
- Steps: on the shared rock or wall material: Texture Coordinate > Mapping (Rotation Z -90) > Gradient Texture (Linear) > Color Ramp (four stops, dark teal to light cyan, Constant interpolation as shown) > Emission. Share the one material across the set.
- Principle: colour depends only on distance along the gradient axis; no volume cost.
- Other tools: a world-space gradient into an unlit colour is trivial in a three.js ShaderMaterial. Untested.
- Pitfall or use when: gradient is in object space; rotate the Mapping to the cave direction.

**Mist pass haze and underwater mix**: depth fog in the compositor, adds about 1 s.
- Steps: View Layer > Passes > Data > Mist (also Z for DOF). World Properties > Mist Pass: Start 5 m, Depth 800 m, Falloff Quadratic for a landscape. Compositor: Mist > Color Ramp (crush it, pull the white end down if too thick) >
  Mix Factor; image in the top slot, fog colour in the bottom slot (Alpha Over below to place a colour behind). Underwater: blue fog colour, optional box with Volume Scatter driven by stretched noise for light streaks, free dust footage in a Mix set to Multiply.
  The pass depends on camera distance, so animate Start and Depth if the camera moves a lot. Measured cost: about 1 s on a 27 s scene.
- Principle: fog is a depth-based composite, so it is cheap and exactly art-directable.
- Other tools: three.js FogExp2 or a depth post pass; Unreal Exponential Height Fog.
- Pitfall or use when: no light shafts. Also covered more briefly in environments.md "Mist pass compositing".

**Light-ray node group and ground fog**: low-density blue volume and streaks from stretched noise.
- Steps: general fog: cube from camera to far sky, Principled Volume, blue, Density 0.002. Ground fog: thin box above the ground, brighter, density from Noise Texture > Color Ramp (small noise for fog-free pockets). Rays group: Mapping (Point, Rotation Y -11.9) > Noise Texture (2D, Roughness 0.5) >
  Color Ramp (RGB, Linear, stop 0.594) > Multiply; second Color Ramp (Ease, stop 0.218) fed by Layer Weight Fresnel (Blend 0.600); Mix (Color, Multiply, Factor 1.0) into Emission Strength.
- Principle: a low-density volume gives depth falloff; stretched noise gives streaks.
- Pitfall or use when: Cycles volumes are noisy; keep density very low.

**Cone light ray**: god rays in one cone object, no scene-wide fog. Eevee and Cycles.
- Steps: new object with a Geometry Nodes group "Light Ray". Cone primitive, Vertices 16; expose Radius Top, Radius Bottom, Depth and rename them Source Radius, End Radius, Length in the group panel. Pivot at the top: Cone > Bounding Box (Use Radius) > Max > Separate XYZ Z > Multiply -1 >
  Combine XYZ Z > Transform Geometry Translation. A Linear Gizmo node each (three; Value into Source Radius, End Radius, Length; End Radius gizmo Position at Z = Length x -1), Joined with the result so they show. Set Material before the Transform.
  Shader: delete the Principled BSDF, Principled Volume into Material Output Volume (turn the world off while working). Texture Coordinate Generated > Separate XYZ; X-0.5 and Y-0.5; Z: 1 minus Z, then Maximum 0.025; X and Y divided by that Z > Combine XYZ >
  Vector Math Multiply (2.2, 2.2, 1) > Noise Texture (4D, W animates, Detail 2, Distortion 0.2) > Color Ramp (white stop at 0.52) > Multiply 0.075 into Density; the same ramp Color times 0.5 into Emission Strength. Ctrl+G the group with Animation, Scale, Color, Emission Strength inputs.
  Optional falloff: Gradient Texture Linear from Generated Z > Color Ramp > Mix (Multiply).
- Principle: dividing X and Y by Z squeezes the noise to a point at the top and stretches it down the cone, a perspective of one noise field.
- Other tools: cone mesh with a custom additive shader in three.js or Unreal. Untested.
- Related: a cheaper cone with no volume at all (stretched cylinder, emission and faded alpha, Layer Weight edge fade) is "Fake god rays with a cone card" in `environments.md`; it was rebuilt in EEVEE 5.2.2.
- Pitfall or use when: Emission colour overrides base colour unless both are linked.

**Mesh-to-volume fog with falloff**: ground fog Blender's world lacks.
- Steps: a Fog_GN object with a Geometry Nodes modifier. Chain: Object Info (Relative) of the objects in a Fog Object collection > Mesh to Volume (Resolution: Amount, Density 2, Voxel Amount 64, Exterior Band 0.1, Interior Band 0.2, Fill Volume on) > Set Material. Modifier inputs: Density 0.030, Noise Amount 1, Noise Contrast Min 0.25, Max 1,
  Linear Falloff, Spherical Falloff. Spherical: scale an Empty to the fade radius. Gradient: Spherical 0, raise Linear Falloff along a gradient Empty.
- Principle: mesh to volume gives a cheap fog box; Empties give falloff positions.
- Pitfall or use when: spherical radius at max hides the fog until the control Empty is scaled. Part of a paid pack (see Add-ons in `lighting-render-gn-workflow-addons.md`).

## Cheap backgrounds

**Baked 2D asset with a normal map**: a flat cut-out that still reacts to light.
- Steps: orthographic camera, flat grey world. Render with Film > Transparent, save as base colour. Switch the engine to Workbench, Lighting MatCap, pick the Normal matcap, F12, save as the normal map. File > Import > Images as Planes for both; set the normal image Color Space Non-Color; Image Color > Normal Map > Principled Normal; raise Roughness, add a light. (heard)
- Principle: a camera-space normals matcap render is a screen-space normal map.
- Other tools: three.js MeshStandardMaterial with map plus normalMap on a billboard plane.
- Pitfall or use when: only valid while the plane faces the camera; pair with the LOD face-camera rotation. Works for trees, clouds, hills, dust, stock-footage steam.

**Distance LOD swap (3D near, 2D far)**: geometry nodes pick the tree version by camera distance.
- Steps: Distribute Points on Faces (Poisson Disk, Distance Min 0, Density Max 1.0, Factor 0.25). Instance on Points twice ("3D Tree", "2D Tree" from Object Info, Original), both Joined with the ground. LOD: Active Camera > Object Info Location minus Position (Vector Math Subtract) > Length > Multiply -1 > Add 19.1 (the switch distance in metres, scene specific) into the 3D Selection; the same value times -1 into the 2D Selection.
  Face camera: camera location minus Position > Vector Math Multiply (1, 1, 0) > Align Rotation to Vector (was Align Euler to Vector; Axis Y, Factor 1.0) into the 2D instance Rotation.
- Principle: distance becomes a float used as a boolean selection; Multiply (1,1,0) keeps cards upright.
- Other tools: THREE.LOD, Unity LOD Group, Unreal LOD, Godot visibility ranges.
- Pitfall or use when: single-camera shots only.

**Camera culling**: skip what the camera cannot see.
- Steps: Cycles: Render properties > Simplify > Culling > Camera Culling on, Distance about 0.1 so edge shadows do not pop; per object Object properties > Visibility > Culling > Use Camera Cull (Alt-tick to set on all selected). Only shows in Rendered shading. (heard)
  For heavy geometry-node forests: a node group "CULLING" with a Boolean output feeds the Selection of every Instance on Points; inside it raycasts to a plane in front of the camera (setup from a Polycount tutorial; inner nodes not seen).
- Principle: instances that hit the camera frustum plane stay, the rest are deleted.
- Pitfall or use when: Camera Culling does not help dense geometry-node systems; unverified in 5.2.

**Mist depth map as a displaced plane**: a rendered background re-used with real parallax; no denoise shimmer.
- Steps: View Layer > Passes > Data: Combined, Z, Mist, Denoising Data; render a still. Compositor: Mist > Normalize > Viewer or File Output; save colour and depth. New scene: Plane subdivided about 120 times. Material: colour into Emission; depth image > Color Ramp > Invert > Displacement (Midlevel 0.5, Scale 1, Object Space) > Material Output Displacement.
  Material Settings > Displacement = Displacement and Bump. Subdivision Surface modifier: Simple, tick Adaptive Subdivision (Dicing Scale 1.0).
- Principle: camera depth drives displacement, so a flat render gets parallax for small camera moves.
- Other tools: three.js displacementMap on a dense plane. Untested.
- Pitfall or use when: breaks with large camera moves; adaptive subdivision may sit elsewhere in 5.2, check the manual.

**Camera projection mapping**: rough 3D set from one image, camera can move.
- Steps: Camera data > Background Images, add the image, match render resolution. Through the camera (Numpad 0), block in a ground plane, back wall and boxes over the buildings, rotated slightly on X. Ctrl+J into one object, Edit Mode, A, U > Project From View. Material: Image Texture (same image, Extension Clip) > Base Color, via Texture Coordinate UV > Mapping. Tweak UVs. DOF with a focus object.
- Principle: UVs projected from the camera re-project the photo exactly; a nearby camera sees the geometry's parallax.
- Other tools: projective texture or camera projection in Fusion, Nuke, Unreal decals. Untested.
- Pitfall or use when: stretching at grazing angles.

**Decimate, photo cut-outs and flat photo displacement**: smaller backgrounds.
- Steps: Decimate: Ctrl+J all tree pieces, Decimate Collapse Ratio 0.25, apply, repeat (fewer crashes); hide leaf planes first. Photo cut-out: Images as Planes, Edit Mode, Knife (K) around windows and doors, extrude the parts. Flat photo displacement: depth map (Photoshop Neural Filters, or a free web depth tool), Image Texture > Base Color, depth > Displacement,
  Subdivision with Adaptive Subdivision Simple. (heard for the last two)
- Principle: the photo carries detail, geometry only needs big depth steps.
- Pitfall or use when: background only.
