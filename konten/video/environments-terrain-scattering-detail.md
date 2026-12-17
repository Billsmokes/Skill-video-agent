# Terrain and scattering — full recipes

Detail for `environments.md` (Blender environments). Exact steps and values for layered scenes, terrain and scattering. Open when building terrain or scattering plants/rocks/debris; the main environments.md has the route choice and key values.

Conventions from the main file apply: Blender 5.x name first, old name in brackets; free routes first, paid marked; `Check: verified` means the value was read on screen in the source video, `Check: unverified` means heard only or not shown. Values from older Blender versions are starting points — tune by eye.

## Build a scene in layers

**Three-layer environment.** Make a believable landscape with layers, not with detail in one layer.

Steps:
1. Big shapes: terrain, hills, large rocks and trees.
2. Mid layer: scatter several species of plants, rocks and debris at different sizes. Mask them into clumps.
3. Detail layer: ground cover, grass, leaves, sticks, wind, fog.
4. Far background: an HDRI or a photo card behind the scene instead of modelled hills.
5. Compare with a real reference after layer 2. Use PureRef (free, pay what you want) as the reference board.

Use when: any landscape, forest or meadow. The three scatter layers named are scattering, shapes and sizes, and movement. Even a still image gains from the movement layer.
Pitfall: the common rookie mistake is one type of grass. Use many sizes and species.
Check: verified [title cards 1:26 to 1:30, frames 6:48 and 7:35]

**Far background as an HDRI, not geometry.** In tunnel render, the mountains and pink sky are the "Kiara 1 Dawn" HDRI seen by the camera. The file has no image plane, photo card or backdrop mesh. The only Image Texture node is in the World.

Steps: see "HDRI sunset light" in `~/workspace/custom-skills/video/environments-light-rain-water-detail.md`. Rotate the HDRI so the sun side sits behind the subject.
Use when: you need depth without modelling. Depth of field hides the lack of detail.
Check: verified [frames 6:48, 7:35]

## Terrain

**Canyon terrain from one displaced plane (adaptive subdivision).** A huge plane becomes mountains at render time, with only 4 vertices in the mesh. Cycles only.

Steps:
1. Add > Mesh > Plane, scale about 50x, Ctrl+A > All Transforms.
2. Render Properties: Device GPU Compute, Feature Set Experimental.
3. Add a Subdivision Surface modifier, switch to Simple, tick Adaptive Subdivision. Dicing Scale 1.00 while testing, 0.50 for the final close shots (Final Scale Render 0.50 px, Viewport 4.00 px). Levels Viewport 1.
4. Material Properties > Settings > Surface > Displacement: Displacement and Bump.
5. Nodes: Texture Coordinate > Noise Texture (3D, Type fBM, Scale 4, Detail 15, Lacunarity 2.0, Roughness about 0.5) > Math Add (Value 0.25, Clamp off) > Math Multiply (Clamp on, the other input is the noise height) > Displacement node (Space Object, Height 20, Midlevel 0) > Material Output Displacement.
6. The Add lifts the values, so the Multiply keeps the shape only above the floor and flattens the valleys. A Color Ramp with two stops works "a little better" (Add value 0.24 in that variant).

Use when: wide landscapes seen from one camera. Height 20 with Midlevel 0 gave the canyon walls.
Pitfalls: extra nodes before the Displacement socket shift the whole geometry up. A larger Dicing Scale saves memory on far or top-down views. Test with Simple subdivision before adding adaptive detail. Check that adaptive subdivision is still under the Cycles Experimental feature set on your build.
Check: verified [1:45, 2:55, 3:36, 3:48, 4:16]. The videos' Musgrave values are mapped to Noise Texture by us. Dimension 1.0 has no direct Roughness equivalent, so tune by eye. A Dicing Scale of 10 for the final is heard only, unverified.

**Canyon strata colour.** Streaky orange and yellow rock from a stretched noise.

Steps: Texture Coordinate Object > Mapping (Type Point, Scale Z 25.0) > Noise Texture (Scale 1.0, Detail 2.0, Roughness 0.5) > Mix (Color, Mix, Clamp Factor on, Factor 0.5, A peach-orange, B pale cream) > Hue/Saturation/Value (Hue 0.500, Saturation 1.210, Value 1.000, Fac 1.000) > Principled BSDF Base Color.
Use when: you want colour that follows the displaced shape. Use Object coordinates because a plane has no UVs that fit. The stretched Z scale makes streaks run along the mountains.
Check: verified [4:16, 4:42, 5:01]. Noise Scale read 5.0 at 4:16 and 1.0 at 4:42 and 5:01, so use 1.0. The swatch hex is unverified.

