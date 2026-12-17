# Stylized animation, physics and jiggle recipes

Blender recipes for stylized character animation: stop-motion looks, key and graph habits, loops, secondary motion, NLA and slotted actions, mocap retarget, procedural motion, and cheap physics (jiggle, cloth, ragdoll, particles). Checked against Blender 5.2 where a route moved; values marked `verified` were read from a frame, `heard` ones were only spoken, and an entry tagged `(heard)` has no value seen on a frame. Exact builds and full settings live in the detail files at the end; this file keeps the decision, decisive values, and caveats.

## Stop-motion and stepped looks

**Clay fingerprint and boil jitter.** A fingerprint texture that shifts plus a wobbling displacement makes the surface look re-sculpted every two frames. Mapping node (Type Point, Scale 1.5, verified) feeds the Fingerprint texture; key Rotation Z every 2 frames (0, 90, 180, 270 degrees). Displace modifier with a Clouds texture, Strength keyed low (0.05, 0.10, 0.01, 0.075 over frames 1–8, verified) and limited by a vertex group so eyes, mouth, ground and background stay still. Set those keys Constant (`T`), add a Cycles F-curve modifier to loop (heard, not framed). Scene at 12 fps, or 24 fps with 2-frame holds. Clay stop motion has no tweening and no motion blur; holding values while the print rotates reads as hand-touched. High Displace strength tears dense meshes; the Clouds texture is legacy and was not run in 5.2.

**Block in Constant, then splines, then Bezier.** The order to start every rig animation, so timing is judged before easing hides it. Camera view on top, Dope Sheet/Timeline below; animate only what the camera sees; `Alt+R`/`Alt+G`/`Alt+S` reset pose channels. Active Keying Set = LocRot, Auto Keying on. Block key poses big to small: head first, then eyelids and brows, ears or other secondary parts lagging the head turn. Dope Sheet: `A`, `T` > Constant; play the stepped blocking and fix timing by moving keys. Add in-betweens on arcs — no right key count. Then `A`, `T` > Bezier and shape handles. Easing cannot hide a timing mistake in stepped view; poses are held, not constantly moving. For a stop-motion look keep the Constant result at 24 fps so jittery and smooth versions are one switch apart (12 fps is traditional). Loop a reference GIF for the blocking pass.

**Stop-Mo: one-click stepped animation.** Free panel for stepped (twos/fours) animation over the built-in modifier, camera smooth: Step Amount 2.00, Frame Offset 0, Influence 1.00 (verified). By hand: Graph Editor > Add F-Curve Modifier > Stepped Interpolation, Step Size 2. Reapply after changing any setting. Key on even frames — a key on frame 3 is skipped by a step of 2; if the shot starts at frame 1, set Frame Offset 1. Only Shape Keys + Remove Steps keeps corrective shape keys smooth; head on ones with body on twos gives a jiggly look. Open code, no long-term support; confirm it installs on 5.2 (unverified).

## Keys and the Graph Editor

**Keying sets and Only Active Keying Set.** Keys only on channels you animate, so the Graph Editor stays readable. Auto Keying on, set Active Keying Set in the Keying popover, and tick Only Active Keying Set beside the record button — without the tick, rotating a bone still keys all 9 channels (verified). Choices: Rotation for a single-property pose, Location & Scale for a bounce, LocRot for characters, Available so only channels that already hold a key get new keys (heard). Right-click a field > Insert Single Keyframe for one axis; rotate in Local so one Euler channel changes. Set before posing. The popover was reorganised in 4.2+, so look by name (5.2 layout unchecked).

**Handle shaping: ease, overshoot, rest.** Only Show Selected on; `Shift+H` isolates a channel, `Alt+H` restores, `Period` frames it. Delete unused channels; flat curves mean no animation. Interpolation `T`: Bezier (default), Linear (robotic — use on purpose for mech parts), Constant (hold). Handle type `V`: Automatic moves both handles together, Free lets each move alone; for a hard impact switch the landing key to Free or Vector and pull handles down so the value stops dead. Click a key's centre to select both handles; `S` then `X` stretches them for a longer ease and built-in pause. Overshoot: drag past target, key back. Rest: `Shift+D` a key along X or widen handles; delete keys that change nothing. Pivot = Individual Centers. Clean Keyframes removes redundant keys. Wind up slowly, snap, settle — default Bezier is sluggish. Big mover first; beginners forget rests.

