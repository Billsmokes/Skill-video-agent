# Add-ons, unverified notes and remastering — full detail

Detail for `environments.md` (Blender environments). The full add-on/asset table with licences and links, every unverified value, the 2026-11-08 unverified entries, and the game-scene remaster workflow. Open before choosing an add-on, trusting a value, or remastering a known place.

Conventions from the main file apply: Blender 5.x name first, old name in brackets; free routes first, paid marked; `Check: verified` means the value was read on screen in the source video, `Check: unverified` means heard only or not shown. Values from older Blender versions are starting points — tune by eye.

## Add-ons and assets

| Name | Free or paid | Licence | What for | Link |
| --- | --- | --- | --- | --- |
| Node Wrangler | free, bundled | GPL | Ctrl+T texture setup, still bundled in 5.2 (measured 2026-11-08). Ctrl+Shift+T sets up a full PBR set from picked files | in Blender |
| Scatter Objects | free extension (id `scatter_objects`) | not stated | select the object, Shift-select the surface, F3 "Scatter Objects", drag over the surface, Enter. Not run in 5.2 | Edit > Preferences > Get Extensions |
| Sapling Tree Gen | free extension | not stated | Shift+A > Curve > Sapling Tree Gen: branches, leaves, wind options in one panel. Menu path not run in 5.2 | Get Extensions |
| A.N.T.Landscape | free extension (id `antlandscape`), not bundled in 5.2 | not stated | Shift+A > Mesh > Landscape, presets Canyon, Mountain, Cliff. Change values in Adjust Last Operation before clicking anything else. Alt+D linked copies at other scales fill a view with cliffs and distant mountains. Menu path not run | Get Extensions |
| Copy Attributes Menu | free extension | not stated | Ctrl+C on a selection copies rotation, location and more between objects | Get Extensions |
| Tri-lighting | free extension | not stated | three-point lights with Track To (see `~/workspace/custom-skills/video/creator-generalist/references/upstream/plugins/3d-generalist/skills/use-3d-software/references/lighting-render-and-gn-recipes.md`) | Get Extensions |
| Real Snow | not bundled in 5.x, unverified | not verified | snow on selected faces (N panel > Real Snow > Add Snow). The video called it pre-installed, which is out of date | Get Extensions or its own page |
| fSpy | free, separate app plus a Blender importer, not on extensions.blender.org | not verified | camera match from one photo (see Unverified) | fSpy project page |
| Import Images as Planes | free, bundled | GPL | fog and splash cards | in Blender |
| Poly Haven | free | CC0 | HDRIs, textures, models, plants, rocks | https://polyhaven.com |
| ambientCG | free | CC0 | textures (V2 used Ground048_2K) | https://ambientcg.com |
| GScatter (Graswald) | free add-on, free starter assets | not stated | Geometry Nodes scatter with effect layers | https://bit.ly/GScatter |
| Graswald asset library | paid (starter assets free) | Graswald plan | scanned scatter assets | in GScatter |
| Geo-Scatter (BD3D) | paid | commercial | scatter, biomes, wind. Free route: Geometry Nodes scatter | https://blendermarket.com/creators/bd3d-store |
| Biome Reader | free | not stated | opens Geo-Scatter biomes | Blender Market |
| Plant Library | free | listed free | 175+ plants for Geo-Scatter | https://blendermarket.com/products/the-plant-library |
| Botaniq (polygoniq) | paid, free version exists | commercial | trees and plants with wind. Free route: Poly Haven | https://blendermarket.com/creators/polygoniq |
| Rain Kit (Jepe) | free, email form | not stated | Geometry Nodes rain | https://jepe.gumroad.com/l/raingenerator |
| UV Squares | free | not verified | straighten UVs | built into the add-on list |
| Super Image Denoiser | free | not stated | temporal denoise for video | https://pidgeontools.gumroad.com/l/SuperImageDenoiser |
| Camera Shakify | free | GPL-compatible | handheld camera | https://github.com/EatTheFuture |
| BlenderKit Simple Procedural Cloud | free | BlenderKit | cloud volume | BlenderKit |
| JangaFX free VDBs | free | JangaFX | smoke and fire VDBs (EmberGen is paid) | https://jangafx.com |
| Tiling node group | free | not stated | break texture repetition | his video description |
| Steam pack | paid | not stated | fog and steam cards. Free route: free fog footage | https://blendermarket.com/products/steamkpack |
| Alt Tab Easy Fog | $0 demo, $4 personal, $8 commercial | per listing | fog presets. Free route: the fog entries in `environments-fog-volumetrics-detail.md` | https://blendermarket.com/products/alt-tab-easy-fog |
| Physical Starlight Atmosphere | paid | commercial | sun and sky. Free route: sky texture plus Sun | Blender Market |
| Mixamo | free with an Adobe account | Mixamo terms | rigged characters. Import FBX directly in 2.9+ | https://www.mixamo.com |
| PureRef | free (pay what you want) | n/a | reference board | https://pureref.com |
| textures.com | free tier | not CC0 | facade and road photos | https://textures.com |

