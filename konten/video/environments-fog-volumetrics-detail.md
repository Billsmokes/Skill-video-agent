# Fog and volumetrics — full recipes

Detail for `environments.md` (Blender environments). Exact steps and values for fog boxes, ground fog, god rays (volume and cone card), dust, clouds, fog cards, mist pass and volume render settings. Open when building fog, shafts, dust or clouds.

Conventions from the main file apply: Blender 5.x name first, old name in brackets; free routes first, paid marked; `Check: verified` means the value was read on screen in the source video, `Check: unverified` means heard only or not shown. Values from older Blender versions are starting points — tune by eye.

## Fog and volumetrics

**Global fog box with Principled Volume.** One cube around the scene gives mist, haze and shafts. Cycles.

Steps: Add > Mesh > Cube and scale it to cover the scene. Display As Wire or Bounds if it blocks the view. New material, delete the Principled BSDF, Shift+A > Shader > Principled Volume, connect Volume to Material Output Volume. Start values: Density 0.05, Anisotropy 0.585, Absorption Color black, Emission Strength 0, Blackbody 0, Temperature 1000. A denser look: Density 0.16, Anisotropy -0.633, Emission Strength 0.03 with a pale cyan Emission Color. tunnel render used Density 0.1 with Anisotropy and colour near default.
Use when: you want atmosphere. Anisotropy is forward scatter when positive (strong shafts toward the sun) and back scatter when negative.
Pitfalls: a bigger box means less effect per unit length. Applying scale does nothing to density. The camera inside or outside the box makes no difference. The World Volume socket does not light the same way with an HDRI and Sun (the creator says the world route ignores them), so the box is preferred. Volume renders are heavy.
Edge check (the user, 2026-11-08): a fog box that ends inside the frame shows as a hard band with clear sky above it. That happens when a camera rises above its top or looks past its side, and a metro shot cranes from 1.7 m to 11 m. Make the box larger than every camera view in the shot. Fade its density to zero toward the top and sides with the height gradient below. Check a still from the highest and widest camera position for a line at the fog edge.
Check: verified [5:10, 6:26, 11:36]. The world-versus-box claim is heard [6:39].

**Volume Scatter fog (minimal god rays).** The fastest fog setup.

Steps: Shift+D the cube and scale it up. Material > New, delete the Principled BSDF. Add a Volume Scatter shader, connect Volume to Material Output Volume. Density 0.1, Anisotropy 0.9.
Use when: you pair it with a low Sun and objects between the sun and the camera. See "God rays with a low Sun" below.
Check: verified [0:51]

**Basic fog with Light Path, Is Camera Ray.** A volume that shows only to the camera. Build it from plain nodes.

Steps: cube scaled to enclose the scene. Inside a node group "fog_basic" with inputs Fog Color (white), Fog Thick 0.010 (first set to 0.1), Anisotrop 0.850. Light Path > Is Camera Ray and the thickness go into a Math Multiply node. Its output feeds a Volume Scatter Density. Anisotropy and Color come from the inputs. Volume output goes to Material Output Volume.
Use when: you want thick fog in the shot. Thick fog is very noisy in the viewport, so look through the camera and use the denoiser. Test in Cycles first. Whether the Is Camera Ray trick works in EEVEE is unknown.
Check: verified [5:45, 7:04 values]. The group's inside is from speech and sheets, unverified.

**Height fog with a gradient.** Fog denser near the ground. It also hides seams where volume boxes overlap.

Steps: Principled Volume (Density 0.15, Anisotropy 0.881). Drive Density with Gradient Texture (Linear) > Color Ramp (Ease interpolation, stop about 0.773). Feed a Texture Coordinate (Object or Generated) into the gradient so the ramp runs along the box's Z.
Use when: overlapping background boxes.
Check: verified [9:10]. The Texture Coordinate type is unverified.

**EEVEE ground fog from emission only.** A flat box of fog on a forest floor, broken up by noise, with no Volume Scatter and no density. The engine is inferred as EEVEE from the title "Real Time Ground Fog". Render Properties is never shown, so the engine is unverified. The video is Blender 2.90.

