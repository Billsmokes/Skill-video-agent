# Lighting, render speed, color, geometry nodes and workflow recipes

Tricks for lighting, Cycles and EEVEE render cost, color management, the compositor, geometry-nodes environments and effects, and workflow habits. Checked against Blender 5.2: routes use 5.2 names, and where a video used an older name the old name follows "was". `(heard)` = no value was seen on a frame. `untested` = route only inferred.

This file is the short version. Full step-by-step recipes, exact frame values, other-engine equivalents and pitfalls are in the detail files at the end — open the matching one before building, scripting, or quoting a value.

## Lighting

- **Roles and classic setups:** add lights one at a time, others off. Key 25–45° off subject on the frame side with most space; fill opposite, dimmer, soft Area; rim Sun/Area behind and slightly high through the edge (also what makes fuzz/fur visible); background light separates; motivated = justified by a visible source. One job per light: shape, soften, separate or justify. Cool back + warm front + one accent from a third direction. Named: three-point, Rembrandt, butterfly, split, under-lighting, two-point, silhouette. Equal brightness, plain white = sterile.
- **Types, power, Exposure, Normalize:** Point watts, Size = shadow softness. Sun: only rotation matters, Strength ~10 bright (Filmic-era), Angle 0.5° default, 5–15 soft, 25 very soft (very high can glitch). Spot: Size/Blend. Area most used; shape shows in highlights/eyes; size softens; Spread 180. Area Portal in a window/wall opening cuts interior noise (needs World light). Mesh emission = exact shapes but noisy. Temperature (Kelvin, `Light.use_temperature`) replaces swatch: candle ~1800, warm lamp ~2700, daylight ~5500 (heard). Exposure only scales power — driver-copy it across a rig to dim keeping ratios. Normalize off: bigger = brighter; on: brightness stays, softness follows size. Size sets softness, then power sets brightness; Sun Strength ≠ watts. Filmic became AgX in 4.0 — same Strength looks different, judge by picture.
- **Ratio, falloff, colour:** inverse square (2 m = quarter of 1 m). Key:fill 1:1 flat, 1:2, 1:4 dramatic, 1:8 stylized. Complementary colours split background/foreground; warm foreground, cool background. Shapes read through shadow wrapping form, not brightness.
- **HDRI as fill, not the light:** Environment/Sky Texture in World, Strength 0.15–0.25 once lights carry the shot. HDRI-only is flat; low HDRI keeps reflections/fill, creative lights add shape. Model at real scale (DOF, Area size depend on it).
- **IES and gobos (Cycles only):** IES Texture node into Emission Strength for measured bulb falloff; Spot + image texture into strength casts a cookie pattern (animated leaf shadows = cheap cookie); physical cookie = holed object before light.
- **Cards and flags:** black Principled plane (Roughness 1, IOR 1, Alpha ~0.43) between light and subject kills a hotspot; hide from camera via Ray Visibility. White card = reflector bounce. Subtract before adding lights.
- **Light/Shadow Linking:** light affects only chosen objects/collections (Object Properties > Shading; Ctrl+L > Link Light, 4.3). Rim on characters only, eye-highlight Points, lights inside a bottle, cyc wall camera-only so sun passes. Cycles; EEVEE untested. Shipped 4.0.
- **Window glass:** Ray Visibility Shadow off on the pane — sun enters, pane stays visible (Cycles, heard).
- **Aim:** Track To constraint (Track -Z, Up Y). "Tri-lighting" extension builds three-point + Track To. Shift+T follow-cursor unverified.
- **Negative light power: unverified** in 5.2 Cycles/EEVEE — do not rely on it.
- **Light Groups (Cycles, since 3.2):** per-light passes (`Combined_<group>` in compositor) to brighten/flicker in post (Brightness/Contrast + Noise modifier) without re-rendering. Group field is under Object, not Light. EEVEE support untested.
- **Night:** colour contrast + soft light, cheat power. Night HDRI Strength 1, huge soft moon Area, blue/cyan/purple/pink palette + one orange accent, warm spots on characters, practical Points/Spots above realistic power, grunge cookie for clouds.
- **Cozy interior (heard):** HDRI ambient only, window Sun Angle 5–10°, dirt flag, hidden enlarged warm practicals, volume shafts, dust, soft DOF, tiny Glare/dispersion/grain. Principled Volume is slow.
- **Phone scans:** soft focus (F-Stop 1.5) + backlit Sun ~10, Angle 5–15, warm side Area 25 hides scan detail loss.

## Fog and volumes

