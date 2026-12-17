# Geometry nodes recipes — full steps

Detail for `lighting-render-and-gn-recipes.md`. Checked against Blender 5.2: routes use 5.2 names, older names after "was". `(heard)` = no value seen on a frame; `untested` = route only inferred.

## Geometry nodes

**Scatter with masks, exposed controls and wind**: one ground plane, several instance systems, controls in the modifier panel.
- Steps (5.2 route; the 2.92 video used Point Distribute and Point Instance on a Point Cloud object, replaced in 3.0): Geometry Nodes modifier on Ground. Group Input Geometry > Distribute Points on Faces (Random: Density 125 for grass; Poisson Disk with Distance Min for rocks, Density Max about 0.15) > Instance on Points; Instance from Collection Info (Separate Children and Reset Children on) with Pick Instance on, or Object Info for one asset.
  Rotation: Random Value Float Min 0.15 Max 0.75 into Rotate Instances (grass: only Z, tiny tilt 1). Scale: Random Value Min 0.3 Max 0.6 (rocks 0.1 to 1, flowers about 0.35, Density 0.25). Join Geometry with the ground. Grass density needs big numbers: a Math Multiply 50 after Density.
  Wind: Noise Texture 3D (Scale 1, Detail 0) added to Position (Vector Math Add), Subtract and Math Add 0.5 to lessen it; a Value node with `#frame` > Multiply (1 on, 0 off) > Divide (24 windy, 48 subtler) > into the noise Position. Today a Scene Time node can replace the `#frame` driver (inferred, untested).
  Make it a preset: drag each value onto Group Input and name it in the group Interface panel: Grass Collection, Selection, Scale Min and Max, Rotate Min and Max, Animation (0 to 1), Animation Speed (default 48, min 0, max 10000). Mask: a vertex group named Veg (case sensitive) on Ground, painted weights, into the Selection or Density Factor; clear zones get weight 0.
  Ctrl+A apply rotation and scale on every source object first or instances sit tilted.
- Principle: distribute points, give them random scale and rotation, instance an object on each point; every random range is a modifier input.
- Other tools: three.js InstancedMesh with a density mask texture; Unity and Unreal foliage tools, Unreal PCG; Godot MultiMeshInstance3D.
- Pitfall or use when: a higher Animation Speed number means slower wind. Poisson Disk stops overlapping rocks. Legacy alternative: a Hair particle system with Render As Object (Scale 0.05, Scale Randomness 0.5, Rotation on, Phase 1) is quick but legacy. Scatter on Surface painterly grass is in environments.md.

**Mesh from image alpha**: turn an alpha-cut leaf into low-poly geometry.
- Steps: Image > Mesh Plane with the leaf PNG. New Geometry Nodes modifier: Image Texture with the leaf, Vector from a Group Input Vector (pick the UV map in the modifier panel). Group Input Geometry > Subdivide Mesh (Level 9) > Delete Geometry (Point, All) with Selection from the image Alpha through Map Range (To Min and To Max flipped). Apply (about 183k verts), Decimate Ratio 0.01,
  Proportional Editing and G Z to curve it, Decimate again, Solidify for thickness.
- Principle: delete the transparent points of a dense grid, then decimate to a clean outline.

**New Array modifier and Curve to Tube**: gizmo-driven replacements for Array and curve bevel.
- Steps: Add Modifier > Generate > Array (the old one is Array (Legacy)): shape Line, Circle, Curve or Transform. Circle example: Count Method Distance, Angular Distance 34.7, Central Axis Z, Sweep Angle 90, Radius 3.12 m, Realize Instances on, Align Rotation. Randomize Transform is its own modifier that works on instances above it (flip doubles variety from 5 planks). Instance on Elements instances on points, edges, faces or corners.
  Generate > Curve to Tube: Scale 0.08 m, Profile Round, Resolution 8, Shade Smooth, Resample Evaluated, Caps on, UV Map on so a fabric material follows the tube; Custom profile uses another curve.
- Principle: the old logic is now a node group with exposed controls, so downstream modifiers can chain.

