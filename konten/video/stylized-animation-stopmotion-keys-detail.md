# Stylized animation detail: stop-motion, keys and Graph Editor

Full step-by-step recipes. Open when building clay boil, stepped blocking, Stop-Mo, keying sets, handle shaping or the ball bounce and exact values matter.

Values marked `verified` were read from a frame; `heard` ones were only spoken, and an entry tagged `(heard)` has no value seen on a frame. Checked against Blender 5.2 where a route moved; caveats stay with each recipe.

## Stop-motion and stepped looks

### Clay fingerprint and boil jitter

- **Clay surface that looks re-sculpted every two frames**: a fingerprint texture that shifts and a displacement that wobbles, on a stop-motion character.
- Steps:
  1. Shader Editor: Mapping node (Type Point, Scale 1.5 on all axes, verified) feeding the Fingerprint image texture. Hover Rotation Z, press `I` every 2 frames for 4 keys (0, 90, 180, 270 degrees, verified at 270).
  2. Displace modifier with a Clouds texture (Noise Basis Blender Original, Type Soft, Grayscale, Size 0.25, Depth 2, Nabla 0.03, verified). Key the Displace Strength (0.05, 0.10, 0.01, 0.075 over frames 1 to 8, verified) or the texture Size up and down the same way. Keep Strength low and limit it with a vertex group so eyes, mouth, ground and background stay still.
  3. Graph Editor: select all those keys, `T` > Constant. Then Modifiers tab in the `N` sidebar > Add Modifier > Cycles so it loops forever (the Cycles step was heard, not framed). Select the Mapping node so its curves show.
  4. Scene at 12 fps (or 24 fps with 2-frame holds).
- Principle: clay stop motion has no tweening and no motion blur; holding values for 2 frames while the print texture rotates reads as hand-touched.
- Other tools: in a shader, drive UV rotation and a noise seed from `floor(time * 12)`; three.js and Godot use the same time quantize. Untested.
- Pitfall: high Displace strength tears dense meshes; the Clouds texture is a legacy texture and was not run in 5.2.

### Block in Constant, then splines, then Bezier

- **Stepped blocking order**: the order to start every rig animation, so timing is judged before easing hides it.
- Steps:
  1. Learn the controls first: `G`/`R` in Pose Mode, `Alt+R`, `Alt+G`, `Alt+S` reset rotation, location, scale.
  2. Layout: camera view on top, Dope Sheet and Timeline below. Animate only what the camera sees.
  3. Timeline > Keying > Active Keying Set = LocRot, then Auto Keying on (see the keying set entry).
  4. Block key poses big to small: head first, then eyelids and brows, with ears or other secondary parts lagging the head turn.
  5. Dope Sheet: `A`, `T` > Constant. Play the stepped blocking and fix timing by moving keys.
  6. Add in-betweens on arcs. If the stepped look is too sparse, undo Constant, walk backwards through the shot adding keys at the important points, set Constant again. There is no right key count.
  7. Dope Sheet: `A`, `T` > Bezier for everything, then shape handles (next entries).
- Principle: easing cannot hide a timing mistake in stepped view; everything moves in arcs and poses are held, not constantly moving.
- Other tools: for a stop-motion look keep the Constant result and animate at 24 fps so a jittery and a smooth version are one switch apart (12 fps is the traditional rate).
- Use when: any rig; loop a reference GIF for the blocking pass.

### Stop-Mo: one-click stepped animation

- **Stepped (on twos or fours) character animation with a free panel** over the built-in Stepped Interpolation modifier, camera stays smooth.
- Steps:
  1. Install the zip (Edit > Preferences > Add-ons > Install from disk). Panel "Stop-Mo" in the 3D View `N` sidebar. Select the rig.
  2. Add/Remove Modifiers: Apply Steps, Remove Steps, Select Objects, Toggle Preview. Controls: Step Amount 2.00, Frame Offset 0, Influence 1.00, Start Frame 0, End Frame 250 (verified; the 5.1 build also shows Target Filters: Object Level Transforms, Only Selected Bones, Only Shape Keys).
  3. By hand, no add-on: Graph Editor > select F-curves > Add F-Curve Modifier > Stepped Interpolation, Step Size 2.
  4. Reapply after changing any setting.
- Principle: real stop motion moves the puppet every second frame; key on even frames because a key on frame 3 is skipped by a step of 2. When the shot starts at frame 1, set Frame Offset 1 so keys land on even numbers.
- Other tools: three.js `t = Math.floor(t * 12) / 12` for the character mixer only; Unity Constant tangent, Godot Nearest track, Unreal Constant curve. Untested.
- Pitfall: Only Shape Keys + Remove Steps keeps corrective shape keys smooth. Head on ones with body on twos gives a jiggly look. Add-on is open code, author gives no long-term support; confirm it installs on 5.2 (unverified).

## Keys and the Graph Editor

### Keying sets and Only Active Keying Set