Paid items in the sources that have no entry above (unneeded for the techniques): Geo-Scatter packs, Pure Sky Pro, materialiq, Character Creator 4, HumGen (paid status unverified), ActionVFX and Production Crate fog footage, material packs, KitBash3D.

## Unverified

- Dicing Scale 10 for the final canyon render: heard only.
- Swatch hex of the canyon colours: never read.
- HDRI name: never on screen.
- Ground fog scene: Emission Strength, cube dimensions and the render engine.
- Tunnel scene HDRI rotation and strength 0.3.
- Wind strength after the reduction on grass: not shown.
- Hair Info colour ramp RGB values on the grass blade.
- Fog card Emission and Alpha wiring.
- Wet map values and Dynamic Paint brush Solid Radius (0.01 versus 0.02).
- Splash card Mix Shader Fac (0.2 versus 0.22) and the fluid HDRI rotation (about 40).
- Tiling node group values, Geo-Scatter density option names, DoF values.
- Rain Kit Blender version, brush size and collapsed panels.
- The Geometry Nodes scatter and Hair Curves mappings in this file: inferred from release knowledge, not shown in any video. The notes did not re-check docs.blender.org line by line, except the Hair Curves modifier names and the Curves Info node (5.2 manual).
- Whether Is Camera Ray, noise-alpha planes and the old fog cube work in EEVEE 4.2+ unchanged: not tested.

Entries below were added 2026-11-08. They are all `unverified`: heard only, an add-on not run in 5.2, or values spoken and never shown.

