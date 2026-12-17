---
name: rokoko-retarget
description: Retarget motion-capture animation onto a Blender character with the free Rokoko Studio Live plugin (Rokoko/rokoko-studio-live-blender). Use when a host or character needs natural gestures (pointing, presenting, walking, talking idle) instead of stiff hand keyframes. Also for "retarget animasi", "mocap ke Blender", "gerakan karakter natural", "Mixamo ke Blender". Import the clip, build the bone list, verify the mapping, retarget, done.
license: LGPL-3.0
---

# Rokoko retarget — mocap onto your character

> **Installed 2026-11-17 (audit: CLEAN with notes) — Rokoko Studio Live for Blender 1.4.4.**
> Repo `github.com/Rokoko/rokoko-studio-live-blender`, 519 stars, LGPL-3.0, commit `a0741767` (release 1.4.4, 2026-11-12). Installed at `~/.config/blender/4.0/scripts/addons/rokoko_studio_live_blender` (Blender 3.3–5.2 supported, so 4.0.2 is fine). Audit source: `~/workspace/rokoko-blender`.
> **Audit notes:** retargeting is fully local and needs no account. `requests` is already in Blender 4.0.2's Python (2.27.1); `boto3`/`gql`/`cryptography` are missing but their imports are guarded — only the login / live-streaming features stay unloaded, retargeting is unaffected. The auto-updater is disabled (`resources/no_auto_ver_check.txt` created — it would otherwise download release zips from GitHub on its own). `login_manager.py` disables SSL verification for its AppSync websocket and ships Rokoko's own public AppSync key — never log in to a Rokoko account on this VM, so neither is exercised. The receiver listens on UDP 14043 only when live streaming is started; we never start it. The library manager pip-installs missing libs with a `sudo` fallback — it never runs here because `requests` is present.
> **Proven 2026-11-17:** two procedural Mixamo-named armatures (source animated, target 0.85x scale + offset), `build_bone_list` + `retarget_animation` headless (`blender -b`). Arm raise −1.2 rad about Y and leg step +0.6 rad about X transferred exactly: target quaternions `(0.825, 0, -0.565, 0)` and `(0.955, 0.296, 0, 0)` at frame 24. Proof file `/tmp/rokoko_retarget_test_v4.blend`.

## Workflow

1. **Get a clip.** No-account sources, in order:
   - **Quaternius Universal Animation Library 1 + 2** (CC0, pay-what-you-want, $0 download at quaternius.com / itch.io): 120 + 130 clips — walk, run, idle, pointing, presenting, emotes, combat. Download the pack in a browser, it is a plain file download.
   - **Mixamo** (free, needs a free Adobe ID — the user downloads the FBX in a browser): huge library, search "pointing", "presenting", "talking", "walking". Import with **Automatic Bone Orientation** enabled.
   - Cinevva's CC0 catalog (same Quaternius clips on a CDN) needs an API key just to list — not a no-account source, skip it.
2. **Import the clip** into a fresh Blender file (`File > Import > FBX`, or GLB for glTF clips). The clip brings its own armature with an action. Keep it as the **source** armature; do not edit it.
3. **Set source and target** in the Rokoko panel (3D Viewport > N > Rokoko > Retargeting), or in a script:
   `scene.rsl_retargeting_armature_source = <source armature object>`
   `scene.rsl_retargeting_armature_target = <your character armature>`
   `scene.rsl_retargeting_use_pose = "REST"` (both armatures in the same rest pose first)
   `scene.rsl_retargeting_auto_scaling = True` (different heights)
4. **Build the bone list:** `bpy.ops.rsl.build_bone_list()`. **VERIFY the mapping before retargeting** — read `scene.rsl_retargeting_bone_list` (each item: `bone_name_source`, `bone_name_target`, `bone_name_key`). Auto-detect mis-mapped once in our tests: source `LeftArm` → target `LeftShoulder` (key `leftUpperArm`), because Rokoko's alias list treats `LShoulder` as an upper-arm name. If an upper-arm maps to a `*Shoulder` bone, set `item.bone_name_target` to the matching `*Arm` bone. A wrong mapping retargets the motion onto the wrong bone and the bake looks dead.
5. **Retarget:** `bpy.ops.rsl.retarget_animation()`. The target gets a new action named `<source action> Retarget`. Check it: `target.animation_data.action`, count its fcurves, and sample a pose bone quaternion at a mid frame against the source.
6. **Use it:** the retargeted action is a normal Blender action — trim it to the scene's frame range, blend it with hand keyframes for the fingers/face, and render as usual.

## Blender gotcha that will waste an hour if you miss it

- **Pose bones default to `rotation_mode = "QUATERNION"`.** Euler keyframes on a quaternion-mode bone are phantom: they show up when you read `rotation_euler`, but the bone's real transform (and anything that bakes or constrains it) reads the quaternion, which stays identity. Our first three retarget tests "proved" the bake was broken — the bake was fine, the test animation was a phantom. **Always set `pb.rotation_mode = "XYZ"` before keyframing `rotation_euler`, or keyframe `rotation_quaternion`.** Real mocap FBX/GLB files store quaternions, so this only bites hand-made test rigs.

## Speed — why this is the #2 install

- A pointing / presenting / walk gesture hand-keyframed from zero costs 1–2 hours and still looks stiff (that is exactly what the engine test clip suffered from). The same gesture from a CC0 clip is: import (~1 min) + build bone list + verify mapping + retarget (~2 min). The host can walk into the workshop, point at the piston and present the engine with real human motion instead of linear keyframes.
- Reusable: once the host rig is mapped, every new clip is the same 3-minute retarget. Build a small library of the host's recurring gestures (point, present, nod, walk-in, thumbs-up) and reuse them across explainer videos.

## Finish

Report the clip used (name + source + license), the bone-list mapping you verified, the target action name and fcurve count, and one sampled quaternion proving the motion transferred. Never claim a retarget worked from `{'FINISHED'}` alone — the operator returns FINISHED even when the baked curves are identity.