Steps:
1. Add a cube, squash it in Z to just cover the ground area, Ctrl+A > Scale.
2. Shading workspace, delete the default nodes. Shift+A > Shader > Principled Volume, link Volume to Material Output Volume.
3. Principled Volume: Density 0.000, Anisotropy 0.000, Absorption Color black, Emission Color white, Temperature 1000, Blackbody Intensity 0.000. Only Emission Strength is driven.
4. Shift+A > Converter > Color Ramp, link Color to Emission Strength. Linear, RGB, stop 0 black, stop 1 white.
5. Noise Texture: 4D, W 1.320, Scale 1.000, Detail 2.000, Roughness 0.500, Distortion 0.000. Link its Fac to the Color Ramp Fac. Node Wrangler Ctrl+T adds Texture Coordinate and Mapping. Use the Object output into Mapping Vector.
6. Gradient Texture (Linear), Vector from Mapping. Mapping Type Point, rotation Y -90 so the gradient rises along Z (bottom is fog, top is clear).
7. Mix (Color, Blend Mix, Clamp off) [Mix RGB]: A is Noise Color, B is Gradient Color, Factor 0.276. Output to Color Ramp Fac.
8. Final tweaks: Color Ramp black stop Position 0.484, Mapping Location X -0.35 m.

Rebuild notes (Blender 5.2.2 EEVEE `BLENDER_EEVEE`, measured 2026-11-07, a stand-in forest of 0.28 m trunks 14 m tall, HDRI `kiara_1_dawn_2k` Strength 2.0, Mapping Z rotation 0, AgX):
- Units are metres, scene scale 1. The Gradient reads raw Object coordinates (Mapping Point, Rotation Y -90 gives gradient = -Z, clamped 0 to 1), so a box about 2.4 m tall (Z 0 to 2.4, centre at 1.2) gives fog that fades by half height. At 0.1 or 0.05 scale the gradient spans only 0.1 and the fog vanished at the last step. Emission adds up along the whole ray (Density 0), so a long view through a 32 x 36 m box is bright.
- Mix (Color) sockets by index: A (Noise Color) is `inputs[6]`, B (Gradient Color) is `inputs[7]`, Result is `outputs[2]`. Emission Strength is the ramp output itself (0 to 1), no extra value.
- Steps 2 to 7 gave a bright white wash up to the box top, like the video at 4:15. Step 8 as written (black stop 0.484) left no fog in this scene. Black stop 0.38 gave ground wisps like the final frame at 4:40, 0.30 a thicker bank. The exact 0.484 depends on the noise and box of the original file (not shown), so tune the black stop until the wisps read.

Use when: you want to hide a weak ground or add mood. A lowered cube alone gives a flat top, and the gradient plus noise mix avoids it. Animate by changing the noise W.
Pitfalls: match the scene around the fog before judging it. The video lights it with the HDRI `kiara_1_dawn_4k` at
Strength 2.000 (Poly Haven, CC0). Under a near-black world or in Cycles the same box reads as a flat white slab, which
is how a one-pass rebuild failed. Build the tweaks last and compare each step with the video frame at that second.
In EEVEE (4.2+) volumes use Render Properties > Volumes (Resolution, Steps, Max Depth). This entry was not re-tested in 5.x. The Emission Strength value and the cube dimensions are never shown. The black-stop colour test (HSV 0, 0, 0.290) was an experiment and returned to black.
Check: verified [frames 1:50, 4:15, 4:16, 4:25, Mix Factor 0.276]. Emission Strength, cube size and engine: unverified.

**Noise-broken fog for a Cycles landscape.** Fog with patches, tinted yellow-orange.

Steps: cube over the scene, material "Volumetrics". Noise Texture (Scale 5, Detail 2, Roughness 0.5) and a second Noise Texture (3D, fBM, Scale 5, Detail 2) [Musgrave] into Mix (Factor 0.2) > Math Divide by 10 > Volume Scatter Density. Color yellow-orange, Anisotropy 0.9. A test frame had Density 0.010 with no Divide.
Pitfall: Light Paths Max Bounces was 32, which strongly raises render time.
Check: verified [9:00, 9:30]

**Localized fog boxes.** Small volume cubes for pockets of mist.

Steps: separate cubes, each with its own Principled Volume or Volume Scatter. Keep them in a Localized Fog collection and the big one in a Globalized Fog collection. For god rays through a window, match a box to the window opening.
Use when: you overlap boxes with a gradient density to hide edges.
Check: verified [1:22 to 1:32 collections]. The god-ray box is heard.

**Cloud shader and VDB clouds.** Puffy volumes for clouds and fog.

Steps (VDB): import a VDB object with Principled Volume Density 1.700, Density Attribute "density", Anisotropy 0.531, Emission Strength 0, Blackbody Intensity 0, Temperature 1000, Temperature Attribute "temperature". For fire, raise Blackbody Intensity above 0. Import via File > Import > OpenVDB or Add > Volume > Volume Open Sequence.
Steps (procedural): BlenderKit free "Simple Procedural Cloud" material on a cube (seen: Cloud Dimensions 1.5, 0.7, 1.0, Noise Scale 1.5, Noise Detail 16, Density 2.0, Visual Location X 0.12, Size 0.43). Lower Density a lot for fog.
Pitfall: the creator called Blender's own smoke sim "a waste of 4 days". Use JangaFX free VDBs instead.
Check: verified [12:04, 13:58]