**Hills with a Displace modifier and Clouds texture.** A subdivided plane turned into rolling ground. No add-on.

Steps:
1. Shift+A > Mesh > Plane, S 5, Ctrl+A > Scale. Tab, right-click > Subdivide, Number of Cuts 20.
2. Add Modifier > Deform > Displace, New texture, Type Clouds (Depth 2). Add Subdivision Surface (Catmull-Clark), Levels Viewport 2, Render 2. Displace Strength 2.000, Midlevel 0.5. Right-click > Shade Smooth.
3. Turn on Edit Mode and On Cage on the Displace modifier so you can edit the displaced shape. Select a middle vertex, Numpad 1, Proportional Editing (O) on, G to lift it, scroll to grow the circle.
4. Delete vertices outside the camera frame (Numpad 7, X > Vertices) so scatter counts cover only what is visible.

variant: Clouds Noise Basis Blender Original, Type Soft, Color Grayscale, Size 0.38, Depth 2, Nabla 0.03.
Pitfall: decide the final plane size first, then apply scale. Applying scale on a small plane and scaling up later gives a different displacement.
No-add-on alternative for 5.x: Geometry Nodes, Set Position with a Noise Texture value along Normal.
Check: verified [Strength 2.000, levels 2, cuts 20 at 1:10 and 2:50 on sheets, Clouds panel at 0:52]. Midlevel 0.5 and the modifier strength are unverified.

**Ground textures and the repetition fix.** CC0 textures from Poly Haven or ambientCG on the plane.

Steps: drag a material from the Asset Browser onto the plane. If the pattern is too big or small, raise the Scale on the Mapping node in the Shading workspace. To break repetition, use free "How to Tile a Texture Without Repetition" node group (link in his video description). Delete the old Mapping node, raise the group's Scale, then use the group's sliders.
Use when: you keep your own materials in a catalog so they drag into any scene.
Check: verified [4:20 asset names]. The node group values were not read, unverified.

**Plane ground with a procedural reflective material.** Patchy wet-looking floor, no image textures.

Steps: Shift+A > Mesh > Plane, S to scale up. Principled BSDF stays non-metallic. Noise Texture (Scale 11.6, Detail 16, raise Distortion) > Bump (Height). Color Ramp on the noise Fac (stops 0.461 and 1) into Roughness with the colours flipped. A second Color Ramp from the same noise into Base Color, white made light purple, black pulled in.
Use when: you want patchy reflection "like water but not really". Put heavy detail only near the camera. Depth of field hides it.
Check: verified [10:46]

**Trees by hand, ground raised under them.** Single trees (Botaniq, paid, or Poly Haven CC0 models) placed in the shot.

