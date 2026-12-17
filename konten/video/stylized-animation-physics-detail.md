# Stylized animation detail: physics, cloth and particles

Full step-by-step recipes. Open when building spring jiggle, a box-proxy ragdoll, jelly/cloth, a cable or ghost, Geometry Nodes cloth/tearing, hair dynamics, dust or a particle explosion and exact settings matter.

Values marked `verified` were read from a frame; `heard` ones were only spoken, and an entry tagged `(heard)` has no value seen on a frame. Checked against Blender 5.2 where a route moved; caveats stay with each recipe.

## Physics and particles

### Rigid-body spring jiggle

- **Bones that jiggle by following cheap rigid bodies**: banana, tail, hair chunk or backpack.
- Steps:
  1. Two cubes scaled to the Start and End bone, `Ctrl+A` Apply Rotation & Scale. Object > Rigid Body > Add Active on both. On the fixed end set Type Active, tick Animated, keyframe it so it stays put.
  2. Select both, Object > Rigid Body > Connect (Type Fixed, Location Center, Pattern Selected to Active), then set Type Generic Spring and name it Spring.
  3. Spring empty, Physics > Rigid Body Constraint: Type Generic Spring, untick Disable Collisions, Springs Type Blender 2.8, tick X Angle and Z Angle. Defaults Stiffness 10, Damping 0.5; raised to Stiffness 100 and Damping 1 (heard).
  4. Connect again with Type Point so the two joint at a point. Move the fixed cube with keys (not too fast) and press play.
  5. Pose Mode: Child Of constraint on the Start and End bones, Target = the matching cube. Put cubes in a "Rigid Body" collection and constraints in "Constraints"; hide cubes from render.
- Principle: the cubes carry the physics (cheap convex hulls), the Child Of constraints pass motion to the bones; the animator moves only the main body.
- Other tools: spring joints or Verlet bones in Unity, Unreal, Godot; a Verlet or spring solver driving bones in three.js. Principle only.
- Pitfall: fast animator motion breaks the sim, raise substeps if it must be fast. Bone Dynamics Pro (paid) does it with bones directly.

### Box-proxy ragdoll

- **Crash-test dummy collapse that runs on a weak machine.**
- Steps:
  1. Build box proxies: arms and legs in three parts each, plus body and head; Mirror modifier needs `Ctrl+A` > Location applied. Join (`Ctrl+J`), Subdivision Simple apply, then Catmull-Clark level 1 (Viewport 1, Render 2). Leave gaps because the collision margin is 0.04 m.
  2. Tab, `A`, `P` > By Loose Parts, `M` > New Collection "rigid". Plane: Add Passive. All boxes: Add Active. `F3` "origin to geometry" for all boxes or they spray out.
  3. Select neighbour pairs, Object > Rigid Body > Connect: Type Point, Location Center, Pattern Selected to Active (verified). One Empty per link; `M` > New Collection "constraints".
  4. Select all Empties, tick Disable Collisions in Physics, hold `Alt` and press Enter to apply it to every selected one (verified, 15 constraints).
- Principle: connect neighbours only; disabling collisions between linked bodies stops them fighting.
- Other tools: Godot RigidBody3D + PinJoint3D, Unity Rigidbody + CharacterJoint, Unreal Physics Asset: same proxy plus joint model.
- Pitfall: every Connect makes an Empty, so a big rig is tedious. Raise collision margin only on strong machines. 3.4 frames; operators unchanged in 5.2 (inferred).

### Jelly soft body with Cloth pressure

- **Character that squashes and wobbles on landing**, fast in the viewport.
- Steps:
  1. Add Mesh > Round Cube (Extra Objects, Quad Sphere preset). Plane underneath with Physics > Collision. Blob: Physics > Cloth, Shade Smooth.
  2. Stack: Cloth first, then Subdivision Surface (low-res sim, subdivision only smooths).
  3. Cloth: Quality Steps 5, Speed 1, Vertex Mass 0.3 kg, Air Viscosity 1, Bending Model Angular. Stiffness Tension 1, Compression 1, Shear 5, Bending 2 (starting defaults: 15, 15, 5, 0.5). Damping 5, 5, 5, 0.5.
  4. Pressure on: Pressure 1, Pressure Scale 2, Fluid Density 0.1, Target Volume 0 (Custom Volume off). All verified.
  5. Cache tab > Bake All Dynamics to replay fast.