**Fake god rays with a cone card (no volume).** A long cone lit by emission and faded alpha, aligned to the light. No volume render time and no light spill. Cycles or EEVEE.

Steps:
1. Add a Cylinder, stretch it long, scale the top face down and the bottom face up. Put the narrow end at the light and align the axis with the light so the real shadows still fall inside the shaft. Object Properties > Visibility > Ray Visibility: turn Shadow off so the cone does not shade the scene.
2. Material (Principled BSDF). Texture Coordinate Generated > Noise Texture (3D, fBM, Normalize on, Scale 5.0, Detail 2.0, Roughness 0.5, Distortion 0) Color into a Mix node (Color, Multiply, Clamp Factor on, Factor 1.0) A. Texture Coordinate > Separate XYZ Z > Color Ramp (Ease, three stops, last at Position 1.000, white to black) into the same Mix B.
3. That Result goes into a second Mix (Multiply) A. Layer Weight (Blend 0.9) Facing > Invert Color (Fac 1.0) into its B. The second Result goes into the Principled Alpha.
4. Principled: Base Color white, Roughness 0.5, IOR 1.5, Emission Color light blue, Emission Strength 3.0.
Use when: shafts at almost no render cost, in a viewport that cannot afford a Volume Scatter box.
Pitfalls: the Texture Coordinate output is hard to read in the frame (Generated Z is the likely height fade, unverified). The Color Ramp middle stop is about 0.5. With the narrow end up, white-to-black on Generated Z (Z 0 is the wide end) makes the wide end brightest, as in the video. Layer Weight Facing and the Invert fade the silhouette edges, which is what makes it read as light.
Rebuild (Blender 5.2.2 EEVEE `BLENDER_EEVEE`, 64 samples, AgX, measured 2026-11-08): Alpha needs Material Settings > Render Method Blended (`material.surface_render_method = 'BLENDED'`) or it dithers. Mix (Color) sockets by index: A `inputs[6]`, B `inputs[7]`, Result `outputs[2]`. Cone 64 vertices, top radius 4 percent of the bottom, the cone's Z length equal to the light to floor distance. The build gave a soft blue-white shaft with feathered edges like the video's cone (bright wide end, faded top). The noise streaks were faint (fBM Color sits near 0.5, low contrast): to get visible streaks, steepen a Color Ramp after the noise (not in the video). The shaft is solid where it meets the floor, so end the cone just above the floor or add a second ramp that fades the wide end.
Check: verified [frame 04:55 for the node values]; rebuilt in 5.2.2. The Generated versus Normal split of the Texture Coordinate link is unverified. See also the GN "Cone light ray" in `~/workspace/custom-skills/video/creator-generalist/references/upstream/plugins/3d-generalist/skills/use-3d-software/references/lighting-render-and-gn-recipes.md`, a volume-shader version.

**Dust specks with a particle system.** Almost still, depth-of-field-blurred dust through the whole frame. Legacy particles still ship in 5.2. For dust that stays in a light beam, use the geometry nodes version in `~/workspace/custom-skills/video/creator-generalist/references/upstream/plugins/3d-generalist/skills/use-3d-software/references/geometry-nodes.md` ("Dust motes in a sunbeam").

Steps: Add a cube and scale it over the scene. Particles tab > New (Emitter). Object Properties > Viewport Display > Display As Bounds. Frame Start 1, Lifetime very high, Emission Source Volume (default Face). Field Weights Gravity 0. Velocity Normal 0, then raise Randomize until they barely move (a little gravity if they should fall slowly). Make an Icosphere (Subdivisions 2) with a Translucent BSDF, hide it off-screen. Particles > Render > Render As Object, Instance Object = the icosphere, small Scale and Scale Randomness. Children Simple: Display Amount low, Render Amount high. Give the emitter cube a transparent or volume material. Camera > Depth of Field on.
Pitfalls: the scale, child count and brightness are not given in the video, so tune by eye. Velocity Normal defaults to 1 m/s, which scatters the dust unless it is zeroed.
Check: verified [frame 00:58: Velocity panel at defaults, Field Weights Gravity 0.000]. Properties `emit_from`, `render_type`, `child_type`, `normal_factor`, `factor_random` exist in 5.2.

**Volume clouds from metaballs.** A cloud shape you can move, with texture-driven edges.