- **Photo sky card that always faces the camera.** Enable the Copy Attributes Menu extension. Plane scaled up at the horizon line. Select the plane, Shift-select the camera, Ctrl+C > Copy Rotation, then Ctrl+P > Object (Keep Transform) so it follows the camera. Edit Mode on the plane, U > Project from View (a second video said Cube Projection), then in the UV Editor line the photo's horizon with the scene's. Shader: sky Image Texture into Emission (Strength 1.0) and Base Color. Light the scene with an HDRI of matching colour and direction. The add-on exists (seen in the add-on list at 00:04); the UV projection name is unsure. Related: camera projection mapping in `~/workspace/custom-skills/video/creator-generalist/references/upstream/plugins/3d-generalist/skills/use-3d-software/references/lighting-render-and-gn-recipes.md`.
- **One photo into a 3D set with fSpy and UV Project.** In fSpy (separate app) load the photo, drag the vanishing-point axes (Shift for precision), place the origin, save. Blender: enable the fSpy importer, File > Import > fSpy (a camera appears). Model simple geometry aligned to the image. Material: Image Texture into Surface. Add a Subdivision Surface modifier (Simple, raise levels) then a UV Project modifier: UV Map, Object = the fSpy camera, aspect set to the image. The node setup and Subdivision panel were seen at 00:40; the fSpy add-on is not on extensions.blender.org, so its version support in 5.2 is unknown. `UV_PROJECT` and `SUBSURF` exist in 5.2.
- **Real Snow add-on.** Enable Real Snow, select the object, N panel > Real Snow > Add Snow. For selected faces only: Edit Mode, select faces, back to Object Mode, tick "take selected faces", Add Snow. Not bundled in 5.x (check Extensions). The geometry nodes snow layer in `~/workspace/custom-skills/video/creator-generalist/references/upstream/plugins/3d-generalist/skills/use-3d-software/references/geometry-nodes.md` is the verified route.
- **Fire from black-background stock video.** Search "fire" videos with a black background on Pixabay or Pexels. Add > Image > Mesh Plane (Images as Planes) with the video. Shader: delete Principled, Emission (video Color into Color), Mix Shader before the output with Transparent in the top slot and Emission in the bottom, video Color also into the Mix Fac. Duplicate and rotate planes for depth. Optional wind: subdivide, bottom-edge vertex group as the Cloth pin group, Wind force field. A "tick circ" option was heard and not understood.
- **Ruined pillar by Boolean with a displaced Suzanne.** A Suzanne with a Displace modifier (Clouds texture) as the cutter, Boolean (Difference) on the pillar, hide the cutter, Alt+D copies along the path. No values given.
- **Terrain blockout from inside the camera view.** Scale and subdivide a plane, Sculpt Mode Inflate brush, camera set before sculpting, sculpt from the camera view (Numpad 0). Test render at 50 percent resolution and 10 samples to find artifacts, and enable the Mist pass for grading. The 50 percent and 10 samples are spoken, not shown.
- **Sand floor with footprints.** Subdivided plane, Displace modifier with a Voronoi texture plus a footprint displacement map, proportional editing (O) to raise the corners.
- **Fence from a plane.** Loop cuts, right-click > Poke Faces, select one edge, Shift+G > Length with the threshold decreased, delete Only Edges and Faces, convert to Curve, raise Depth. The Poke Faces step is unsure (it may be Inset).
- **Mist pass for a Photoshop haze.** View Layer > Passes > Mist before rendering; in Photoshop set the mist layer to Screen, add curves, invert the mask, paint. The in-Blender route is "Mist pass compositing" in `environments-fog-volumetrics-detail.md`.

## Remastering a game scene

Rebuilding a known place as a realistic Blender scene (one build remastered Skyrim's Riverwood in Blender 4.0.2,
Cycles, Max Samples 64 with denoise). Licence: his scans, the houses rebuilt from them and his paid town kit come from
Bethesda game assets. That is a licence risk: name it and ask the user once whether to accept it. Yes: go ahead, the
responsibility is theirs. No: use the method on your own places, photos or licence-clear sources.

**Order of work.** Inspiration, references, blockout, modeling, then scan, modular kit, texturing, roofs, terrain,
scatter, trees, cliff, props, camera, render, grade. Writing the plan first stops the size of the job from stalling it.

**Photogrammetry from video.** A position guide and per-object modeling references from recorded footage.
Steps:
1. Record 4K 60 fps, HUD off, moving in orbits while always rotating the view, far first then close. One recording
   for the whole area (to place things) and one per building or object (for exact shapes).
2. DaVinci Resolve (free), Deliver page, Format TIFF: export the clip as an image sequence (his gate scan was 472 images).
3. RealityCapture (free): drag the folder in, Align Images (F6), Calculate Model at High quality, then Simplify
   (Type Absolute, Target triangle count 1 000 000), Texture, Export FBX. Blender: File > Import > FBX.
Use when: the place exists and you can film it, or as a scan of your own real objects.
Pitfalls: simplify to 1 to 5 million triangles before import or Blender chokes. The scan is a guide to model over,
not the final mesh.