Cheapest first: **Mist pass** depth fog in compositor (~1 s; Start/Depth/Falloff in World; animate if camera moves; no shafts) and **gradient emission** colour-only perspective (object space). Fakes: **array-sphere** translucent shells (Alpha 0.05–0.1, +2–3 s, no shafts), **camera-parented plane** layers (camera rays only, noise-broken alpha). Real volume cheaper: **camera-only volume** — Principled Volume Density 0.003 via Light Path Is Camera Ray mix, only Shadow ray visibility, Transmission/Volume/Transparent bounces 2 (~15% of volume cost saved). **Light-ray/ground fog:** blue volume Density 0.002, thin noise-density ground box, stretched-noise streak group; keep density very low, Cycles volumes are noisy. **Cone light ray:** GN cone + Principled Volume, noise squeezed by dividing X/Y by Z; Emission colour overrides base unless both linked; cheaper no-volume cone card is in `environments.md`. **Mesh-to-volume fog:** Mesh to Volume + Empty spherical/linear falloff (paid pack); spherical radius at max hides fog until Empty scaled.

## Render speed

- **Cycles checklist:** Noise Threshold 0.01 (frame value beats a transcript's 0.1), Max Samples 1000, Denoise on with Albedo+Normal, Max Bounces 12→8, Transmission/Volume/Transparent 0 or 2 where unused, Filter Glossy + Clamping for fireflies, Fast GI ~20% (trades accuracy), Persistent Data for animation (more VRAM), 4K textures only near/large, real lights over emissive meshes, Ray Visibility off unseen paths, bump over displacement, OpenEXR/TIFF, Vector Blur/Defocus in compositor over motion blur/DOF, Simplify caps. Tile size automatic since 3.0; Z pass is now Depth.
- **Light Tree** (default since 3.5, Threshold 0.01): many-light scenes get same noise at fewer samples (1000→600 in the example); single character gains little and can cost 10–15% more per sample; volumetric forest + HDRI + sheen got more fireflies — lower indirect, raise Filter Glossy, or switch off.
- **Denoise:** OIDN or OptiX (RTX only) with Albedo/Normal guides; low samples work (10 samples 14 s vs 500 at 5m22s in old route). Soft on straight edges, bubbles animated, not for blown-up stills.
- **Temporal denoise:** Developer Extras on, OptiX + Albedo/Normal, OpenEXR MultiLayer Float, Combined/Vector/Denoising Data passes, F3 "Denoise Animation" overwrites EXRs. Needs NVIDIA; verify operator shows in 5.2 F3 first.
- **75% render + upscale:** linked 100% scene composites the 75% render, Scale (Render Size, Stretch) + Box Sharpen Fac ~0.1. 20 s → 13.5 s example; heavy sharpen = halos. No Use Nodes checkbox in 5.x compositor.
- **Indirect Only + Alpha Over:** heavy far collection keeps shadows/bounce, hides from camera; composite layers, or baked planes offset in depth for DOF/parallax. Foreground camera passes must stay 3D.
- **EEVEE Next ray tracing/shadows:** Screen-Trace, resolution fraction is a divisor (1:16 = sixteenth), Fast GI Rays/Steps cost grows fast; shadow Rays max 4, Steps max 16, Jitter + Overblur; per-light Influence (Diffuse/Glossy/Transmission/Volume) cheats energy. Cycles look in EEVEE = bake lighting to textures, dynamic lights only on animated character.
- **EEVEE DOF legacy (2.93) sliders are gone** in 4.2+; DOF follows camera aperture. Do not use the old recipe as written.

## Cheap backgrounds

- **Baked 2D + normal map (heard):** transparent render = base colour, Workbench Normal matcap render = normal map, Images as Planes, Non-Color. Valid only facing camera.
- **Distance LOD swap:** GN distance-to-camera float as boolean Selection between 3D and 2D instances; Multiply (1,1,0) keeps cards upright. Single-camera only.
- **Camera culling (heard, unverified 5.2):** Simplify > Culling, Distance ~0.1; does not help dense GN systems — use a frustum raycast group there.
- **Mist depth as displaced plane:** colour + depth still, ~120-subdivision plane, depth → Displacement; small camera moves only.
- **Camera projection mapping:** Project From View UVs re-project one photo over rough boxes; stretches at grazing angles.
- **Decimate / photo cut-outs / flat displacement:** Collapse Ratio 0.25 repeated, Knife-cut windows/doors, depth-map displacement. Background only; photo carries detail, geometry carries big depth steps.

## Color and camera

- **View transform:** Standard blows highlights to cyan; AgX replaced Filmic in 4.0 (Looks: Punchy, High Contrast); ACES 2.0 new in 5.0, darker — Exposure ~0.75 + Curves. Working Space Linear Rec.709 default; change only at file start. Flat grey = log-like data, fix at grade. Test on a spectrum-to-white ramp + bright emissive tube.
- **Grade EXRs in Resolve** (or Fusion) on wide-gamut data, not baked 8-bit.
- **Glow/streaks/dispersion:** Glare Bloom/Streaks (Threshold ~5 so only highlights bloom), Lens Distortion Dispersion 0.015 subtle–0.15 strong; render highlight element alone on its own layer and bloom it independently. EEVEE Next has no Bloom checkbox.
- **Glass logo:** abstract world Environment Texture Strength ~3, Film Transparent, rotate Mapping Z for dark-with-side-highlights; environment is the look.
- **Compositor 5.x settings are input sockets**, not node properties — script `node.inputs['Size'].default_value` etc. Measured 5.2.2 defaults, preset groups (Sensor Noise, Vignette, Tune Image) and Glare Type `Sun Beams` (not "Sunbeams") are in the detail file. Old Mix RGB = Mix node; old output = Group Output.
- **Kuwahara** painterly: Anisotropic Size ~10 (20 looser), slow in viewport; more in `stylized-shading-recipes.md`. **Vignette:** Multiply Mix ~0.8 + blurred Ellipse Mask; Split node for before/after, remove before final. **Pixelate** Size ~12 + **Posterize** Steps 4 (2 = few colours); Lens Distortion 0.3 barrel (Fit removes corners), Dispersion 0.1 subtle / 0.5 glitch, Horizontal = VHS shift. (Heard; names verified 5.2.)
- **Dolly zoom:** keyframe Location + Focal Length at both ends, pull back, raise focal until subject size matches. **Lens Shift Y** removes converging verticals. **Orthographic Scale** frames diagrams; axis move does not change size.
- **Camera shake:** Noise modifier on rotation F-curves, Strength 0.1 (default 1.0 is radians — wild), Scale 5, different Phase per axis.
- **Cinematic camera:** 35–50 mm eye-like, wide exaggerates, long flattens; low F-Stop on small subject = toy look; shot names, canted/low/high angle meanings, 180° rule in detail.
- **Ray Portal BSDF (Cycles):** plane rewrites ray origin/direction to show a room elsewhere; keep plane scale 1, rotation can glitch.
- **Looking Glass quilt:** add-on, focal plane on subject, quilt views (32 shown; 48/88/91/180 also), Render Quilt/Animation Quilt.

## Geometry nodes

- **Scatter with masks, controls, wind:** Distribute Points on Faces (Random grass Density 125; Poisson Disk rocks Density Max ~0.15) → Instance on Points from Collection Info (Separate + Reset Children, Pick Instance); random rotation/scale ranges; noise wind driven by `#frame` (Scene Time may replace it, untested); expose every range on Group Input; vertex-group mask (case-sensitive) into Selection/Density. Apply rotation/scale on sources first or instances tilt. Higher Animation Speed number = slower wind.
- **Mesh from image alpha:** subdivide plane Level 9, delete transparent points via image Alpha → Map Range flipped, apply (~183k verts), Decimate 0.01, curve, Solidify.
- **New Array + Curve to Tube:** Generate > Array (Line/Circle/Curve/Transform; old = Array (Legacy)), Randomize Transform, Instance on Elements; Curve to Tube with caps + UV Map so fabric follows.
- **Free Normal blend:** Set Mesh Normal (Free, Face Corner) mixing own normal with Sample Nearest Surface normal, Map Range on Geometry Proximity distance limits blend to seam (~0.25). Untested; 4.5 route.
- **Mesh Bevel panel cuts (5.2):** sharp-edge face groups → Split to Instances → extrude shells → Merge by Distance (required, else bevel pokes through) → Mesh Bevel (Amount 0.01, Segments 3, angle selection 30°) → Smooth by Angle 60.
- **Camera speed lines:** ring of randomly stretched spikes, Scene Time rotation, emission, parented to camera. Untested.
- **Simulation Zone / sparkler:** per-point `age`/`velocity` attributes stored in sim, delete age > 15 or count grows; bake in Physics > Simulation Nodes; velocity-aligned tapered curves, age → colour ramp. Glare for bloom.
- **Automatic plant growth:** one 0–1 progress from Scene Time drives Trim Curve, Sample Curve position, scale, unfold rotation; bounce = repeating ramp shaped by Float Curve; Auto Animate off = keyframe same sockets. Frame values in detail; check Maximum vs Minimum node on screen.
- **Books / floor planks:** Count = Curve Length / book width (same-width books only); offset plank rows + slight tilt; plank floor reached 1.0M verts.
- **Node Tools:** Tool-mode groups run destructively like operators (Ctrl+Z); mark as asset + catalog to appear in menus; a group can be both tool and modifier.
- **Circle array / stitch generator:** Mesh Circle vertices = instance points; resampled curve points = stitch points (check orientation input).
- **Grease Pencil rope:** one stroke per frame, Resample + Set Curve Tilt twist + braid profile Curve to Mesh, endpoint knots; strokes invisible with modifier on — use onion skin.
- **Procedural castle:** Extra Objects Wall Factory (whether it still ships in 4.2+ Extensions unverified) + Bevel/Array/Curve modifiers; Smooth by Angle replaces Auto Smooth (removed 4.1).
- **Gaussian splats: Blender 5.3 beta, not 5.2.** Import .ply/.spz, EEVEE over Cycles, `splat_color` attribute; lighting is baked.

## Workflow and add-ons

- **Asset Browser:** register library folder, Append vs Append Reuse Data, Link in production so edits propagate; collection assets arrive instanced (untick Instance to unlock); worlds/lights/cookies/fog/node groups all make presets.
- **Simplify/viewport (heard):** viewport subdivision/volume/particles off, Texture Limit ~64 px, separate .blend files Linked/Appended into scenes.
- **Video Sequencer:** FFmpeg MPEG-4/AAC, 25% proxies, K split / G grab / H mute / Ctrl+G meta / P range; fade audio separately; meta strip loses separate audio control.
- **Hotkeys (heard, unchanged 5.2):** full sheet in detail file.
- **Add-ons named, each with a free alternative in detail:** Turbo Tools Turbo Render, Simple Bake, Dynamic VFX Elemental pack, Better Array, CinePack, Fit Lattice, Gobo packs, Roots by curve (heard). Prefer the free route in this file first.
- **Covered elsewhere, do not duplicate:** Scatter on Surface painterly grass, `#frame` driver, Is Camera Ray fog, Images as Planes, basic mist composite (`environments.md`, `shading-and-textures.md`, `workflow-and-addons.md`); texture-paint/freckle/image-to-PBR/shape keys belong to modeling/texturing references.

## Detail Files

Full recipes live in `~/workspace/custom-skills/video/`; open with `muse.read` before building or scripting that recipe.

- `~/workspace/custom-skills/video/lighting-render-gn-lighting.md` — all lighting entries: setups with frame values, light types/Temperature/Exposure/Normalize, ratios, HDRI/Sky, IES/gobo node wiring, flags, Light/Shadow Linking, glass, Track To/Tri-lighting, negative power warning, Light Groups flicker, night, cozy interior, phone scans. Open for any lighting build.
- `~/workspace/custom-skills/video/lighting-render-gn-fog-backgrounds.md` — fog/volumes (camera-only volume, sphere/plane/gradient fakes, mist/underwater, light-ray group, cone ray node wiring, mesh-to-volume) and cheap backgrounds (baked normal-map cards, LOD swap, culling, mist-displaced plane, projection mapping, decimate/cut-outs). Open for atmosphere or background work.
- `~/workspace/custom-skills/video/lighting-render-gn-render-speed.md` — Cycles checklist, Light Tree numbers, denoise/OIDN/OptiX, temporal denoise, 75% upscale, Indirect Only, EEVEE ray tracing/shadows/Influence, legacy EEVEE DOF warning. Open before changing render settings.
- `~/workspace/custom-skills/video/lighting-render-gn-color-camera.md` — AgX/ACES/Standard curves, Resolve EXR grade, Glare/streaks/dispersion, glass world texture, measured 5.2.2 compositor socket defaults, 5.0 presets/Sun Beams, Kuwahara, vignette/Split, Pixelate/Posterize/Lens Distortion, dolly zoom/Lens Shift/orthographic, shake, cinematic camera, Ray Portal wiring, Looking Glass. Open before scripting compositor nodes or camera moves.
- `~/workspace/custom-skills/video/lighting-render-gn-geometry-nodes.md` — scatter/wind/masks, mesh-from-alpha, new Array/Curve to Tube, Free Normal, Mesh Bevel panels, speed lines, Simulation Zone sparkler, plant growth, books/planks, Node Tools, circle array/stitch, GP rope, castle, Gaussian splats. Open for any GN build.
- `~/workspace/custom-skills/video/lighting-render-gn-workflow-addons.md` — Asset Browser, Simplify, Video Sequencer keys, full hotkey sheet, add-on list with free alternatives, dropped/covered-elsewhere notes. Open for workflow, hotkeys, or add-on choices.