**Free Normal blend (Set Mesh Normal)**: weld a part onto a surface visually, no remesh.
- Steps: Geometry Nodes modifier on the part, group "Free Normal". Normal (this object) into Mix A (Vector, Uniform, Clamp Factor on). Object Info (Relative, the target) Geometry into Sample Nearest Surface (Vector) with a Normal node as Value, into Mix B. Set Mesh Normal on the geometry line: mode Free, domain Face Corner, Custom Normal from the Mix result.
  Limit to the seam: Geometry Proximity (target Faces) Distance into Map Range (Clamp) Result into Mix Factor; lower From Max (about 0.25) until only the seam blends. Optional: a Shrinkwrap modifier (Nearest Surface Point, On Surface, Offset 0) with a vertex group. Smooth by Angle (60 degrees) after it.
  Make a tool: drag the target object and From Max into Group Input (named Object, Distance), mark the group as an asset (Outliner > Blender File > Node Groups), catalog Utility, then Add Modifier > Utility > Free Normal.
- Principle: only shading normals blend across the seam, so the objects read as one shape.
- Other tools: bake a blended normal map in any DCC. Untested.
- Pitfall or use when: a mixed span breaks shading until Map Range limits the area. Blender 4.5 route, unchanged as far as known.

**Mesh Bevel panel cuts (5.2)**: a box with sharp edges becomes a panelled box from one modifier. The old way was Edge Split, Solidify and Bevel modifiers.
- Steps: box with sharp edges marked (right click > Mark Sharp); Matcap, Cavity and Outline on. Split to Instances (domain Face) with Group ID from Named Attribute sharp_edge through Edges to Face Groups. For Each Element zone (domain Instance): Extrude Mesh (Individual Faces off, Offset 0.009 times -1), Join with Flip Faces of the original, Flip Faces again after the zone; check the Face Orientation overlay.
  Merge by Distance (very small). Mesh Bevel: one Bevel Amount socket on all four offsets (0.01 m), Segments 3, Selection = Edge Angle Unsigned Angle Compare Greater Than a group input Bevel Angle (subtype Angle, 30 degrees). Finish with Shade Auto Smooth (Smooth by Angle 60, Ignore Sharpness). Modifier panel: Thickness 0.009, Bevel Amount 0.01, Segments 3, Bevel Angle 30.
  Mesh Bevel node settings: Selection, domain Edges, start and end offsets, Miter, Spread, Segments, Shape 0.5, Profile curve input, output Selections.
- Principle: splitting into shells and extruding gives seams a bevel can round.
- Pitfall or use when: without Merge by Distance the bevel pokes through. Export to GLB afterwards for other engines.

**Camera speed lines**: a ring of spikes that rotate and jitter, parented to the camera.
- Steps: plane with group "3D Speed Lines". Curve Circle (Resolution 32, Radius 1) > Transform Geometry (Scale 2) > Resample Curve Count 12. Spike: Curve Circle Resolution 3 > Set Position Offset X 0.5 (origin moves to a tip) > Transform Geometry. Instance on Points on the ring with the spike; Rotate Instances (Local Space) with Align Rotation to Vector (was Align Euler to Vector, axis X, Normal).
  Scale from two Random Value nodes into Combine XYZ (Y min 0.25, Z 1, never 0). Motion: Realize Instances > Transform Geometry, rotation Z from Scene Time Frame through Combine XYZ. Fill the mesh. Set Material (Emission strength 1) inside the group. Parent to the camera.
- Principle: instances on a ring, each stretched randomly, rotated by time.
- Other tools: a particle ring of stretched quads in three.js, Unity VFX Graph or Niagara. Untested.

**Simulation Zone and the sparkler**: per-point state across frames.
- Steps: Simulation Zone with Group Input Geometry into Simulation Input, out to Output. The cube vanishes at frame 1 until cached: Properties > Physics > Simulation Nodes > Bake. Sparkler: Plane, group "Spark Nodes". Emitter: an Empty, Object Info Location into Set Position Offset; Distribute Points on Faces (Density 10, Random) with Scene Time Frame into Seed so points change every frame.
  Inside the zone: Join Geometry; Store Named Attribute age (Integer, Point) = Named Attribute age plus 1. Velocity: Set Position with Offset = Named Attribute velocity + Random Value (Vector, symmetric) scaled about 0.37; store velocity; add a downward vector scaled about -0.098 for gravity. After the zone: Delete Geometry with Selection = age Greater Than 15.
  Shape: Instance on Points with Curve Line > Set Curve Radius (Spline Parameter Factor taper) > Curve to Mesh (Profile Curve Circle Resolution 8, Radius 0.002). Rotation aligned to velocity: Align Rotation to Vector (was Align Euler to Vector, axis Z) with the stored velocity. Material: Set Material, Emission strength 120; Attribute (Instancer, age) > Map Range (From Max 15) > Color Ramp white, yellow, orange, red.
