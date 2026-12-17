# Stylized animation detail: loops and secondary motion

Full step-by-step recipes. Open when building a walk cycle, pivot flipper, Mograph Array loop, follow-through offset, coffee wobble or anime tear and exact frames/values matter.

Values marked `verified` were read from a frame; `heard` ones were only spoken, and an entry tagged `(heard)` has no value seen on a frame. Checked against Blender 5.2 where a route moved; caveats stay with each recipe.

## Cycles and loops

### Walk cycle polish

- **Hip roll, key cleanup, toe fix and torso hang on a four-pose walk**: small steps that make a cycle read as walking.
- Steps:
  1. Hips: Graph Editor, Only Show Selected, hips selected, Local orientation, rotate on the green circle (Y Euler Rotation); `Shift+H` all other channels (verified). Keep hips at 0 on contact frames and rotate toward the weight-bearing leg on each Pass pose. Delete unused keys.
  2. Dope Sheet > Key > Clean Keyframes.
  3. Toes dipping through the floor: key the toe IK control, rotate it up at the dip, `Alt+R` it on the next frame.
  4. Torso: animate only Z Location; delete the X and Y curves and the middle key of each bounce. Select all torso keys, Pivot = Individual Centers, `S` to scale handles out for more hang time (cartoony bounce; Z seen at 0.17089 m).
  5. Loop close: paste frame 1 with plain Paste Pose on the closing frame and set scene End one frame earlier so there is no double frame.
- Principle: fewer keys with shaped handles are easier to edit and read as intent.
- Pitfall: big cartoon feet clip the floor; toe control keys fix it.

### 16-frame box-character walk