**Ball bounce with squash and stretch.** Looping 28-frame bounce: block extremes first, pose squash/stretch second, spend time on speed in the Graph Editor. Keying set Location & Scale, keys at frames 1, 14, 28, copy to loop. At contact (14) squash Z down and widen X/Y from the top view to keep volume — never squash only Z; `Alt+S` clears scale at frames 8 and 20, stretch Z up at 8 and copy that key to 20. Keep only Z Location; widen top-of-arc handles so the ball hangs, tighten the bottom key so it snaps in by about frame 10: hit, hold, pop up fast, hang, fall slowly. Vector handles on the contact scale key let the sides move independently.

## Cycles and loops

**Walk cycle polish.** Hips rotate on Y (Local): 0 on contacts, toward the weight-bearing leg on Pass poses; Clean Keyframes. Toes through floor: key toe IK up at the dip, `Alt+R` next frame. Torso Z Location only — delete X/Y curves and each bounce's middle key, scale handles out for hang. Paste frame 1 on the closing frame, End one earlier (no double frame).

**16-frame box-character walk.** Five poses (contact, down, passing, up, contact), 24 fps, frames 0–16: pose at 0, swap at 8, copy 0 to 16, End 15 so the repeat is not played twice. Hips up at 4/12, head matches hip. Offset flap/neck/hand keys 1–2 frames; root Z scale below 1 on down frames. Make Cyclic on every curve, End back to 16. Auto-key off leaves the head only 3 keys.

**Pivot flipper animation without a rig.** Nested rotations replace a rig: fin origins at the joint, body parented to a centre Empty. Key Empty Y 0→360 at last frame + 1 (no loop hold); body Y the same, slightly out of sync; fins cyclic, timing shifted per fin. Duplicate opposite for a second creature. A Mirror modifier on a fin only works if the fin origin is not moved off the body origin; set the body as mirror object (heard).

**Mograph Array twirl loop.** Five cards twirl, hold, spin once from two curves: Mograph Array, Count 5, Rotation Style Increment (not Constant), frames 1–170. Rotation Y 0→-16 (48), hold to 96, back to 0; object Y -10 at 96, 360 near 144. Key the base; the array offsets each copy. With Collection instances the animation breaks until Distance is no longer Relative.

**Looping balls on curves.** Ten balls on a ten-metre curve close exactly at frame 240: End 239, keys 0/240, rotation 0→-1080, Offset 0→3, Linear + Linear Extrapolation. Count equal to curve length in metres makes it loop; tube build in detail file.

## Secondary motion and acting

**Offset keys for follow-through.** Parts attached to a mass lag 1 frame (2 was too much at 24 fps). Keep all keys aligned while animating, offset the secondary part's keys at the end in the Dope Sheet (`G` ±1 frame), then `S` `X` in the Graph Editor for snap and ease.

**Constant shape-key blink.** Key the eye shape key 0, then 1 a couple of frames later, `T` > Constant: pops open to closed like a drawn blink. Not for slow-motion blinks; the Constant step was heard, not framed.

**Coffee wobble without a sim.** Coffee is a Circle mesh with Grid Fill; two or three rotation keys tilt the disc with the mug. Subdivision, then Displace at very low Strength (Clouds texture), key the texture Size and add a Noise F-curve modifier on Size (Blend Replace, Scale 10, Strength 2, verified). A jittering displacement on a tilting disc reads as liquid. Clouds legacy texture not run in 5.2.

**Anime tear on a path.** Tiny cube + Shrinkwrap (Nearest Surface Point, Outside) + Subdivision = drop on any surface. Shrinkwrap alone jitters, so draw a Bezier route on the surface and Follow Path it (Forward Y, Up Z, Fixed Position, verified); zero Location after the origin jump. Offset Factor 0→1: slow roll, faster drop, near-linear end. Scale 0→1 by ~frame 12, stretch after the fall, Noise on scale curves (heard). No fluid sim.

## Actions, NLA and mocap

**Slotted actions.** One Action for a whole character (4.4+; 5.2 always slotted, nothing to enable). Slots (body, head, facial, camera, lens…) separate data-blocks in one clip, keeping the NLA clean vs a legacy pile with "Legacy Slot" each. Same-object properties slot automatically; shader/mixed types need manual slots.