- Principle: store per-point attributes (age, velocity) in the sim so shader and shape read them later.
- Other tools: GPU particles with age curves (Unity VFX Graph, Niagara, three.js).
- Pitfall or use when: delete old points or the count grows. EEVEE Next has no Bloom checkbox: use Glare in the compositor.

**Automatic plant growth**: a curve becomes a stem that grows, carries a collection along it, bounces and unfolds. Frame values from Blender 5.2.
- Steps: Bezier curve with a Geometry Nodes modifier "Automated_Plant". Timing: Scene Time Frame > Subtract Start Frame > Divide (Clamp) by Maximum(Duration, 1) > Map Range Smooth Step = progress 0 to 1. Travel and scale: progress times End Progress and Object Scale through two Switch nodes on one Auto Animate boolean (false = manual Progress and Object Scale); plug the second switch into the existing Auto Animate socket.
  Bounce: (travel duration minus elapsed) / Maximum(Bounce Duration, 1) x 3 bounces; Floor and Fraction in parallel; Fraction > Map Range Smooth Step; Floor + that > Add > Divide by 3 > Float Curve > Multiply Add (Multiplier Bounce Strength, Addend 1) > Multiply with progress.
  Stem: Separate Components > Curve > Trim Curve (Factor, End = progress) > Switch Grow Stem; Curve to Mesh (Profile Curve Circle Resolution 24, Radius Thickness; Scale from Spline Parameter Factor times Taper, one minus), Fill Caps, Shade Smooth. Place objects: Collection Info > Instance on Points; Sample Curve (Factor = progress) Position > Points (Count 1); Tangent > Align Rotation to Vector (Z). Unfold: Rotate Instances with Starting Fold Rotation scaled by one minus progress.
  Stacking: a Boolean attribute "stem created" read with Named Attribute, Sample Index, Switch, written with Store Named Attribute, Set Curve Radius 0.005 on the built stem, Join Geometry; a second Automated_Plant modifier then adds another object. Final values: Start Frame 0, Duration 24, End Progress 1, Object Scale 0.25, Bounce Duration 36, Bounce Strength 0.15, Taper 1, Thickness 0.07 m, Starting Fold Rotation X -90.
- Principle: all motion is a function of Scene Time; one 0 to 1 progress drives trim, position, scale and rotation; the bounce is a repeating ramp shaped by a curve. Auto Animate off lets you keyframe the same sockets.
- Other tools: three.js time uniform with smoothstep, floor and fract; TubeGeometry drawRange for growth. Untested.
- Pitfall or use when: default Stem Length 1 or the stem vanishes when Grow Stem is off; the narration said Maximum while the frame shows Minimum, so check the node on screen.

**Books and floor planks**: fill a line or a floor with instanced models.
- Steps: shelves (group "Bookcase.Generator"): curve > Curve Length and Curve to Points (Count). Object Info of one book > Bounding Box (Use Radius) > Subtract > Separate XYZ X = width; Count = Curve Length / width. Collection Info (Separate Children on, Reset Children off) into Instance on Points (Pick Instance); Align Rotation to Vector (Y) plus Random Value rotation Max (0.06, 0.04, 0.1); Scale Random Min (1,1,0.65) Max (1,1,1).
  Then Realize Instances > Convert to Mesh, delete some books, tilt others, leave gaps. Floor planks (group "Floor.Generator"): three Curve Line > Curve to Points rows with offsets (first row Set Position Offset X 0.125, Y 0.05); Instance on Points > Realize Instances > Instance on Points with a plank collection (Pick Instance) > Random Value rotation -0.025 to 0.025 > Translate Instances Max Z 0.002.
- Principle: same-width items fill a line by width divide; offset rows and slight tilt show real depth without displacement.
- Pitfall or use when: shelves need all books the same width; a plank floor reached 1.0 million verts.

**Node Tools and tool-style groups**: your own operators and modifiers without Python.
- Steps: Geometry Node Editor, change the editor type from Modifier to Tool, New, name it; in the group sidebar tick Tool. Add a node (Extrude Mesh); in Edit Mode a tool button appears and acts destructively. Expose parameters on Group Input. To put it in a menu: mark the group as an asset (Blender File > Node Groups), assign a catalog; save in a folder registered in Preferences > File Paths > Asset Libraries.
  A group can be both modifier and tool (tick Modifier too).
- Principle: Tool mode runs once on active data like an operator; Modifier mode runs live.
- Other tools: closest are Houdini digital assets or Unity editor scripts. Untested.
- Pitfall or use when: Edit Mode tools are destructive; Ctrl+Z. Frames from the 4.0 beta; tools have grown since.