Steps: Add > Metaball, duplicate several into a cloud shape. Convert one to a mesh (Object > Convert > Mesh in 5.2; the video said "visual geometry to mesh"). Add > Volume > Empty, select it, Modifier Mesh to Volume with Object = the metaball. Hide the metaball from viewport and render. Voxel Amount: higher is better (frame shows the default 32, Density 1.0, Fill Volume on, Exterior Band Width 0.1). Add a Volume Displace modifier, press New, in Texture properties set Type to Clouds, tune the texture and the modifier. Light it with an HDRI and a Spot light. To move the cloud, unhide the metaballs and move them.
Pitfall: the metaball conversion route is unverified in 5.2.
Check: verified [frame 00:22: Mesh to Volume panel]. `MESH_TO_VOLUME`, `VOLUME_DISPLACE` and Texture Type Clouds exist in 5.2.

**Geometry nodes environment scenes.** Dust motes in a sunbeam, a footpath carved by a curve, a forest that avoids cliffs and follows a painted mask, random lit windows, and a snow layer on every up-facing surface are full entries in `~/workspace/custom-skills/video/creator-generalist/references/upstream/plugins/3d-generalist/skills/use-3d-software/references/geometry-nodes.md` ("Environment scenes"), each with the values read from the frame.

**Fog cards (2D fog footage on planes).** Cheap pre-rendered smoke drifting through the scene.

Steps: Add > Image > Images as Planes with fog footage. Keep the planes facing the camera with a Track To constraint. Use Emission and Alpha, or a Screen blend. In the demo the planes sit in a "2d smoke" collection, dragged and rotated with G and D around the actor.
Use when: you need fast fog. It works only from the original camera angle.
Check: verified [12:44 menu, 12:56 collection]. The Emission and Alpha wiring was never shown, unverified.

**Shaped sunlight with a noise-alpha plane.** A plane between the sun and the fog breaks the light into shafts.

Steps: add a plane in front of the sun, new material, Principled BSDF with Alpha from Noise Texture > Color Ramp (first stop 0.200, then a stop at 1). Noise Scale 4.6 or 8.1, Detail 2, Roughness 0.5. The Sun shines through the clear parts. Thicker fog and a view toward the sun give clear god rays.
Pitfall: in EEVEE alpha is a stochastic mask, so test it there.
Check: verified [6:28 Ramp 0.200]. Noise Scale 4.6 versus 8.1 is unverified.

**God rays with a low Sun and sky texture.** Shafts through gaps between objects.

Steps: floor and cubes. World > Sky Texture, Nishita [Single or Multiple Scattering in 5.x], Sun Disc on, Sun Size 0.545, Sun Intensity 1.0, Sun Elevation 15 (animated to 5), Sun Rotation 0. Render Properties > Film > Exposure 0.10 (`scene.cycles.film_exposure`, a multiplier). Add the Volume Scatter box (60 x 60 x 20 m was enough). Move small cubes into the sun path to find the shaft angle. View in Cycles rendered mode.
Rebuild (5.2.2 Cycles, 64 samples, AgX, measured 2026-11-07): with Exposure 0.10 and Elevation 5 the haze turned golden brown with a dark backlit cube like the video at 0:51. At Elevation 15 with no volume the scene is blown white (video 0:33). Sun azimuth and camera are not in the source: keep the camera looking toward the sun side, or the cube front is lit and the haze reads blue-grey. Elevation 15 plus the volume gave a dim blue haze, not the white of 0:33, so the 0:33 frame had no volume yet.
Use when: the low exposure stops the sun from blowing out. Anisotropy near 0.9 makes the shafts.
Check: verified [0:33, 0:58]

**Mist pass compositing.** Add fog in post with control.

Steps: View Layer Properties > Passes > Data: Mist. Optionally add Volume Direct and Volume Indirect. World Properties > Mist Pass: Start 5 m, Depth 500 m, Falloff Quadratic. Compositor: Render Layers Mist > Color Ramp (stop at 0.887) > Mix Screen (or Multiply) over Image > Composite. Denoise the Noisy Image.
Use when: you want to change fog density without re-rendering. In 5.x the compositor setup changed (no Use Nodes checkbox), so check before scripting.
Check: verified [7:58]

**Render settings for volumes.**

Steps: Light Paths > Max Bounces > Volume: default 0, set 1 for hazier fog. Render Properties > Volumes: Step Rate Render 1.0, Viewport 0.10 to 0.70, Max Steps 1024. A lower step rate gives more detail and a slower render (tested at 0.10 on clouds). Noise: Max Samples 35 viewport and 100 render, OpenImageDenoise, Denoising Data prefilter Accurate, Start Sample 35. For video, the free Super Image Denoiser add-on (Pidgeon Tools) removes flicker between frames. To render volumes separately, render the scene without volumes and the volume collection on its own, then mix with Screen or Add in the compositor (heard only).
Pitfall: volume bounces and low step rates raise render time. The step rate matters mostly for clouds and small boxes.
Check: verified [16:00 to 16:40, 12:04, 16:50, 9:10]. Separate render node details: unverified.