- Principle: tension, compression and shear springs hold shape, lowering them collapses it like jelly; pressure acts like air in a balloon so sides do not cave in. Bending at 50 jitters.
- Pitfall: change one value at a time; numbers depend on mesh size and scene scale. Tab into Edit Mode snaps back to the frame-1 shape, reshape at frame 1. Quality Steps 3 to 4 is enough for blobs; raise only for capes. No direct engine match (Unity and Unreal cloth lacks internal pressure).

### Vertex groups and vertex parents on cloth

- **Only part of the mesh balloons or stays stiff, and an eye follows the wobble.**
- Steps:
  1. Object Data > Vertex Groups, add "Balloon", Edit Mode select, click Assign (assign after picking the group). Physics > Cloth > Pressure > Vertex Group = Balloon (verified).
  2. Cloth > Property Weights has Structural, Shear, Bending and Shrinking Group fields with Max Tension 15, Max Compression 15, Max Shearing 5, Max Bending 50. For antennas: select their verts, `Ctrl+Numpad Plus` to grow one or two rings, group "Antenna", put it in the Structural, Shear and Bending slots to stiffen them.
  3. Cloth > Collisions > Self Collisions on, or protrusions fold into the body.
  4. Vertex Parent: at frame 1 place the eyeball, select eyeball then soft mesh, Tab, pick one vertex, `Ctrl+P` > Make Vertex Parent (heard).
- Principle: per-vertex weights scale the spring values; a vertex parent follows the deformed mesh, not the object origin.

### Cable with Hook, Cloth and Skin

- **Hanging cable on a rigged mech back.**
- Steps:
  1. Plane, Edit Mode, select all, Merge > At Center. Extrude out and back up. Subdivide with 12 cuts. First and last vertex into vertex group "Pin".
  2. Select one end vertex, `F3` "Hook to New Object" (gives an Empty); the same for the other end; name them Start and End.
  3. Physics > Cloth; Shape > Pin Group = Pin (Pin Stiffness 1). Stack order: Hook, Hook, Cloth, Skin, Subdivision (Catmull-Clark, Viewport 1, Render 1). Skin gives thickness (Edit Mode, select all, `Ctrl+A` to set radius). Collision Quality 2, Object Collisions Distance 0.015 m (verified).
  4. Parent: Start empty, then armature, Pose Mode, head bone, `Ctrl+P` > Bone; the other Empty to the body bone.
- Principle: hooks drive the pinned ends, cloth swings the middle. Cloth only collides on faces, so a pure edge cable passes through the mech; giving it faces collides but lags badly.
- Other tools: a Verlet rope in three.js or Godot (not shown in the video).
- Pitfall: do not scrub live; key the body bone and play from frame 1.

### Wobbly ghost with a weighted Pin group

- **Top held, bottom swings and lags behind the controller.**
- Steps:
  1. Physics > Cloth with Cloth above Subdivision in the stack. Vertex group `Pin`: top half Weight 1, next rows 0.5, lower rows 0.25 (Assign each; optional Blur in the weight tools). Cloth > Shape > Pin Group = Pin.
  2. Stiffness Tension 25, Compression 25, Shear 10, Bending 10 (Tension and Compression verified; Shear and Bending heard). Start from Mass 0.3 kg, Quality Steps 5, Angular.
  3. Keyframe the control curve with spaced-out keys (a ghost never snaps side to side), re-cache after changing keys or frame range.
- Principle: a graded pin weight makes soft-body jiggle: 1 stays rigid, lower values move more.
- Other tools: Unity Cloth max-distance paint, Unreal Chaos Cloth max distance, Godot SoftBody3D pinned points, three.js Verlet cloth with pinned top. Untested.
- Pitfall: cloth under Subsurf is very slow.

### Cloth settings guide