**Modular kit with linked duplicates.** Build one building from reusable parts (rock wall, wood wall, pillar,
window, floorboard, railing, roof support) on planes fitted to the scan, then reuse them across all buildings with
Alt+D (linked duplicate), not Shift+D. Blender stores one mesh per part. Sculpt weathered edges with the Scrape brush.

**Layered texturing and export.** Base texture (Poly Haven wood or rock, CC0) with levels and saturation tweaks, a
darker copy masked by grunge for colour variation, dirt layers masked by grunge maps, moss from the ambient occlusion
mask, then painted decals. He uses Substance 3D Painter (paid); the free route is the same stack in Blender nodes
(Mix by a grunge or AO mask) or in ArmorPaint. Export only base colour (PNG 8 bit), roughness (PNG 8 bit) and height
(TIF 32 bit float), 2048 px (4K also used), one texture set per part.

**Height map as bump in Cycles.** Base colour (sRGB) and roughness (Non-Color) into Principled BSDF. Height (Non-Color)
into a Displacement node (Object Space, Midlevel 0.500, Scale 0.050) into Material Output Displacement. Then Material
Properties > Settings > Surface > Displacement: Bump Only. Displacement and Bump on unsubdivided parts blows the mesh up.

**Thatch roof from hair particles.** A roof shell with a thatch texture at real scale, then Particles > Hair:
Emission Number 1000, Hair Length 0.423 m, Segments 5; Children Interpolated, Display 155, Render 100, Length 1.000;
Roughness Endpoint 0.003; Hair Shape Diameter Root 1 m, Tip 0 m, Diameter Scale 0.01, Close Tip on; Render As Path
with the thatch material, Path Steps 3. Particle Edit > Comb (Deflect Emitter on, strength 0.500) to brush the strands
down the slope. Copy the system to the other roofs.
Pitfalls: he spent three to four days tuning these. In 5.x the same look can come from Hair Curves (see `environments-grass-wind-detail.md`).

**Terrain cut from the scan.** Duplicate the whole-area scan, delete the buildings, clean and smooth what is left: a
1:1 ground. A plane with proportional editing did not match.
Ground material: Noise Texture (4D, Normalize on, W 9.040, Scale 1.460, Detail 5.000, Roughness 0.699, Lacunarity 2.000)
into a Color Ramp (Linear, black stop at 0.435) into the Factor of a Mix Shader between two material groups (dirt and
forest ground, each with BSDF and Displacement outputs). The same ramp drives a Mix (Color) of the two displacement
outputs into Material Output Displacement. Paint a cobblestone path in with a texture-paint mask.

**Snow on ledges by slope.** Geometry node Normal into Separate Color (RGB), Green into a Color Ramp (stops near 0.58
and 0.9), into the Factor of a Mix Shader between rock and snow groups and of a Mix (Color) for their displacements.
Green is the up axis, so snow lands on faces that point up. Move the ramp stops to set the cover. Render with
displacement to turn a flat scan into real cliff detail.

**Ecosystem list, then scatter.** Match the place's plants to real species (ferns, small plants, crawling plants,
grass, a leafy weed), get them from a scanned plant library, and scatter in that order (small plants, grass, ferns,
weeds) with Geometry Nodes, mixing boulders in. Trees: placed by hand at the real positions. He uses Blender Trees by
3D SHAKER (paid, Blender Market) and Quixel Megascans (Fab terms) for boulders and props; free routes are Poly Haven
models and Scattering in `environments-terrain-scattering-detail.md`.

**Prop pass.** Walk the place, list every item people use there (buckets, barrels, carts, firewood, fences, anvil),
find each in an asset library, and place them by how people live and work there. Model by hand only what no library
has. Check: heard and seen [23:38 to 23:56].

Tried and dropped: Gaea for the cliff (could not match the shape). Final grade in DaVinci Resolve, values not shown.
