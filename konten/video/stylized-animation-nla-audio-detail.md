# Stylized animation detail: actions, NLA, mocap, audio and procedural motion

Full step-by-step recipes. Open when setting up slotted actions, NLA mixing, Rokoko retarget, audio-driven shape keys or procedural wind and exact settings matter.

Values marked `verified` were read from a frame; `heard` ones were only spoken, and an entry tagged `(heard)` has no value seen on a frame. Checked against Blender 5.2 where a route moved; caveats stay with each recipe.

## Actions, NLA and mocap

### Slotted actions

- **One Action for a whole character** (Blender 4.4+; in 5.2 actions are always slotted, so there is nothing to enable).
- Steps:
  1. Action Editor: the slot selector sits next to the action name; the NLA shows the slot under the action. Slots also appear in Object, Material and Data properties > Animation.
  2. Create one action "character" with slot "body" (key with auto-key). Select the head, switch the Action Editor to "character", New Slot "head", keyframe. No new actions appear.
  3. Shader key (a face-plane image-sequence offset): Material properties > Animation, pick "character", New, slot "facial animation", right-click > Insert Keyframe.
  4. Camera: keying location creates "camera action" with slot camera; keying focal length 50 to 100 mm adds slot "lens" automatically. For a parent empty choose the same action in Object properties > Animation, New slot "cam control", `K` for location and rotation.
- Principle: slots separate the animated data-blocks inside one action, so objects share one clip and the NLA stays clean (old files show a pile like CubeAction, TextureAction, ShaderNodetreeAction with "Legacy Slot" on each).
- Other tools: Unity clips with several targets and Unreal Sequencer tracks.
- Pitfall: same-object properties slot automatically; shader keys and mixed object types need manual slots. NLA Active Strip panel shows Action and Slot fields.

### NLA mixing: Hold Forward, influence, Combine

- **Idle that fades into a wave over 15 frames, and layers on top.**
- Steps:
  1. Strip fields: strip Frame Start and End only place and trim; Action Clip Frame Start and End choose which source frames play (start 50 skips 50). Playback Scale is the recommended speed control (2 is twice as slow). Repeat repeats the clip; Sync Length on by default. `Tab` into a strip to edit it; avoid the Dope Sheet Action Editor, which makes a stray strip.
  2. Idle on its own track, `Shift+A` add Wave on a new track. The top clip hides the lower one, so Extrapolation = Hold Forward (Blending Replace, Blend In/Out 0, Auto Blend off).
  3. Do not use Blend In/Out or Auto Blend. Check Animated Influence: influence 0 keyed at frame 50, 1 at 65, so the wave fades in over 15 frames; change easing from linear in the Graph Editor.
  4. Replace only overrides channels that clip has keys for: a rotation clip with no location keys lets a bobbing location clip show through. Insert a Z location key in it (strip, `Tab`, `I`, `Tab`) to stop the bob, or use Combine.
  5. Layer on top: Action Editor with the armature selected, New action "look up", key the head bone, Push Down in the NLA, Blending = Combine, `Tab` and add head motion.
- Principle: a keyframed influence is an ordinary curve, so you control transition shape and length; a clip only overrides the channels it keys.
- Other tools: keyframed blend weight on a Unity Animator layer or Godot AnimationTree blend.
- Pitfall: extrapolation Nothing shows the lower track until the next clip and then jumps; Hold also holds before. A walk cycle with no head keys lets the head follow whatever is under it. Add, Subtract and Multiply are rarely useful. 4.4 panels; 5.2 layout unchecked.

### Mocap retarget with Rokoko