**NLA mixing: Hold Forward, influence, Combine.** Strip frames place/trim; Action Clip frames choose source frames. Playback Scale is speed (2 = twice as slow); `Tab` into a strip to edit (Dope Sheet Action Editor makes a stray strip). Idle below, Wave above, Extrapolation = Hold Forward, Replace. No Blend In/Out or Auto Blend: key Animated Influence 0@50→1@65 for an eased 15-frame fade. Replace overrides only keyed channels — an unkeyed bob shows through; add a Z key or use Combine to layer. Nothing extrapolation jumps; Hold holds before too. Add/Subtract/Multiply rarely useful. 5.2 layout unchecked.

**Mocap retarget with Rokoko.** Tripod, full body in frame, no dark clothes/long occlusions; processing ~3:1; check foot-lock bars so sliding dies at the source. Export FBX (Newton, Mixamo naming, T-Pose, 100 fps), then Rokoko add-on: Build Bone List (blank rows fine), Auto Scale on (untick if it flies), Current pose, Retarget. Live port 14043. Fix knees-through-ground with a Combine layer raising hips. Auto-Rig Pro Remap (paid) equivalent. Beta; not checked on 5.2; sponsored.

## Audio and procedural motion

**Shape key driven by audio.** A one-bone "Driver" armature drives the shape key Value (`var`, bone Z Location). Channel > Sound to Samples (20–200 Hz, Attack 0.005, Release 0.200, verified), Bake Action, keep only the driver channel, scale Y to peak at 1. Add the sound in the Video Sequencer or it will not play. Pre-4.1: Bake Sound to F-Curves; Auto Smooth removed in 4.1.

**Procedural wind on instances.** Rotate Instances after Instance on Points, driven by Noise at Position + Scene Time/125 (feathers 350) on X, centred by -0.5, Local Space on. Expose divisor as "Animation Speed" (bigger = calmer) plus an "Animation Toggle" Switch. Pin/rename the modifier.

## Physics and particles

**Rigid-body spring jiggle.** Two cubes scaled to Start/End bones, Active, fixed end Animated and keyframed still, Connect Generic Spring (X/Z Angle; Stiffness 100, Damping 1, heard), Connect Point, Child Of bones to cubes, cubes hidden. Animator moves only the main body; fast motion breaks it — raise substeps. Bone Dynamics Pro (paid) is direct.

**Box-proxy ragdoll.** Box proxies with gaps for the 0.04 m margin, plane Passive, boxes Active, origin to geometry or they spray out. Connect neighbours only (Point); Disable Collisions on all constraint Empties (`Alt`+Enter, verified). Each Connect makes an Empty — big rigs are tedious. 3.4 frames; 5.2 inferred.

**Jelly soft body with Cloth pressure.** Round Cube, Cloth then Subdivision (low-res sim), low stiffness (1/1/5/2), Pressure on (1, Scale 2) like air in a balloon so sides do not cave in. Bake All Dynamics. Bending 50 jitters; change one value at a time — numbers are scale-dependent; Edit Mode snaps to frame 1. Quality 3–4 for blobs. No engine equivalent (no internal pressure).

**Vertex groups and vertex parents on cloth.** "Balloon" group in Pressure > Vertex Group (verified); Property Weights groups stiffen antennas (grow selection 1–2 rings first). Self Collisions on or protrusions fold in. Vertex Parent (heard) makes an eye follow the deformed mesh.

**Cable with Hook, Cloth and Skin.** Edge strip, ends in "Pin" group, Hook to New Object each end, stack Hook/Hook/Cloth/Skin/Subdivision; hook Empties parented to bones. Cloth collides only on faces — a pure edge passes through; faces collide but lag. Do not scrub; play from frame 1.

**Wobbly ghost with a weighted Pin group.** Cloth above Subdivision, Pin graded 1→0.5→0.25, Tension/Compression 25 (verified), Shear/Bending 10 (heard). Spaced keys — a ghost never snaps; re-cache after key/range changes. Cloth under Subsurf is very slow.

**Cloth settings guide.** Colliders need Collision; sim starts frame 1 — return there after changes. Tension=stretch, Compression=collapse, Shear=diagonal, Bending=folding; change by 5–10; Quality 5, raise only for glitches. Weak-PC stack: Simple Subdiv, Cloth, Solidify (Even Thickness off or spikes), smooth Subdiv last. Internal Springs = jelly. Pressure 0/auto (50 often, verified); Scale 300 + Density 1 = water-filled; Gravity weight 0 = balloon. Cache start can be -60 (settled); re-bake after changes. Pin for flags, Sewing for patterns. Collision Quality ~8, Distance 0.001. Failures: not frame 1, collision off, Distance high. 4.4.1 panels, 5.2 heard same.