Steps: place several trees. Select the ground, turn on Proportional Editing, pull the ground up where each tree sits. Use Shift+` fly navigation (WASD, Q and E) to look through the camera.
Use when: you need a few hero trees. Geometry Nodes can snap trees to the ground with Raycast or Sample Nearest Surface and lift the ground with a Weight Paint mask. This was not tested.
Check: verified [2:34 sheet, tree name approximate]

## Scattering

**Hair particles with Render As Collection (no add-on).** Scatter grass, weeds, rocks, trees or debris by instancing a collection through hair children. One plane per area keeps it art directed.

Steps:
1. Add > Mesh > Plane. In Edit Mode bevel the corners (Ctrl+Shift+B, scroll to add segments) to make a flat circle.
2. Particles > New, Type Hair, Number 1000, Hair Length 4 m, Segments 5. In Render set Render As = Collection. Untick Show Emitter in Viewport Display and Render.
3. Children = Interpolated, Display Amount and Render Amount 3, Length 1.000, Threshold 0.
4. Import the assets (Poly Haven grass, weeds, rocks). Put them in their own collection and set Render > Instance Collection to it. Whole Collection off, Pick Random off, Object Scale ticked, Scale 0.610 for grass or 0.740 for weeds.
5. Shift+D the plane around the scene. Each copy has its own particle system, so change the Seed for variety.
6. For a second layer, duplicate the plane and its particle system and point it at another collection (Weeds, Rocks).
7. Trees: Render As Object, Instance Object `Tree_Pinus-ponderosa`, Scale 0.260. Garbage: Render As Collection, Number 50, Scale 0.260. Rocks plane: Number 5, Seed 0, Hair Length 4 m, Rotation ticked (Orientation Axis Global Y), Advanced ticked.

Use when: you want many assets with less setup than a single giant particle system. Keep the child display count low for viewport speed.
Check: verified [frames 0:13, 0:19, 0:29, 0:56, 1:12]

**Save the scatter plane as an Asset Browser asset.** Reuse a configured plane in any scene.

Steps: in the Asset Browser, mark the plane and its collection as an asset (shown as `Rock_Scatter`). Save the file. In a new scene, pick the saved library in the Asset Browser dropdown and drag the asset into the 3D view. The rocks, the plane and its particle system come in. Drag again for a second patch.
Check: Asset Browser and the saved file seen, verified. The actual drag into a new scene is spoken and not shown, unverified.

**Geometry Nodes route (current, free).** The modern replacement for particle scatter.

Steps: Distribute Points on Faces on the ground (set Density from a vertex group through a Named Attribute), then Instance on Points with a Collection Info of the plants. Add random rotation and scale.
Check: unverified

**GScatter (free) base layer with many species.** A Geometry Nodes scatter add-on by Graswald.

Steps: open the GScatter tab in the N-panel. Select the ground plane as Emitter. For bought assets, select the emitter, click the asset icon, then Install asset. For other assets, select the asset in the Outliner, import it, click Scatter selected. Set Density generous. Repeat for each species. meadow used seven species, each its own system: Golden Marguerite, Musk Mallow Big, Hoary Alison Big, Viper's Bugloss Big LOD2, Wild Chamomile, Common Poppy Big LOD2 and one name cut off. His forest demo used Sycamore Maple Big LOD4 with Large Rock 03.
Pitfall: re-check GScatter against the add-on release before using it in Blender 5.x.
Check: verified [2:56 to 3:36, 5:02, 5:56]

**GScatter masks for clumps and sizes (layer 2).** Plants grow in clumps and the scene gets lighter.

Steps: select a scatter system > Distribution tab > Add Effect Layer > Mask (Noise Texture or the add-on's Musgrave mask). Edit the Color Ramp. Seen in the Distribution tab: Musgrave, scale 1.000, seed 0, Multiply, Influence 100%, then Distribution effect Distance Min 0, Density 15.000, Seed 45. In the Scale tab use a different mask type: Noise Texture, scale 4.450, detail 2.0, roughness 0.5, distortion 1.0, ramp position 0.55. Set Visualise Effect Layers = All to preview a mask on the ground.
Use when: you want viewport relief. A Distribution mask removes instances (counts went to 523 and 426). Use a different mask type per tab. Inside GScatter the mask names follow the add-on, so check them on your version.
Check: verified [frames 5:02, 5:35, 5:08 caption, 5:58 caption]

**GScatter Proximity effect to keep plants out of rocks.**

Steps: on the plant system, Distribution tab (also usable in the Scale tab) > Add Effect Layer > Proximity. Set Object (or system) to the rock scatter system. Untick "Use pivots only (faster)" so real geometry counts. Edit the curve (point 0.697, 0.176) and Distance Multiplier 1.0. Tick "Clear inside objects".
Use when: leaves grow through rocks. Make exceptions where moss belongs on rock.
Check: verified [frame 5:56]. The Use pivots box is still ticked in the frame and is unticked a few seconds later (heard).

**Geo-Scatter (paid) with a vertex-group density mask.** BD3D's scatter add-on. Free route: the Geometry Nodes route above, plus the free Biome Reader and free Plant Library.

Steps: select the ground, open the N panel Geo-Scatter tab (Density Scatter, Preset Scatter, Manual Scatter, Quick Scatter, Biome Scatter, Scatter Object(s)). Pick a biome and scatter, then add wind. To save load, paint a vertex group in Weight Paint, then in the scatter system enable the Density > Vertex Group option, choose the group, enable the layers and flip it if inverted.
Use when: you need biomes fast. Pitfall: on a big plane with applied scale, Geo-Scatter tries to fill all of it and can freeze the machine. Scatter only what is in shot.
Check: verified [panel names at 3:18]. The exact button names inside the density options were not readable, unverified.

**Particle scatter of simple cylinders.** Small tubes across a floor.

Steps: Shift+A > Mesh > Cylinder, Fill Type Nothing, Vertices 30. Scale thin and tall. Select the plane > Particles > New > Hair, Render As Object, pick the cylinder, tick Object Rotation. Rotate the cylinder Y 90 degrees so it stands (loc -15.3 m, rot Y 90, scale 0.157, 0.157, 1.538). Use Scale Randomness in Render.
Pitfall: instanced objects lie down by default. The particle number (1000 in a tile) is unverified.
Check: verified [frame 4:00 transform]