- **Looping walk with weight shift, head wobble, flap lag and squash on an IK rig**, keyed with Insert All.
- Steps:
  1. Put a walk reference (the Animator's Survival Kit walk) in an Image Editor, flip it horizontally, animate from the Right view (numpad 3). Frame Start 0, End 16, 24 fps.
  2. Pose Mode, `A`, `I` > Location, Rotation & Scale at frame 0: one foot forward and one back, arms opposite. Frame 8: swap feet and arms, key. Select the frame-0 keys, `Shift+D`, drag to frame 16, then set End to 15 so the repeated pose is not played twice.
  3. Hips up between contacts (frames 4 and 12), legs bend through. Front view: hip rotates onto the weight-bearing foot at 0, other side at 8. Head bone matches the hip. Flaps tuck in at 4, down at 12.
  4. Dope Sheet: offset flap, neck/hip and hand keys by 1 to 2 frames (hands 2) for follow-through. Root Z scale slightly below 1 on the down frames for squish; exaggerate by scaling those keys in the Graph Editor with Pivot = Individual Centers.
  5. Graph Editor with Only Show Selected off, `A`, `Shift+E` > Make Cyclic (adds a Cycles modifier to every curve), then set End back to 16 to remove the pause at the loop point.
- Principle: five poses (contact, down, passing, up, contact), channel offsets give overlap, the cyclic modifier makes the loop endless.
- Other tools: key the same five poses in an engine clip, set it to loop, offset secondary bones by 1 to 2 frames. Untested.
- Pitfall: with auto-key off the head bone gets only 3 keys; a duplicated end frame stutters unless End is 15.

### Pivot flipper animation without a rig

- **Swimming creature from nested rotations**: a manatee circles and flaps its fins with no armature.
- Steps:
  1. Fin origins at the joint (tip), fins parented to the body. Empty at scene centre, body parented to it (Keep Transform).
  2. Key Empty Y rotation 0 at frame 1 and 360 at last frame + 1 so the loop does not hold. Key the body's own Y rotation the same way, slightly out of sync.
  3. Right-click a single field > Insert Single Keyframe, then `Shift+E` > Make Cyclic. Fins: key X rotation in and out, Make Cyclic, shift timing per fin.
  4. Second creature: duplicate it with its Empty and shift the Empty's keys to sit opposite.
- Principle: nested rotations (orbit Empty plus own spin) replace a rig; origin placement is the joint.
- Other tools: Group > mesh with offset pivot in three.js and any engine; loop the clip. Untested.
- Pitfall: a Mirror modifier on a fin only works if the fin origin is not moved off the body origin; set the body as the mirror object. (heard)

### Mograph Array twirl loop

- **Five cards that twirl, hold and spin once, from two keyed curves.**
- Steps:
  1. Cube, add the Mograph Array modifier (free add-on). Mode Line, Count 5, Distance Type Relative, Y 1.25, X 0, Rotation Style Increment (not Constant).
  2. Timeline 1 to 170 at 24 fps. Rotation Y: 0 at frame 1, -16 at 48, the same at 96 (hold), 0 at the end; rotate the first and last handles slightly for overshoot and scale handles up with Individual Centers so it starts soft and snaps in.
  3. Object Y rotation: key near frame 60, -10 degrees at 96 for anticipation, 360 near 144, one more at the end, one key pulled up for overshoot.
  4. Card: cube thin in Y and tall in Z, `Ctrl+B` on 4 edges, Bevel modifier 0.5 with 2 segments, Subdivision Surface. Instance Object > Object for one card, Collection for a set (then switch Distance off Relative and use Offset X 1 m, or Length). Array Type Iterate walks the set, Random picks by Seed.
  5. Background plane: Mapping > Separate XYZ > Z into Gradient Vector, Color Ramp into Base Color (avoids Node Wrangler guessing).
- Principle: key one transform on the base and let the array offset each copy; the whole animation is two curves.
- Other tools: rotation = base * index with one tween in three.js, Unity or Godot. Untested.
- Pitfall: with Collection mode the animation breaks until Distance is no longer Relative.

### Looping balls on curves

- **Perfect loop of balls travelling on curves through tubes**, closing exactly at frame 240.
- Steps:
  1. Bezier curve, Control Points > Set Handle Type Automatic; snapping on, build a 10 m sine-like curve (extrude 1 m with `E`, rotate 180 and -180 alternately, 10 times, Y scale 0.5 applied). Quad sphere radius 0.25 with a `Ctrl+B` seam.
  2. MoGraph Array modifier: Array Mode Curve, Curve Instance Mode Count, Count 10 (ten balls on a ten metre curve), Primary axis Y, secondary X, rotate 90. Scale 0.95 stops sphere intersection. Curve resolution 64.
  3. Scene end 239 (keys at 0 and 240). Sphere X rotation 0 to -1080 and MoGraph Offset 0 to 3, select all keys, `T` Linear, and `Shift+E` > Linear Extrapolation.
  4. Second curve: duplicate, rotate -180, offset 1 m; slide one ball's graph so balls sit on opposite sides. Camera: X 2 m at frame 0 to 6 m at 240 linear, Orthographic Scale 3.5.
  5. Tubes: Circle curve radius 0.25, cyclic off, delete the left point, rotate top and bottom points 45 and -45 for a half circle, use as Bevel Object (Geometry > Bevel > Object). Tilt 45 on the lower control points so the tube cups the ball. Join tubes (`Ctrl+J`), Solidify 0.05 m, Offset -1, Even Thickness on, then Bevel modifier; a second Solidify material slot index offsets the edge colour. Lift one curve 0.5 m on Z at one end for over and under crossings.
- Principle: whole-metre sizes and a count equal to the curve length make the offset loop exactly; linear interpolation and extrapolation avoid slowdown.
- Other tools: loop logic `(offset + i / count) mod length` ports to Unity, Godot or three.js code; the tube is a swept profile. Untested.

## Secondary motion and acting

### Offset keys for follow-through

- **Parts that follow the main mass lag 1 frame**: head and antenna land together, then the antenna keys move 1 frame later.
- Steps:
  1. Pose Mode, Auto Keying on. Block the bounce: head down at frame 1, `Alt+G` at 12 so it lands in the default pose, squash the antenna and head a little on landing, stretch at 16, `Alt+G`; move frame 16 keys to 20 with the Summary key and stretch out.
  2. Antenna keys: down on 12, up on 16 and stretched more. Keep all keys aligned while animating, offset at the end.
  3. Dope Sheet: select the antenna keys, `G` -1 or 1 frame (2 frames was too much at 24 fps).
  4. Graph Editor: `A`, `Period`, Pivot = Individual Centers, `S` `X` to scale slightly outward for more snap and ease in the middle.
- Principle: parts attached to a mass lag by 1 or 2 frames (overlap).
- Other tools: the same offset works in Unity Timeline, Unreal Sequencer or After Effects keyframes.

### Constant shape-key blink

- **Snappy stylized blink from two keys.**
- Steps: select the Eye object, Object Data > Shape Keys, key "Open" at 0 on frame 0 then 1 a couple of frames later. Graph Editor: select the keys, `T` > Constant.
- Principle: Constant pops from open to closed like a drawn blink.
- Pitfall: not made for slow-motion blinks. The Constant step was heard, not framed.

### Coffee wobble without a sim

- **Liquid surface that moves with the mug**, no fluid simulation.
- Steps:
  1. Coffee is a Circle mesh with Grid Fill. Two or three rotation keys on the disc tilt it toward and away from the camera, Auto Keying on.
  2. Subdivision, then a Displace modifier with very low Strength, Texture Clouds (Noise Basis Blender Original, Type Soft, Size 1.00, Depth 15, Nabla 0.03, verified).
  3. Key the texture Size, then in the Graph Editor add a Noise modifier on the Size channel (Blend Replace, Scale 10, Strength 2, Offset 0, Phase 1, Depth 0, verified).
- Principle: a jittering displacement on a tilting disc reads as liquid.
- Other tools: animate UV noise offset on the surface in a shader. Untested.
- Pitfall: the Clouds legacy texture was not run in 5.2 (inferred to exist).

### Anime tear on a path

- **Droplet that stays on any surface and rolls down a drawn path**, no fluid sim.
- Steps:
  1. `Shift+right-click` puts the 3D cursor on the face; add a tiny Cube there. Shrinkwrap modifier: Wrap Method Nearest Surface Point, Target the character, Snap Mode Outside Surface (use Outside if it fails), then Subdivision Surface and Shade Smooth: the cube becomes a drop.
  2. Shrinkwrap alone jitters when moved. Add > Curve > Bezier, delete its points, use the Draw tool with Surface as target and trace the route off the chin; pull the last handles off the surface in front view.
  3. Tear: Object Constraints > Follow Path, Target the curve, Forward Y, Up Z, Fixed Position on, Curve Radius and Follow Curve off (verified). It jumps to the world origin offset: zero its Location (alt-drag on X, Y, Z).
  4. Animate Offset Factor 0 to 1: slow roll then faster drop; scale handles in the Graph Editor and rotate the last key for a linear fall so it does not ease out.
  5. Scale keys: 0 at start, 1 by about frame 12, 0.5/0.5/0.2 two frames after the fall starts for a stretch. Noise F-curve modifier on each scale curve (higher scale, lower strength), copy the modifier to the others for the wobble (values heard).
- Principle: Shrinkwrap puts the object on the surface; a path you control gives timing.
- Other tools: three.js `CatmullRomCurve3.getPointAt(t)` plus a raycast, Unity spline or DOTween, Godot PathFollow3D `progress_ratio`. Untested.
