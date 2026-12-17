# Grass, vegetation and wind — full recipes

Detail for `environments.md` (Blender environments). Exact steps and values for legacy hair grass, Hair Curves, ground-coloured lawn, Geometry Nodes wind grass, painterly grass cards, Botaniq and wind force fields. Open when building or animating grass/vegetation.

Conventions from the main file apply: Blender 5.x name first, old name in brackets; free routes first, paid marked; `Check: verified` means the value was read on screen in the source video, `Check: unverified` means heard only or not shown. Values from older Blender versions are starting points — tune by eye.

## Grass and vegetation

**Hair particle grass (legacy route, full settings).** Hair strands as grass blades on a hill. Values.

Steps:
1. Select the plane > Particles > + (new system). Rename the settings "Grass". Type Hair. Tick Advanced.
2. Emission: Number 1000, Seed 2, Hair Length 0.1 m, Segments 5.
3. Physics > Forces: Brownian 0.020. Drag 0, Damp 0. Newtonian, Mass 1 kg. Add Brownian before children.
4. Children: Simple, Display Amount 10, Render Amount 40, Length 0.7, Threshold 0.5, Seed 2, Size 1.0, Randomize Size 0, Radius 0.15 m, Roundness 0. Set display to 40 to judge density, then back to 10 for speed. Use Wireframe and Numpad 7 while tuning Radius.
5. Clumping: Clump -0.7 (positive clumps the tips, negative clumps the roots), Shape 0.074, Twist 0. Clump Noise, Roughness and Kink stay off.
6. Hair Shape: Strand Shape 0.000, Diameter Root 0.5 m, Tip 0.1 m, Diameter Scale 0.01, Close Tip on. A root bigger than the tip tapers the blade.
7. Density by painting: Object Data > Vertex Groups > + and rename "Grass Density". Disable the particle system while you paint. In Weight Paint use Draw (red is most blades, blue is none). Re-enable the system and set Particles > Vertex Groups > Density to the group.

Pitfall: nothing renders until the particle Render panel Material slot is set to the grass material.
Rebuild (5.2.2, measured 2026-11-07): the video renders in Cycles (Sample counter /1024), World signal_hill_sunrise Strength 2.0, Z rotation 300, AgX. Scene: a 2 m subdivided plane with a 0.35 m bump, Ground048 2K (Color, Roughness, NormalGL) on slot 1, "grass" on slot 2, a vertex group falling off from the centre. In bpy: `settings.root_radius`, `tip_radius`, `radius_scale`, `use_close_tip`, `shape`, `child_percent` (Display Amount), `rendered_child_count`, `clump_factor`, `clump_shape`, `render_step`, `use_hair_bspline`, `material_slot`; the seeds are on the system, `psys.seed` and `psys.child_seed`, not on the settings. With these values the blades, clumps and gradient matched the video's final render.
Check: verified [3:18, 3:44, 4:34, 5:40, 6:12 to 6:44, 8:52]

**Grass blade material with Curves Info [Hair Info] gradient and translucency.**

Steps: add a second material slot named "grass" and set it in the particle Render panel. Nodes: Curves Info [Hair Info] Intercept > Color Ramp > Principled BSDF Base Color. Ramp: dark green at the root, lighter green stops, lightest green at the tip (four stops, one at 0.881). Add Shader the Principled BSDF with a Translucent BSDF whose Color uses the same ramp. Principled values: GGX, Random Walk, Subsurface 0, Subsurface IOR 1.400, Specular IOR Level [Specular] 0.500, Roughness lowered from 0.5 to 0.137 for a glossier blade.
Variant: Principled BSDF (dark green, Subsurface 0, Subsurface IOR 1.4, Metallic 0, Specular IOR Level [Specular] 0.049, Roughness 1.000) mixed with a sandy Translucent BSDF through Mix Shader Fac 0.213.
Check: verified [11:14 ramp stop 0.881, 13:48 roughness 0.137, 3:36]. The RGB values of the stops are unverified.

**Hair Curves route (current in 5.x).** Replaces legacy particle hair for grass and fur.

Steps: Add > Curves > Empty Hair and set the Surface object to the ground. Add the Geometry Nodes hair modifiers: Distribute Hair Curves (count and density, with a Density Factor or vertex group), Clump Hair Curves (replaces Clumping), Frizz Hair Curves (replaces Kink and Brownian), Hair Curves Noise (replaces Roughness). Curves Sculpt mode has combing, add, delete and Density brushes. Mapping from the legacy settings: Number and Children become total curves with Duplicate or Interpolate Hair Curves, Hair Length becomes the curve length, Diameter Root and Tip become Set Curve Radius or the profile, Seed becomes the node seed.
Pitfall: do not mix the two systems. The Curves object has its own material slot. In 5.2.2 Empty Hair adds only a Hair Dynamics simulation modifier (measured 2026-11-08), so build the grass generator yourself (next entries).
Check: modifier names verified in the 5.2 manual. The numeric mapping is inferred, unverified.