- **Video or webcam mocap onto a stylized rig**, free capture plus the free retarget add-on.
- Steps:
  1. Capture on a tripod, full body in frame, no dark clothes, no long occlusions. Processing is about 3:1 (30 s takes about 90 s). In Rokoko Studio check the foot-lock bars so foot sliding is removed at the source.
  2. Export tab: FBX, Skeleton target Newton, naming Mixamo, Reference pose T-Pose, FBX Binary, FBX201600, Framerate 100, Include reference pose on, Use constant key reducer on (verified).
  3. Import the FBX. Rokoko add-on panel: Source = the mocap armature, Target = your rig. Build Bone List (bone map such as LeftHandRing1 to mixamorig:LeftHandRing1; blank rows are fine), tick Auto Scale (untick if the character flies around), Use Pose: Current, Retarget Animation. Live streaming: Rokoko Studio Live, port 14043, scene scale 1.0, Start Receiver.
  4. Fix leftovers (knees through ground) with a Combine NLA layer that raises the hip bone.
  5. Auto-Rig Pro Remap (paid) does the same: Source mixamorig:Reference, Target rig, Build Bones List, Re-Target.
- Principle: map names once, bake the retargeted clip, clean up in layers.
- Other tools: Unity Humanoid retarget, Unreal 5 IK Retargeter, both import the same FBX.
- Pitfall: the Studio is beta and the add-on was not checked on 5.2 (Blender 3.4 and 4.3 frames). Sponsored video.

## Audio and procedural motion

### Shape key driven by audio

- **Beats open an egg**: music drives a shape key, no hand keying.
- Steps:
  1. Model the egg and chick, join with the egg second (active). Mesh data > Shape Keys: Basis plus "Open"; in edit mode lift the shell and chick parts so the chick shows. Shell: Solidify Thickness 0.01 m, Offset -1, Fill Rim on.
  2. Armature with one bone "Driver". Right-click the Open key's Value > Add Driver: Scripted Expression `var`, variable type Single Property or Transform Channel on the Armature, Bone Driver, Z Location (World Space).
  3. Pose mode `I` for location, delete the other channels so only the driven axis stays. Graph Editor: Channel > Sound to Samples (Key > Bake Sound to F-Curves before 4.1), Lowest 20, Highest 200, Attack 0.005, Release 0.200, Threshold 0 (verified), pick the music file.
  4. Pose Context > Bake Action (`F3` "bake action"): Only Selected Bones off, Bake Data Pose, Start 1 to the end of the song. Delete every channel except the driver location and scale the curve in Y until it peaks at 1 (the baked curve peaked near 0.5).
  5. Audio only plays if added in the Video Sequencer (Add > Sound, same file, start 1).
  6. Wave: each ring is a parented Empty (Row.000 to Row.004), keys offset 2 to 4 frames per row; duplicate the driver bone per row and offset its keys.
- Principle: the bone location is the single driver value; baked sound is an editable curve and the driver maps it to 0 to 1.
- Other tools: three.js `morphTargetInfluences` from an AnalyserNode band, Godot spectrum analyzer into a blend shape, Unity `GetSpectrumData` into a blend shape weight. Untested.
- Pitfall: the 2.80 frames use Auto Smooth, removed in 4.1 (use Shade Auto Smooth or Smooth by Angle). Bake Sound to F-Curves is now Channel > Sound to Samples in the Graph Editor (`graph.sound_to_samples`, seen in 5.3).

### Procedural wind on instances

- **Grass or feathers that sway forever**, in Geometry Nodes, no keys (Blender 5.2 frames).
- Steps:
  1. After Instance on Points add Rotate Instances.
  2. Scene Time Frame > Math Divide by 125 (feathers 350) > Combine XYZ X; add that vector to Position (Vector Math Add) > Noise Texture (3D, fBM, Normalize on, Scale 5, Detail 2, Roughness 0.5, Lacunarity 2, Distortion 0) Vector.
  3. Noise Color > Vector Math Subtract with a vector of 0.5 (Math Add 0.0 + 0.5) to centre on zero > Rotate Instances Rotation (Local Space on).
  4. Expose the Divide value as group input "Animation Speed" and wrap Rotate Instances in a Switch (Geometry) with a Boolean "Animation Toggle".
- Principle: noise sampled at position plus time on X drifts smoothly across the field; subtracting 0.5 makes instances lean both ways.
- Other tools: vertex shader rotating instances by simplex noise(position + time) in three.js or Crucible, Unity or Unreal shader graph with a Time node. Untested.
- Pitfall: a bigger divisor is calmer. Pin and rename the modifier so the node group matches the stack.