- **Reference for the Cloth panel**: presets, springs, pressure, pin, sewing, collisions, cache.
- Steps:
  1. Physics > Cloth; colliders need Physics > Collision. Blender simulates from the first frame, so go back to frame 1 after any change. Presets: Cotton default, Rubber for stretchy and heavy.
  2. Springs: Tension resists stretch, Compression resists collapse, Shear is diagonal, Bending is folding. Low shear and compression is light cloth. Change values by 5 to 10. Damping (5, 5, 5, 0.5 seen) reduces jitter; raise tension damping if edges bounce. Quality Steps 5 default (max 64): raise only for glitches.
  3. Fast stack on a weak PC: Subdivision (Simple, Viewport 1, Render 2) above Cloth so the sim uses the extra vertices, then Cloth, then Solidify, then a second smooth Subdivision last, which Cloth does not compute.
  4. Solidify: Offset positive (0.4229, Thickness 0.01 m seen), Even Thickness off (spikes), Rim Fill on.
  5. Internal Springs: tick for jelly behaviour; Max Spring Creation Length 0 (auto), Max Creation Diversion 45 degrees, tension and compression 15, optional vertex group.
  6. Pressure: 0 with Custom Volume off is automatic; 50 often entered (verified 50.000). Custom Volume with Target Volume 3 to 5 for a roughly 2 m object. Pressure Scale 300 with Fluid Density 1 looks water-filled. Negative pressure shrink-wraps a cube onto a banana (value heard, unverified). Field Weights Gravity 0 for balloons.
  7. Cache: Simulation Start can be negative (-60) so the sim starts settled, End 120; Disk Cache; Calculate to Frame; Bake (selected), Bake All Dynamics, Delete All Bakes. Re-bake after any change.
  8. Shape: Pin Group (flag, scarf); Sewing with Max Sewing Force and Shrinking Factor (-0.2 seen on a shirt): cut a pattern plane, extrude to the back, delete middle faces (leave edges).
  9. Collisions: Quality about 8 (max 20), Distance default 0.001 (change only if clipping), Impulse Clamping reduces jitter. Self Collisions friction 5, 0 for silk. On the collider: Damping 0.1, Thickness Outer 0.02, Inner 0.2, Friction 0, Single Sided on (off for containers).
- Principle: cloth is a spring mesh; density gives finer wrinkles but costs speed.
- Other tools: Unity Cloth component, Unreal Chaos Cloth; Godot has no cloth; for web bake from Blender into a vertex animation or shape-key cache.
- Pitfall: forgot frame 1, collision off, Distance too high. Blender 4.4.1 panels; 5.2 the same as far as heard.

### Geometry Nodes cloth and tearing (experimental)

- **Cloth as a node, plus a shell that peels off any object** (Blender 5.2 alpha, so values drift).
- Steps:
  1. Preferences > Experimental on. Geometry Nodes modifier, Cloth Dynamics (Experimental) node between Group Input and Output. Inputs: Pin Group (expose on the group input and assign a vertex group), Invert Pin Group, Stretchiness and Bendiness (0 to 1; 0.25 for realistic cloth; Stretchiness 1 falls as if nothing holds it), Solver Sub-steps and Constraint steps (20 and 5 recommended, 1 and 1 is visibly poor), Mass, Friction, Collision Radius, Linear Damping (50 gives gooey soft body), Gravity, Tearing (threshold 1.05 holds, 1 tears at once; Voronoi noise zones), Effectors (Custom Force and Geometry Collider; plug a collection of instances into the collider). Defaults 0 for Stretchiness and Bendiness verified.
  2. Peeling shell (object of about 50,000 faces): Set Position with Normal scaled by Vector Math Scale (0.027) to inflate a shell; Set Material (outer); Simulation zone with Transform Geometry Scale 0.9995; Boolean into Simulation Skip keyed off at frame 0 and on near 12 so it shrinks for a few frames only.
  3. Original object into a Geometry Collider (Deforming on, Object Space set to the object). Cloth Dynamics on the shell: no pin, Stretchiness and Bendiness 0.05 to 0.15, sub-steps 10, constraint 1 (raise to 20 and 5 if it fails), Mass 0.25, Friction 1.5, Gravity Z 0 and X 1 m/s for a sideways peel, Tearing on, Voronoi, threshold 1.05, scale 50.
  4. Wind: Custom Force (Field, World Space) from Scene Time (seconds) times 5 into a 4D Noise Texture (fBM, Normalize) into Map Range (To Min -1.5, Clamp) into Vector Rotate (Axis 0.5, 0.9, 1.0, Vector X animated 5 to 1.5). Inside material through a second Set Material, Join Geometry, Bake node at the end.
