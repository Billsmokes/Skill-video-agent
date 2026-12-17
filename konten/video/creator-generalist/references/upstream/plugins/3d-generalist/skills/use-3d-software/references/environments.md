# Blender environments

Terrain, scatter, grass, fog, light, rain, photo buildings, water in Blender 5.x. From 14 tutorials (2.8–3.6); detail entries give the 5.x name first, old in brackets; free first, paid marked with a free route.

Route map only; exact steps/`Check:` notes in detail files below — open the matching one first. Verified = read on screen; unverified = heard/not shown.

## Version map

| Video name | Blender 5.x | Note |
| --- | --- | --- |
| Musgrave | Noise 3D fBM | Merged 4.1; Dimension→Roughness, not 1:1. Offset/Gain added beside Detail/Roughness/Lacunarity/Distortion (5.2.2), default neutral. |
| Mix RGB | Mix (Color) | Same Factor/A/B/Blend/Clamp. bpy: sockets by identifier (`A_Color`…), names repeat per type. |
| Hair Info | Curves Info | Outputs Is Strand, Intercept, Length, Thickness, Tangent Normal, Random. |
| Transmission, Specular | Transmission Weight, Specular IOR Level | Default 0.5, new scale. |
| Subsurface IOR | Random Walk (Skin) only | Measured 5.2.2: else disabled, scripting KeyError; skip at Subsurface 0. |
| EEVEE legacy | EEVEE `BLENDER_EEVEE` (Cycles `CYCLES`) | Volumes panel 4.2+ (Resolution, Steps, Distribution, Max Depth); no Bloom, use Glare. |
| Intel denoiser, Filmic | OpenImageDenoise, AgX | Defaults; Filmic looks became AgX looks. |
| Fluid 2.81 | Mantaflow Fluid | Since 2.82; Quick Smoke/Liquid in Object > Quick Effects. |
| Particle hair | Hair Curves + GN | Legacy ships; fields affect legacy only. |
| Glass Beckmann | GGX / Multiscatter GGX | Beckmann removed in 4.x. |
| Sky Nishita | Single/Multiple Scattering | Measured 5.2.2: no Nishita enum, no Dust. Left: Sun Disc, Size, Intensity, Elevation, Rotation, Altitude, Air, Ozone. |
| Film Exposure | `scene.cycles.film_exposure` multiplier, 1.0 default | 0.10 dims 10x; not `view_settings.exposure` (CM stops). |
| Volume `mode`/`resolution_mode` props | Menu sockets `Mode` (Random/Grid), `Resolution Mode` (Amount/Size) | 5.2.2: props gone, `node.mode=` raises; set `inputs['Mode'].default_value='Random'`. Vector Math out is `Vector`. |
| A.N.T. Landscape, Real Snow "included" | Extensions, not bundled | Preferences > Get Extensions. Node Wrangler still bundled. |
| Compositor Mix RGB | Mix (Color, Blend Type), Group Output | Effect nodes (Glare, Pixelate, Posterize, Kuwahara, Lens Distortion, Blur) take settings as sockets; see `lighting-render-and-gn-recipes.md` beside this file. |

## Build in layers

Layers, not detail in one layer: (1) big shapes; (2) mid — several species/sizes in clumps; (3) detail — ground cover, grass, wind, fog; (4) far HDRI/photo card. Reference-check after layer 2 (PureRef). Scatter = scattering + shapes/sizes + movement; stills gain from movement. Rookie mistake: one grass type.

Far HDRI: tunnel mountains/sky are "Kiara 1 Dawn" in World only, no backdrop; sun behind subject, DoF hides detail.

## Terrain