**Geometry Nodes cloth and tearing (experimental).** 5.2 alpha, values drift. Experimental on; Cloth Dynamics node: Stretchiness/Bendiness 0.25 realistic (1 = falls), Sub-steps 20/Constraint 5 (1/1 visibly poor), Tearing 1.05 holds, 1 tears at once. Peel: inflate shell along normals, shrink until collider blocks it, pull sideways with force + tearing. Houdini Vellum model; tune per object.

**Hair dynamics trick** (heard). A few legacy particle hairs with Hair Dynamics on make the whole static Geometry Nodes coat read as dynamic. Assumed to exist in 5.2 (not run).

**Floating dust particles.** Emitter Number 500–1000, Start -100/End 0 (full at frame 1), Lifetime 5000, Volume; Brownian 25, Damp 0.05, Gravity 0 (verified). Tiny ico-sphere instances (~0.01), Camera-only rays, depth of field.

**Particle explosion with random colours.** Number 1000, Start 1/End 5, Lifetime = scene length or the bake truncates silently. Normal 20 m/s, Randomize 20 (verified), Brownian ~20. Render As Collection, Pick Random; bake, delete bake before changes; hide emitter/collection. Colour: Object Info Random → Color Ramp (Constant), `Ctrl+L` Link Materials. Per-instance only; big counts → Geometry Nodes.

## Add-ons

- Stop-Mo: stepped animation panel (free on Superhive); free alternative is the Stepped Interpolation F-curve modifier.
- Mograph Array: array line, grid, ring, curve (free); Mograph Toolbox: fields and falloffs (paid).
- Bone Dynamics Pro: bone jiggle without rigid-body cubes (paid).
- Auto-Rig Pro: Remap panel for retargeting (paid); free alternative is the Rokoko add-on.
- Ultimate Animators Toolkit: graph editor cleanup (paid). Animation Layers: simpler layers than the NLA (price not stated).
- Rokoko Studio and Rokoko Blender add-on: free with an account; Rokoko Indie bundle is paid.
- Copy Global Transform: free, bundled (space switching, fixes foot jitter).

## Already covered elsewhere

- Generic Stepped Interpolation modifier, step sizes and Restrict Frame Range: [timing-and-graph-editor.md](timing-and-graph-editor.md).
- `I` and `K` keying menu in 4.1+: timing-and-graph-editor.md "Keyframe basics and Auto Keying".
- Make Cyclic, loop seam, Copy and Paste Flipped, four-pose walk (Contact, Down, Pass, Up): [cycles-and-locomotion.md](cycles-and-locomotion.md).
- Insert Single Keyframe with Linear Extrapolation loops: [stepped-2d-look-in-3d.md](stepped-2d-look-in-3d.md).
- Pose Library asset route and Bake Sound mouth puppet: use-3d-software `animation-and-nla.md` and `rigging-and-weights.md`.
- Texture face swap and blink basics: [acting-and-faces.md](acting-and-faces.md).

## Detail Files

Full step-by-step builds, exact verified/heard values, other-engine equivalents and pitfalls, split by subject. Open with `muse.read` only the one the current build needs:

- `~/workspace/custom-skills/video/stylized-animation-stopmotion-keys-detail.md` — clay boil, stepped blocking, Stop-Mo fields, keying-set list, handle shaping, ball bounce frames/values. Open when building any of those.
- `~/workspace/custom-skills/video/stylized-animation-loops-secondary-detail.md` — walk polish, 16-frame box walk, pivot flipper, Mograph twirl and looping-balls builds, follow-through, blink, coffee wobble, anime tear. Open for loop/secondary builds.
- `~/workspace/custom-skills/video/stylized-animation-nla-audio-detail.md` — slotted actions, NLA mixing, Rokoko export/retarget settings, audio-driven shape key, procedural wind node chain. Open for actions/NLA/mocap/audio work.
- `~/workspace/custom-skills/video/stylized-animation-physics-detail.md` — spring jiggle, box ragdoll, jelly, vertex groups, cable, ghost, full cloth settings reference, Geometry Nodes cloth/tearing shell and wind, hair trick, dust, particle explosion. Open for any physics/cloth/particle build.