- Principle: the sim is a normal node, so selections, fields and collections drive it; shrink the shell until the collider blocks it, then pull with force so it tears.
- Other tools: the model is Houdini Vellum; the wind pattern ports to any particle force.
- Pitfall: alpha build, tearing threshold is fragile, tune friction, scale and threshold per object. Wind setup credited to another creator (gated files).

### Hair dynamics trick

- **Node hair that reads as dynamic** (heard).
- Steps: on the character add a legacy particle system (hair, a kink, interpolated children) and turn on Hair Dynamics. A few long moving strands make viewers read the whole Geometry Nodes coat as dynamic.
- Principle: node hair follows the surface with no dynamics, so a handful of simulated hairs sells the secondary motion.
- Pitfall: legacy particle hair assumed to still exist in 5.2 (not run).

### Floating dust particles

- **Slow drifting debris volume that adds depth**, rendered as tiny specks.
- Steps:
  1. Cube "Dust Box", S 4 to enlarge. Particles tab > New. Emission: Number 1000 then 500, Frame Start -100, End 0 (so it is full at frame 1), Lifetime 5000. Source > Emit From Volume.
  2. Physics (Newtonian): Brownian 25, Damp 0.05, Drag 0, Field Weights Gravity 0, normal and object velocity 0, Integration Time Step about 0.005 (all verified except the time step).
  3. Ico Sphere (Subdivisions 1) "Dust Particle", own collection hidden in viewport and render. Render As Object, pick it; untick Show Emitter in Render and Viewport Display; Scale about 0.01.
  4. Dust Box Object > Visibility > Ray Visibility: leave only Camera. Turn off the world for general lighting, camera with depth of field.
- Principle: Brownian gives wobble, damping and a tiny step make it slow float; a negative start frame pre-fills the volume; camera-only rays stop shadows and cut render time.
- Other tools: three.js Points or InstancedMesh with a small random walk and drag; Unity VFX Graph or Godot GPUParticles3D box emitter with zero gravity. Untested.

### Particle explosion with random colours

- **A sphere bursts into hundreds of random bricks**, each with its own colour (Blender 4.1).
- Steps:
  1. UV Sphere "Emitter"; brick objects in a collection "Particles". Particles tab > New: Number 1000, Frame Start 1, End 5, Lifetime equal to the scene length (72; a lifetime of 50 stopped the bake at frame 57).
  2. Velocity: Normal 20 m/s, Randomize 20 (verified). Physics > Brownian about 20 (150 twirls).
  3. Render As > Collection, pick "Particles", Pick Random on, Collection Scale 0.05 to 1. Rotation panel: tick Rotation and Randomize. Go back to frame 1, Physics > Cache > Bake (delete the bake before changing anything).
  4. Untick Show Emitter in Render and Viewport Display; hide the particle collection in viewport and render (instances still appear).
  5. Colour: plastic material on a brick, Color Ramp into Base Color, Fac from Object Info > Random, a few bright stops, Distribute Stops Evenly, Linear to Constant. Select the other bricks, the source brick last, `Ctrl+L` > Link Materials.
- Principle: a particle system instances a collection (swappable); outward normal velocity gives an even burst; Object Info Random is per instance.
- Other tools: Unity VFX Graph and Godot GPUParticles3D burst with random mesh pick; three.js `InstancedMesh.setColorAt`. Untested.
- Pitfall: lifetime shorter than the scene silently truncates the bake; Random varies per instance only, not across a merged mesh; for big counts use Geometry Nodes (the timeline bake is slow).