- **Canyon, one displaced plane (Cycles, adaptive subdivision).** ~50x plane, 4 verts: Experimental, Subdivision Simple + Adaptive (Dicing 1.00 testing, 0.50 final close), Displacement = Displacement and Bump. Noise fBM (Scale 4, Detail 15, Lacunarity 2.0, Roughness ~0.5) > Add 0.25 > Multiply Clamp keeps shape above floor, flattens valleys (two-stop Ramp, Add 0.24, "a little better") > Displacement (Object, Height 20, Midlevel 0). Extra nodes before Displacement shift all geometry up; larger Dicing saves memory far/top-down; Dicing 10 final is heard only.
- **Strata colour.** Object coords (plane UVs don't fit) > Mapping Scale Z 25 stretches streaks > Noise (Scale 1.0, not the 5.0 read once; Detail 2.0) > Mix peach-orange/cream > HSV (0.500, 1.210, 1.000). Hex unverified.
- **Hills, Displace + Clouds (no add-on).** Plane S 5, apply scale, Subdivide 20, Displace Clouds Depth 2 Strength 2.000 Midlevel 0.5 + Subdivision 2/2, Shade Smooth; Proportional Editing lifts, On Cage on; delete off-frame verts so scatter covers only the shot. Decide size before applying scale. 5.x alternative: GN Set Position, Noise along Normal.
- **Ground textures.** Poly Haven/ambientCG CC0 via Asset Browser; Mapping Scale for size; free anti-repetition tiling node group (values unverified).
- **Reflective plane.** Non-metallic Principled, Noise (Scale 11.6, Detail 16, Distortion up) > Bump; ramps from same noise into Roughness (flipped, stops 0.461/1) and Base Color (light purple). "Like water but not really"; detail near camera only.
- **Hero trees** (Botaniq paid / Poly Haven CC0): place, then Proportional-Edit ground up under each — trees raise their ground. Shift+` fly nav.

## Scattering

- **Geometry Nodes (current, free).** Distribute Points on Faces (Density from vertex group via Named Attribute) > Instance on Points, Collection Info, random rotation/scale. Free replacement for paid scatter. Inferred, unverified in videos.
- **Hair particles, Render As Collection (no add-on).** One bevelled plane per area: Hair Number 1000, Length 4 m, Segments 5, Show Emitter off, Children Interpolated 3/3, Object Scale on — Scale 0.610 grass, 0.740 weeds, trees/garbage 0.260 (garbage Number 50, rocks 5). Shift+D copies, change Seed; duplicate plane per layer. Keep child display low. Configured plane as Asset Browser asset (`Rock_Scatter`) reuses anywhere (drag spoken, not shown).
- **GScatter (free, Graswald).** GN scatter, effect layers; meadow = seven species, each its own system. Distribution mask (scale 1.000, Density 15.000, Seed 45) clumps and removes instances; Scale mask different type (Noise 4.450, Detail 2.0, ramp 0.55); Visualise = All previews. Proximity keeps plants out of rocks: untick "Use pivots only", curve 0.697/0.176, "Clear inside objects" (except moss). Re-check release for 5.x.
- **Geo-Scatter (paid, BD3D).** Fast biomes + wind; free route GN + Biome Reader + Plant Library (175+). Vertex-group density. Big applied-scale plane can freeze the machine — scatter only what's in shot.
- **Cylinders.** Hair Render As Object; rotate Y 90° — instances lie down by default.

## Grass and vegetation

- **Legacy hair grass.** Number 1000, Seed 2, Length 0.1 m, Segments 5, Brownian 0.020 (before children); Children Simple Display 10/Render 40, Length 0.7, Threshold 0.5, Radius 0.15 m; Clump -0.7 (positive tips, negative roots), Shape 0.074; Diameter Root 0.5/Tip 0.1 m, Scale 0.01, Close Tip on. Painted "Grass Density" group (disable system while painting). Nothing renders until particle Render Material slot is set. Rebuilt/matched 5.2.2 (2026-11-07); bpy seeds are on the system (`psys.seed`), not settings.
- **Blade material.** Curves Info Intercept > Ramp dark root → lightest tip (4 stops, one 0.881; RGB unverified) > Principled, Add Translucent same ramp; Roughness 0.137. Variant: sandy Translucent Fac 0.213, Specular IOR 0.049, Roughness 1.000.
- **Hair Curves (current).** Empty Hair, Surface = ground; Distribute/Clump/Frizz/Noise hair modifiers; Sculpt brushes. Don't mix systems; own material slot. 5.2.2 Empty Hair adds only Hair Dynamics (2026-11-08) — build the generator yourself. Legacy mapping inferred.
- **Ground-coloured lawn (fastest).** No grass material: strand reads emitter UV at root, ground photo colours blades. Image plane, Subdivide 50, bumps; Hair 80000, Length 0.04 m on 1 m plane, Brownian 0.040; Sun 10. Photo decides colour (olive/beige → straw/pale); sheen fix untested. Rebuilt 5.2.2.
- **GN hair-curve wind grass.** Per-segment vectors: Offset 1 reads the NEXT point ("position minus neighbour" grows downward, measured 2026-11-08); rotate by root→tip gradient, Accumulate Field with Group ID = spline Index or blades stack on one. Noise (Scale 0.5, Detail 0) wind, Align Rotation (1,0,0); toon Diffuse > Shader to RGB, Sun 10, black World, Standard transform; "wind"/"random" attributes for colour. Final ~0.4 m, radius ~0.012 (tuned). three.js: instanced blades, tip-weighted vertex-shader sway (inferred).
- **Painterly cards (5.2 EEVEE).** `Grass_Cards` from one PNG, Scatter on Surface Poisson 150, MinDist 0.08, Pick Instance, Rot 45°, Scale 0.5, Flip 1; wind Rotate Instances Noise 5/2, Frame/125. Blades sample ground UV at their point (Instancer) — continuous colour, alpha carves; unlit Emission+Transparent. Textures behind Patreon (stand-ins); points need Sample Nearest Surface UV; grid UV layer must be exactly "UV Map"; Material in Set Material (bpy id-props raise).
- **Botaniq (paid, free version).** Asset-browser trees ("botaniq" collection) + wind tool; free: Poly Haven + GN Noise Set Position on leaves (untested).

## Wind

Fields move only legacy particles; Hair Curves/instances need GN wind. GScatter Wind: subtle Speed 1.000, Strength 28.400, Detail 2.000, Scale 0.100; link across systems ("Win 2"); 61.4 bends too far.

Legacy: Wind 0.500/Flow 1.000/Seed 54; Turbulence 1.100/2.340 animated X (Linear Extrapolation; later key slower), →0.400 after path. Painted density inverted + Length fade. Children 100/100, Length 0.63 m, Diameter 1.2/0.33 Scale 0.01, Path B-Spline Steps 3, separate ground. Final Wind unshown; fog via Noise W (heard).

## Fog and volumetrics

- **Global box, Principled Volume (Cycles).** Cube over scene, Wire/Bounds display, Volume → Output Volume. Start Density 0.05, Anisotropy 0.585 (positive forward scatter/shafts, negative back); denser 0.16, -0.633, Emission 0.03 pale cyan; tunnel 0.1. Bigger box = less per unit; apply-scale does nothing; camera in/out irrelevant; box beats World Volume (reportedly ignores HDRI/Sun, heard). Heavy renders.
  - **Edge check (user, 2026-11-08):** a box ending in frame = hard band, clear sky above (camera above top / past side; metro crane 1.7→11 m). Box larger than every camera view, fade density to zero at top/sides (height gradient), check still from highest/widest position.
- **Volume Scatter (fastest god rays).** Density 0.1, Anisotropy 0.9, low Sun, occluders between sun and camera.
- **Is Camera Ray fog.** Group "fog_basic": Thick 0.010, Anisotrop 0.850, Is Camera Ray × thickness → Scatter Density. Noisy thick fog: camera view + denoiser, test Cycles; EEVEE unknown.
- **Height fog.** Density 0.15, Anisotropy 0.881; Gradient (Linear) > Ramp Ease stop ~0.773 along box Z drives Density. Hides box-overlap seams.
- **EEVEE ground fog, emission only (2.90, engine inferred).** Density 0; Noise 4D (W 1.320, Scale 1, Detail 2) × Z Gradient (Y -90), Mix 0.276 > Ramp > Emission; black stop 0.484, X -0.35 m. Rebuild: raw Object coords — box ~2.4 m or fog vanishes; emission accumulates, long views blow out; 0.38 wisps/0.30 thick, tune. Needs `kiara_1_dawn_4k` 2.000; dark/Cycles = white slab.
- **Noise-broken Cycles fog.** Two Noises Scale 5 Detail 2, Mix 0.2 > Divide 10 > Scatter Density, yellow-orange, Anisotropy 0.9. Max Bounces 32 = much slower.
- **Localized boxes.** Per-pocket cubes (Localized/Globalized collections); window rays: box matched to opening; gradient hides edges.
- **Clouds.** VDB: Density 1.700, attribute "density", Anisotropy 0.531 (Blackbody up for fire); BlenderKit free procedural cloud Density 2.0 (lower for fog). Smoke sim "a waste of 4 days" — JangaFX free VDBs.
- **Fake cone god rays (no volume).** Long cylinder, narrow end at light, axis aligned (shadows inside shaft), Shadow ray off. Alpha = noise × Z-ramp × Layer Weight Facing edge fade (the fade sells it); Emission 3.0 light blue. Rebuild 5.2.2 EEVEE: Render Method Blended or dithering; top radius 4% of bottom; streaks faint without steepening ramp; end above floor or fade wide end. GN volume version in `lighting-render-and-gn-recipes.md`.
- **Dust.** Emitter cube: Start 1, Lifetime very high, Source Volume, Gravity 0, Velocity Normal 0 (default 1 scatters), Translucent icosphere instances, children display low/render high, DoF on. Sizes/counts not given. Beam dust: `geometry-nodes.md` "Dust motes in a sunbeam".
- **Metaball clouds.** Metaballs → Mesh to Volume (Voxel 32, Density 1.0, Fill on, Band 0.1) + Volume Displace Clouds; move metaballs to move cloud. Conversion unverified 5.2.
- **Fog cards.** Footage planes, Track To camera, Emission/Alpha or Screen ("2d smoke"). Fast, one angle only; wiring not shown.
- **Shaped sunlight.** Noise-alpha plane before sun (Ramp stop 0.200, Scale 4.6 or 8.1 unverified) → shafts in fog; EEVEE alpha is stochastic — test.
- **Low Sun + sky rays.** Sky Single/Multiple Scattering, Sun Size 0.545, Intensity 1.0, Elevation 15→5, Film Exposure 0.10 multiplier, Scatter box 60x60x20 m. Rebuild: 0.10 + Elevation 5 = golden haze/dark cube; 15 without volume blows white; camera toward sun or blue-grey.
- **Mist pass.** Mist pass, World Start 5 m Depth 500 m Quadratic; Mist > Ramp 0.887 > Screen/Multiply over Image. Re-grade without re-render; 5.x compositor changed, check before scripting.
- **Volume render settings.** Volume bounces 0→1 hazier; Step Rate Render 1.0, Viewport 0.10–0.70, Max Steps 1024 (lower = detail, slower; clouds/small boxes); Samples 35/100, OpenImageDenoise Accurate, Start 35; Super Image Denoiser (free) kills video flicker. Separate volume render + Screen/Add heard only.
- GN scenes (dust, footpath, cliff-avoiding forest, lit windows, snow) in `geometry-nodes.md` "Environment scenes".

## Lighting and world

- **HDRI.** World Environment Texture, Generated>Mapping (Ctrl+T), rotate Z. Poly Haven strengths: tunnel 0.3 heard, `kiara_1_dawn_4k` 2.000, `kloppenheim_06_4k` 0.3/-112°, `signal_hill_sunrise` 2.0/300°, `shanghai_bund_4k` 0.25.
- **Strong sun, dim HDRI.** Sun 25 (25–35; W/m² in 5.x fine), Angle 0.526°, Bounces 1024, Shadow + Multiple Importance; HDRI ~0.3.
- **Paid sun free route.** Physical Starlight "Starlight Sun" → sky texture + Sun, or Poly Haven HDRI (name unverified).
- Emissive inner tubes + back Point (0.25 m, 100; Emission 50 heard); ring tunnel Array + Object Offset Empty (Bevel Segments 5, ~12 shrinking copies).

## Rain and weather

Chain: drops → splash → wet → waves → road material → cards. Save first; bake particles before Dynamic Paint; re-bake after changes.

- **Drops.** Pulled-up icosphere, Glass GGX IOR 1.330 Roughness 0. Emitter above road (higher = faster): 1000 test, 100,000 heard, 200,000; frames 1–250, Lifetime 50 (~36–37 vanish after landing), Normal -1 m/s, Object Scale 0.050, emitter hidden. Bake cache.
- **Splash.** Canvas Image Sequence 1024, Paint, Shrink Speed 0.60, black initial, //Splash PNG, bake. Brush white Alpha/Wetness 1.00, Absolute Alpha, source particles, Solid Radius 0.01 or 0.02 (conflict; sets splash size).
- **Wet/waves.** Wet Spread 0.06, Dry 140–150 (heard). Waves Open Borders, Timescale 0.80, Speed 0.30 (8.3 mishearing), Damping 0.04, Spring 0.20, Smoothness 0.30, OpenEXR — looks empty in viewers, it's float.
- **Road material.** Sequences Auto Refresh: splash Mix Shader + Ramp over colour; wet inverted Multiply into Roughness and Base Color (darken); waves EXR into Bump after Normal Map. Values unverified.
- **Fluid sprite → cards.** Mantaflow domain Resolution 100/45, Speed 0.500, Partial Slip 0.200; flow Z ~-10 m/s; bake to peak, hide helpers, Glass 1.33, Transparent film, PNGs at two frames. Cards: origin at base, Principled 1.33/0.1 + Transparent Fac ~0.2 (vs 0.22); hair-scatter 200,000, Rotation Normal random Phase; particle texture sequence drives Density. Viewport won't refresh per frame; artefacts: Transparent off, Transparency bounces 64.
- **Rain Kit (Jepe, free, email form, not downloaded).** Amount 3247 (10x heavy), Scale 0.170, Fall Speed 0.500, Tilt X 4.130; weight splashes need 60-cut plane. Version unverified.

## Buildings, water, camera

Buildings: block, camera first, doorway light + night HDR early. Facade Cube Projection, extrude in/out, Project From View stretched faces; textures.com not CC0. Knife/Inset panes, random offsets, Translucent windows, UV Squares (packaging unverified).
Water: Transmission 1.0, Roughness 0.05, Specular IOR 0.1, IOR 1.450, Bump 0.35 Noise Scale 200, Volume Emission 0.100; heavy. Ocean: Scale 3, Foam layer `Ocean` Coverage 0.2, Attribute name exact > Ramp > Emission Add Principled; keyframe Time, tune.
Camera: DoF Empty Radius 0.04 Blades 20; rain cam 80 mm Focus 1.8 m Blades 5, HDR 0.25, Motion Blur 0.5–0.6, AgX contrast, 128/32 test ~1000 final heard, Transparent off. Ctrl+B second camera (heard). Finals Cycles GPU Threshold 0.1, 1024/128 heard, 1920x1080 30 fps PNG; variant 24 fps 128/500. Shakify handheld unverified.
Tips (mostly heard): cheat angle/scatter less; premade assets; children low while working; B/W fog; Screen/Dodge cards in post; story prop. Full list + hotkeys in light/rain detail.

## Real terrain and cities as GLB

- [plateau-city-glb](https://huggingface.co/datasets/codepawl/plateau-city-glb): 797 PLATEAU city tiles, CC BY 4.0, [viewer](https://huggingface.co/spaces/codepawl/plateau-city-glb-viewer); import `engine/` tier.
- [mars-hirise-terrain](https://huggingface.co/datasets/codepawl/mars-hirise-terrain): 320 HiRISE tiles, [viewer](https://huggingface.co/spaces/codepawl/mars-hirise-terrain-viewer); credit NASA/JPL/Univ. of Arizona.
- More free GLB: CodePawl table in `3d-generalist` asset reference, https://huggingface.co/codepawl.

## Add-ons and assets

Full table with licences/links in the add-ons detail file. Decision-changers: Node Wrangler bundled (Ctrl+T, Ctrl+Shift+T PBR set); Poly Haven/ambientCG CC0; GScatter free vs Geo-Scatter/Botaniq/Graswald paid; Rain Kit, UV Squares, Super Image Denoiser, Camera Shakify, JangaFX VDBs, PureRef free. Extensions, menu paths not run in 5.2: Scatter Objects, Sapling, A.N.T.Landscape, Copy Attributes, Tri-lighting, Real Snow (not pre-installed). fSpy is not on the extensions site. Mixamo free with an Adobe account; textures.com not CC0.

## Unverified — check before trusting

Full consolidated list + 2026-11-08 entries (sky card, fSpy, Real Snow, fire planes, pillar, sculpt, footprints, fence, Photoshop mist) in the add-ons detail file. Two that apply everywhere: the GN scatter and Hair Curves mappings here are inferred, not shown in any video (docs checked only for Hair Curves modifier names and Curves Info, 5.2 manual); whether Is Camera Ray, noise-alpha planes and the old fog cube work unchanged in EEVEE 4.2+ is untested.

## Remastering a game scene

Known place rebuilt realistically (game town, 4.0.2, Cycles 64 + denoise). Licence risk: scans/houses/paid kit from game assets — name it, ask user once; yes = their responsibility, no = licence-clear sources. Order: references, blockout, modeling, scan, kit, texturing, roofs, terrain, scatter, trees, cliff, props, camera, render, grade; plan first. Photogrammetry 4K60 HUD off, orbits far→close, Resolve TIFF, RealityCapture free, Simplify 1,000,000 (1–5M or Blender chokes); scan is a guide, not final mesh. Kit Alt+D linked; layered CC0/grunge/AO-moss textures (Substance paid, free nodes/ArmorPaint), export PNG 8-bit + height TIF 32-bit 2048. Height Bump Only — Displacement+Bump unsubdivided blows up. Thatch hair, terrain cut from scan, snow by slope ramp, species scatter small→large, trees hand-placed: values in detail file. Gaea dropped.

## Detail Files

Open with `muse.read` first:

- `~/workspace/custom-skills/video/environments-terrain-scattering-detail.md` — layers, canyon/hills/ground, all scattering routes. Terrain/scatter builds.
- `~/workspace/custom-skills/video/environments-grass-wind-detail.md` — legacy/Hair Curves/GN/card grass, blade material, Botaniq, wind fields. Grass or wind.
- `~/workspace/custom-skills/video/environments-fog-volumetrics-detail.md` — fog boxes, ground fog, god rays, dust, clouds, cards, mist, volume settings. Fog/shafts/dust/clouds.
- `~/workspace/custom-skills/video/environments-light-rain-water-detail.md` — HDRI/sun, tunnel/emissive, rain chain, Rain Kit, buildings, water/ocean, camera, tips, GLB. Lighting/rain/buildings/water/camera.
- `~/workspace/custom-skills/video/environments-addons-remaster-detail.md` — add-on table with licences/links, all unverified notes, remaster workflow. Before choosing an add-on, trusting a value, or remastering.