- **Keys only on the channels you animate**, so the Graph Editor stays readable.
- Steps:
  1. Record dot (Auto Keying) on in the Timeline. Open the Keying popover > Active Keying Set. Seen list: Available, BBone Shape, Delta Location/Rotation/Scale, Location, Rotation, Scale, Location & Rotation, Location & Scale, Location Rotation & Scale, Rotation & Scale.
  2. Open the arrow beside the record button and tick Only Active Keying Set. Without the tick, rotating a bone still keys all 9 channels (verified).
  3. Choices: Rotation for a single-property pose, Location & Scale for a bounce, LocRot for characters (keeps scale out of the Dope Sheet).
  4. Rig-aware walk set-up: in Pose Mode, `N` > Item, right-click Location and Rotation > Insert Keyframes on the foot IK bones, Rotation on both heels, Location and Rotation on the torso, Rotation on the hips, all at frame 1. Active Keying Set = Available, Only Active Keying Set on: now only channels that already hold a key get new keys (the Available choice was heard).
  5. One-off key: right-click a single field (for example Rotation X) > Insert Single Keyframe; plain Insert Keyframes keys all three axes.
  6. Rotate in Local orientation so one Euler channel changes.
- Principle: the set decides which channels may be keyed; the checkbox forces auto-key to obey it.
- Other tools: no keying sets in Unity, Unreal or Godot; add tracks only for what moves.
- Pitfall: set it before posing; fix a stray key by box-selecting the frame in the Timeline and `G`. The Keying popover and the auto-key options were reorganised in 4.2 and later, so look by name (5.2 layout unchecked). Auto Keying menu moves are inferred.

### Handle shaping: ease, overshoot, rest

- **Soft, weighted motion from blocked poses**, in the Graph Editor.
- Steps:
  1. Header: Only Show Selected on (arrow-cursor icon), so one control's curves show. `Shift+H` isolates a channel, `Alt+H` brings the rest back, `Period` (or View > Frame Selected) frames the selection. Delete channels a control does not use (`X` on Location curves of a rotate-only bone). Flat curves mean no animation.
  2. Interpolation `T`: Bezier (default), Linear (robotic), Constant (hold). Handle type `V`: Automatic moves both handles together; Free lets each handle move alone. For a hard impact switch the landing key to Free (or Vector) and pull the handles down so the value stops dead instead of easing through the floor (verified on the chicken bounce).
  3. Click the centre of a key to select both handles; `G`, `R`, `S` move them together. `S` then `X` stretches handles horizontally for a longer ease and a built-in pause.
  4. Overshoot: drag the key and handle past the target, then put a key back at the value. Rest: `Shift+D` a key and move it on X, or scale its handles wide. Delete keys that do not change the curve.
  5. Pivot menu (Graph Editor header) = Individual Centers so scaling keys scales each one, not the group.
  6. Dope Sheet > Key > Clean Keyframes removes redundant keys.
- Principle: a body winds up slowly, snaps, then settles; linear is robotic, default Bezier is sluggish, so hand-shape the handles. Robot or mechanical parts use Linear on purpose (verified on a mech Body curve, frames 1 to 30).
- Pitfall: do the big mover (head turn) first and time-lapse the rest; beginners keep everything moving and forget rests. No overshoot numbers were given.
- Other tools: Unity and Godot have the same tangent modes; three.js `InterpolateLinear` versus smooth for mech parts. Untested.

### Ball bounce with squash and stretch

- **Looping 28-frame bounce, blocked then eased**: the first full animation exercise.
- Steps:
  1. Keying set Location & Scale, Auto Key on, Only Active Keying Set on. Keys at frames 1, 14, 28 (`I`); at 28 move the ball up on Z. Select all, `Shift+D`, drag the copy to cover frame 1 so it loops. Start 1, End 28.
  2. Frame 14 (contact): Scale tool, squash Z down, widen X and Y from the top view to keep volume (Resize panel X 1.442, Y 1, Z 1 seen). `Alt+S` clears scale at frames 8 and 20 so the squash does not carry over. Frame 8: stretch Z up; copy that key to frame 20 with `Shift+D`.
  3. Graph Editor: delete X and Y Location curves, keep Z. Pivot = Individual Centers. Select the top-of-arc keys, `S` `X` to widen them so the ball hangs; tighten the bottom key so it snaps into the ground by about frame 10: hit, hold, pop up fast, hang, fall slowly.
  4. Z scale curve: select both handles at the contact key, Key > Handle Type > Vector so the sides move independently, then pull. Rotate and scale X/Y handles with `R` and `S` until the three scale curves agree. Final check in Front view.
- Principle: block extremes first, pose squash and stretch second, spend time on speed in the Graph Editor; squash trades height for width.
- Other tools: the same is an AnimationCurve in Unity or Godot Bezier tracks plus a scale track. Untested.
- Pitfall: never squash only Z; check the top view.