**Circle array and stitch generator**: two small reusable groups.
- Steps: circle array: Mesh Circle (Vertices = Amount, Radius, Fill Type None) > Instance on Points (Points); Group Input Geometry into Instance; Normal > Align Rotation to Vector (was Align Euler to Vector, X axis, Auto pivot) into Rotation, its Factor exposed as Align Rotation; Math Multiply into Scale exposed as Scale; Amount integer, default 32, min 3. Tick Modifier to get it in Add Modifier.
  Stitch generator on a curve: stitch object = a Torus cut in half with filled caps (origin sets stitch height). Resample Curve (Count 7) > Instance on Points; Align Rotation to Vector (Z) on Position; Object Info (stitch, Original) as Instance; Join Geometry with the original curve.
- Principle: a mesh circle's vertices are the instance points; resampled curve points are stitch points.
- Pitfall or use when: the frame feeds Position into the align node; a Curve Tangent is the more usual input, so check stitch orientation.

**Grease Pencil rope**: a drawn animated path becomes a braided rope.
- Steps: Grease Pencil object, Draw mode (Pencil, Radius 0.01 m, Strength 0.6), Onion Skinning on (before and after frames), one stroke per frame. Modifier group on the object: Resample Curve (Length 0.01) > Set Curve Radius 0.015 > Set Curve Tilt (Index / Divide 2.13, so it twists) > Curve to Mesh with a braid Profile Curve > Set Material > Join Geometry.
  Profile: Curve Circle (Radius 1, Resolution 30) copied by three Transform Geometry at (1,0,0), (0.5,1,0), (0.5,-1,0), joined and moved -0.5 on X. End knots: Object Info (Knot) > Instance on Points with Selection from Endpoint Selection (start 1, end 1), rotation Align Rotation to Vector (Y, Normal). Based on a CG Matter rope tutorial.
- Principle: the GP stroke acts as the curve and each frame is its own pose, so no rope sim.
- Other tools: Unity or Unreal spline mesh on a hand-keyed path; three.js TubeGeometry along keyed CatmullRom points.
- Pitfall or use when: strokes are invisible while the modifier is on, so use onion skin. Grease Pencil 3 has layer groups, a brush asset library and geometry-nodes support.

**Procedural castle (Extra Objects Wall Factory)**: wall, tower and cone roof from an add-on plus curve modifiers.
- Steps: enable Add Mesh: Extra Objects (from Extensions in 4.2+; whether Wall Factory still ships there is unverified). Shift+A > Mesh > Extras > Wall Factory (Start 0, End 25.09, Top 15, Block width 1.5, Height minimum 0.5 for chunky bricks, Depth 2, Grout 0.10, window width 2.5 height 3.5, Top Arch). Base wall about 50 long; Repeat for windows.
  Bevel (0.1 m, 2 segments, Limit Angle 30, Harden Normals), Shade Smooth (3.x also needed Auto Smooth; removed in 4.1, use Smooth by Angle). Set Origin to Geometry (individual), F3 "Randomize" (Mesh Transform Randomize) and scale until bricks touch. Bend: Array above a Curve modifier with a Bezier curve; tower: Repeat off, radius about 25, height 30, Curve modifier with a Bezier Circle, parent it (Ctrl+P > Object Keep Transform).
  Roof: plane, scale the top in, Solidify 0.25 with crease 0.25, Subdivision, F3 "Convert to Mesh"; two Arrays (Relative X 0.8 count 8; Y 0.5 Z 0.5 count 6) for a shingle fan, Curve modifier on a Bezier Circle, Ctrl+T tilt (about -49 degrees) so it fans into a cone.
- Principle: everything stays procedural; edit the curve to reshape.

**Gaussian splats (Blender 5.3 beta, not in 5.2)**: a splat is a point cloud with attributes.
- Steps: File > Import (.ply or .spz). Data properties > Type: 3D Gaussian Splat or Points. Render settings > Performance > Viewport Pixel Size 1 for sharpness; EEVEE looks better than Cycles. Dispersion group: Set Position Offset = Scale(Random Value Vector -1 to 1, Seed 42, Value keyed from 5 to 0). Spheres: Instance on Points with a UV Sphere (Radius 0.1, Subdivisions 3), material Attribute (Instancer, `splat_color`) > Emission. A Random Boolean (0.05) thins millions of points for the viewport.
- Pitfall or use when: lighting in a splat is baked. Splat tools: Brush (free, open source), SuperSplat for viewing and editing.