**Hair particle grass coloured by the ground image (fastest dense lawn).** Blender Tips, "Make a grass in 45 seconds" (Blender 4.0, Eevee, no speech). The blades take their colour from the picture on the ground plane, so no grass material is built.

Steps:
1. Add > Image > Images as Planes with a grass photo (the add-on prints "Added 1 Image Plane(s)"). Tab, select all, Subdivide with Number of Cuts 50, then G Z with Proportional Editing on (Smooth falloff, size about 0.35) to raise a few bumps.
2. Object mode > Particles > + > Type Hair, tick Advanced. Defaults are Number 1000, Hair Length 4 m: set Number 80000, Seed 0, Hair Length 0.04 m, Segments 5 (a 1 m plane).
3. Physics > Forces: Brownian 0.040, Drag 0, Damp 0 (Newtonian, Mass 1 kg). Children and Hair Shape stay at their defaults, and the hair keeps the emitter's material slot.
4. Add > Light > Sun, Strength 10, Angle 0.526 (default), rotate it about 47 degrees on Y. World stays the default grey.
Principle: a hair strand reads the emitter's UV at its root, so the plane's Image Texture colours every strand with no extra node.
Pitfalls: the photo decides everything (the video's is green; Poly Haven `aerial_grass_rock` is olive and rendered straw-coloured, `grass_path_2` is beige and rendered pale). The strands show a pale sheen; lower Specular or Roughness 1 on the plane material is the likely fix, not tested.
Rebuild (5.2.2, measured 2026-11-08): Python `settings.count`, `hair_length`, `hair_step` (Segments), `brownian_factor`, `use_advanced_hair`, `material_slot` set by name. Structure, density and soft silhouette matched the video; colour differed only by the stand-in photo.
Check: verified [0:17 menu, 0:19 cuts 50, 0:22 bumps, 0:28 Hair 1000 / 4 m, 0:38 80000 / 0.04 m, 0:41 Brownian 0.040, 0:44 Sun 1.000, 0:47 Strength 10]. Version: 4.0 video, 5.2.2 rebuilt.

**Geometry Nodes hair-curve grass with wind (offset-point accumulate).** For grass that bends more at the tip. Blender 4.1 video.

Steps:
1. A scaled-up Plane and a Cube. Add > Curves > Empty Hair, Surface = the plane, open Geometry Nodes. In 4.1 the Surface Deform group holds Deform Curves on Surface; add Generate Hair Curves (an asset node group), Surface = Plane, Density raised from 20 (Hair Length 1 m, Control Points 12, Poisson Disk on). Render properties > Curves > Shape Strip, then Set Curve Radius (hold Shift to drag).
2. Per-point neighbour: Offset Point in Curve (Offset 1) > Switch (Integer): Switch = Is Valid Offset, True = Point Index, False = Index. Evaluate at Index (Vector) of Position gives the neighbour. Vector Math Subtract = neighbour minus Position.
3. Wind rotation: Align Rotation to Vector [Align Euler to Vector] Axis Z, Pivot Auto, Vector (1, 0, 0). Mix, data type Rotation, Factor = Spline Parameter Factor times (Noise Fac through Multiply Add 0.5, 0.5), A = 0, B = the align rotation. Noise Texture 3D, fBM, Normalize off, Scale 0.5, Detail 0, Roughness 0.5; its Vector = Curve Root position plus Combine XYZ with X from Scene Time times a Multiply value (sway speed).
4. Second Mix (Rotation, Factor 1.0, controls the wobble): A = Euler to Rotation of the Noise Color. Rotate Rotation (Global) with Rotation = that Mix and Rotate By = the first Mix. Feed the result to Rotate Vector on the Subtract vectors.
5. Accumulate Field (Vector, Leading) with Group ID = Evaluate on Domain (Spline) of Index, into Set Position Position, Offset = Curve Root position. Without the Group ID every blade stacks on one.
6. Toon look: Diffuse BSDF (Roughness 0, white, Normal from a Normal node) > Shader to RGB > Mix Factor. Mix A dark green (about #435930), B a Color Ramp fed by Noise Texture (3D fBM, Normalize on, Scale 0.3, Detail 2, Roughness 0.5): stops light yellow-green, yellow (#ccd42e at Pos 0.384), dark green (#49664e). Shadow none (5.x: Object > Visibility > Cast Shadow off on the Curves object). Sun Strength 10, World Color black, Color Management View Transform Standard.
7. Wind colour: Store Named Attribute "wind" (Float, Point) from the Multiply Add value and "random" (Vector, Spline) from Random Value min -1. In the shader Attribute (Geometry) "wind" > Map Range > Mix, Attribute "random" > Separate XYZ > Hue/Saturation/Value Hue with a lowered Fac.
Principle: a blade is rebuilt from per-segment direction vectors; rotating each by a gradient (zero at the root, full at the tip) and summing them bends the blade without moving the root.
Pitfalls: Offset 1 reads the NEXT point, not the previous one the narration says: with "position minus neighbour" every blade grew downward (measured 2026-11-08). The last point has no neighbour, so the switch gives it a zero vector and it repeats the point before. Mix nodes repeat socket names per data type: in bpy pick sockets by identifier (`A_Rotation`, `B_Rotation`, `Result_Rotation`, `A_Color`, `Factor_Float`), not by name. 5.2.2 node ids: Evaluate at Index is `GeometryNodeFieldAtIndex`, Spline Parameter is `GeometryNodeSplineParameter`. A 1 m blade swamped the cube; the video's final grass is about 0.4 m with radius about 0.012 (my values, tuned to its frame).
Rebuild (5.2.2, measured 2026-11-08): own hair generator (Distribute Points on Faces Density 250, Curve Line to Z 0.4, Resample 12, Instance on Points, Realize) in place of the asset. Blades lean and move between frames (tips moved 0.043 m from frame 20 to 120), the cube shadow and toon bands match; patch colour contrast and the painted sky plate did not.
Same idea in other engines: three.js, instance a thin blade mesh and sway the tip in the vertex shader with a tip-weighted noise (inferred, not built).
Check: verified [2:15 Generate Hair Curves 20 / 12, 5:05 offset 1 and switch, 5:35 vector 1 0 0, 6:35 noise 0.5 / 0, 7:35 mix, 8:35 ramp stops and Normal node, 9:15 world and Standard, 9:58 Separate XYZ]. Set Curve Radius and Density values were not shown, unverified. Version: 4.1 video, 5.2.2 rebuilt.

**Painterly grass cards scattered by Scatter on Surface, with wind and inherited colour.** Cards with a brush texture, coloured from the ground under them. Blender 5.2 video, Eevee, 2026-09.

Steps:
1. Add > Image > Images as Planes with the Grass Card Textures PNG (white blades on alpha). Top view, K knife around each clump, Enter; face select, Ctrl+I, delete faces; P > Loose Parts. Move the pieces so their bases meet the 3D cursor, Object > Set Origin > Origin to 3D Cursor, rotate 90 on X and Ctrl+A Rotation. M > New Collection "Grass_Cards", then exclude it.
2. A Plane named Grass_Plane, subdivided a few times with proportional editing for hills. Add Modifier > search "Scatter on Surface": Density Method Density, Distribution Method Poisson Disk, Density 150, Minimum Distance 0.08, Keep Surface on. Instancing: Instance Type Collection, Collection Grass_Cards, tick Pick Instance. Randomize on: Rotation 45, 45, 45, Scale Axes Uniform, Scale 0.5, Flipping 1.
3. Unpack the modifier to edit it. Wind: Noise Texture (Scale 5, Detail 2) with Vector = Position plus Combine XYZ (X = Scene Time Frame divided by 125) minus 0.5, into Rotate Instances Rotation after Instance on Points. Group Input sockets "Animation Speed" (the divisor) and "Animation Toggle" through a Switch (Geometry): False unrotated, True rotated.
4. Store Named Attribute "is_grass" (Float, Instance, 1) and "hill_normal" (Vector, normal), then Set Material with a Group Input Material socket.
5. Shader (no lighting): Attribute (Instancer) "is_grass"; Attribute (Geometry) "UV Map" and Attribute (Instancer) "UV Map" into Mix (Vector) with Factor is_grass; then Mapping (Scale 0.16, 0.48, 1; Location X driven by `#frame/-15000` for drifting cloud shadows) into the Grass Texture; Emission is the texture colour.
6. Brush alpha: Grass Card texture Alpha > Math Multiply with is_grass; Math Subtract (1 minus is_grass); Math Add with Clamp; the sum is the Fac of a Mix Shader with Transparent BSDF on top and the colour below. The ground stays opaque, the blades take the card shape. Thin blades: lower Minimum Distance.
Principle: blades sample the texture at the UV of the ground point they stand on (Instancer attribute), so the field's colour reads continuous; the card alpha only carves the blades.
Pitfalls: the creator's two textures sit behind a free Patreon sign-in (not downloaded): a stand-in card (six procedural clumps) and a procedural green texture were used. The Instancer UV needs a UV on the points: the build took it with Sample Nearest Surface of the ground "UV Map". A bmesh grid has no UV layer until you create one named exactly "UV Map", else the whole field is one flat colour. In bpy 5.2.2 `modifier[identifier] = value` on a Nodes modifier raised "id properties not supported": put the Material into Set Material and keep the socket defaults.
Rebuild (5.2.2 logic, rendered on 5.2.4 RC, measured 2026-11-08): card collection, Poisson scatter 150 per m2, rotate-instances wind (frame 20 vs 120 changed 31% of pixels by over 20 levels), inherited colour and brush alpha all worked; the painted sky, tree and light rays of the hero frame are outside the tutorial.
Same idea in other engines: three.js InstancedMesh of the cards with alpha test and a vertex-shader sway from noise of position and time; Godot MultiMesh with a spatial shader and the same sway (both inferred, not built).
Check: verified [0:55 plane and collection, 5:30 settings 150 / 0.08 / 45 / 0.5, 9:45 speed 125, 13:50 mapping 0.160 / 0.480, 15:05 final nodes]. The is_grass wiring is from the transcript, partly unverified. Version: 5.2.0 video, 5.2 rebuilt.

**Botaniq (paid) trees and plants.** Free route: Poly Haven CC0 trees and plants, or Botaniq's free version.

Steps: add trees from the Botaniq asset browser (they land in a "botaniq" collection) and use the add-on's wind tool. Free wind route: Geometry Nodes with a Noise Texture driving a small Set Position on the leaves. Not tested.
Check: the "botaniq" collection verified [5:45]. The wind use is heard.

## Wind and animation

**Wind and Turbulence force fields on hair grass (legacy particles).** Grass swaying on a hill. Values (Blender 3.6).

Steps:
1. Add > Force Field > Wind. Physics tab: Shape Plane, Strength 0.500, Flow 1.000, Noise Amount 0, Seed 54, Wind Factor 1.000.
2. Add > Force Field > Turbulence. Shape Plane, Strength 1.100, Size 2.340, Flow 0, Affect Location and Rotation on, Wind Factor 0, Falloff Sphere, Z Direction Both Z. A larger field gives a larger turbulence size.
3. Animate the turbulence: select it, press I > Location at frame 1, move it along X, key again (frame 34 in the shot). In the Timeline select the keys and press V > Vector. In the Graph Editor right-click the X channel > Extrapolation Mode > Linear Extrapolation so it keeps moving. A later second key is slower, an earlier one is faster.
4. Children = Interpolated, Display Amount = Render Amount (100), Length 1.000, Threshold 0.
5. Path through the grass: Weight Paint on the plane with the particle system disabled (Draw, Strength 1.000, radius about 50 px). Re-enable, then set Particles > Vertex Groups > Density to the group and invert it (Weights > Invert). Assign the same group to Length to fade the grass at the path edge.
6. After painting the path, lower the turbulence to Strength 0.400 (Seed 1).
7. Hair settings: Number 1000, Seed 0, Hair Length 0.63 m, Segments 5. Render Properties > Curves > Viewport Display Shape: Strip. Final Hair Shape: Strand Shape 0.000, Diameter Root 1.2 m, Tip 0.33 m, Diameter Scale 0.01, Close Tip off. Render: Render As Path, B-Spline, Steps 3.
8. Ground: duplicate the plane, name it `ground`, remove its particle systems. On the grass plane turn off Show Emitter in Viewport Display and Render, so the two have separate materials.

Use when: legacy particle grass. These force fields do not affect Hair Curves. For Hair Curves use Geometry Nodes wind.
Check: verified [0:38, 0:50, 0:53, 1:22, 2:08, 2:49, 2:52, 3:17, 3:24, 3:36]. The final Wind strength after the reduction was not shown, unverified.

**GScatter Wind effect (no simulation).** Subtle sway of every scattered plant, with Geometry Nodes only.

Steps: select the system > Rotation tab > Add Effect Layer > Wind. Defaults seen: Speed 10, Strength 10, Detail 1, Scale 0.1. Subtle sway used Speed 1.000, Strength 28.400, Detail 2.000, Scale 0.100. To share it, select another asset, click the link icon in the Rotation tab and type "w". A linked effect shows "Win 2" for two users, and changes affect every linked system.
Use when: you want low speed and strength with high detail. Strength 61.4 was a tilt test and bends too far. Strong-wind scenes need other values.
Check: verified [frames 8:28, 8:54, 8:58]

**Animate fog by driving the 4D Noise W value.** See "EEVEE ground fog" in `~/workspace/custom-skills/video/environments-fog-volumetrics-detail.md`. Check: heard, unverified.
