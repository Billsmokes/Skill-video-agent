# Workflow, add-ons and dropped notes — full steps

Detail for `lighting-render-and-gn-recipes.md`. Checked against Blender 5.2: routes use 5.2 names, older names after "was". `(heard)` = no value seen on a frame; `untested` = route only inferred.

## Workflow

**Asset Browser libraries and tools**: reuse materials, lights, worlds and node groups by drag and drop.
- Steps: Preferences > File Paths > Asset Libraries, add a folder; set Import Method to Append when a pack must give each drag its own copy (Append Reuse Data shares data). Mark an asset: Outliner (Blender File view) right click > Mark as Asset; make a catalog with the plus beside All; save in the library folder. Dragging a collection asset arrives as a collection instance, which locks controls: untick Instance in the Add Collection redo panel.
  Use Link in production so source edits propagate. Worlds can store HDRIs; store warm and cool Area lights, cookie lights and fog as assets. Node groups marked as assets appear under Add Modifier and in the Add menu.
- Principle: any object, material, world or node group can be a preset.
- Pitfall or use when: pack effects built on simulation nodes need 3.6 or later.

**Simplify and viewport speed**: a lighter viewport on a slow GPU. (heard)
- Steps: Render Properties > Simplify: turn off Subdivision, Volume resolution and particles in the viewport; Texture Limit (for example 64 px) for Material Preview and Rendered views. Use viewport renders with materials for the edit pass instead of final renders. Long projects: environments, props and characters as separate .blend files, Append or Link into scenes.

**Video Sequencer basics**: cut, fade, grade and export renders as a video.
- Steps: File > New > Video Editing. Output: FFmpeg Video, MPEG-4, AAC, 24 fps, resolution matching footage. Proxy: Strip Proxy & Timecode panel, 25 percent for weak machines. Keys: K split, G grab, H mute, Alt+H unmute, Ctrl+G meta strip, P preview range, Ctrl+Home and Ctrl+End set start and end. View > Range > Set Frame Range to Strips last.
  Strip sidebar: Compositing Blend, Transform, Crop; all keyframeable. Add > Color, Text, Adjustment Layer, Effect Strip (Gaussian Blur, Speed Control). Modifiers: Curves, Color Balance, Hue Correct, White Balance, Tone Mapping; histogram and waveform scopes. Fade: right click strip > Fade In/Out; audio needs its own fade. Render > Render Animation.
- Principle: treat renders as strips, scrub with proxies, set the range from strips at the end.
- Pitfall or use when: a meta strip loses separate audio control; Resolve or Kdenlive do the same.

**Hotkey sheet** (heard, unchanged in 5.2): Shift+A add; Ctrl+1/2/3 subdivision level; G then X, Y or Z; Ctrl+A apply transforms; Ctrl+R loop cut; Ctrl+B bevel; Alt+click edge loop; Alt+S shrink/fatten; V rip; L select linked; P > By Loose Parts; Shift+D duplicate; Ctrl+J join (also frames nodes); Ctrl+I invert selection;
K knife (C cut through, A angle snap); I inset; E extrude; M move to collection; `/` local view; H, Shift+H, Alt+H hide in Sculpt face sets; F3 search (Convert to Mesh, Grid Fill, Merge at Center, Pack Islands, Denoise Animation); Shift+S snap (Selection to Active, Cursor to Selected); Shift+C reset cursor and view; Alt+R and Alt+G clear rotation and location;
Ctrl+P > Keep Transform; Ctrl+G group nodes; Ctrl+H collapse a node to used sockets; F2 rename; I keyframe a hovered value; Node Wrangler: Ctrl+Shift+click preview, Ctrl+T texture setup, Ctrl+Shift+T load a PBR set, Shift+right-drag reroutes; Ctrl+C then Ctrl+V on a colour field copies it.

## Add-ons

- Turbo Tools Turbo Render: Cycles at 50 samples that beats 1000, with a "remove temporal flicker" publish step; denoises extra passes through the compositor. Paid. Free alternatives: the Denoise and Temporal denoise entries in `lighting-render-gn-render-speed.md`.
- Simple Bake: bake Cycles lighting into textures for EEVEE. Paid in the video (heard). Free alternative: Blender's own Bake panel.
- Dynamic VFX Elemental Asset Pack: drag-and-drop geometry-nodes effects (explosion, shield, rain, snow, fire, lightning, fog, dust, fish school, tornado, speed lines). Paid on Blender Market. Free alternatives: Simulation Zone and speed lines in `lighting-render-gn-geometry-nodes.md`, cone light ray and fog in `lighting-render-gn-fog-backgrounds.md`.
- Better Array: free circle array and effector (clone modes Grid, Line, Circle, Object, Curve; effectors with gizmos, writes a "Color" attribute); full version paid. Free alternative: New Array modifier and Circle array in `lighting-render-gn-geometry-nodes.md`.
- CinePack: asset-browser camera moves (push, pan, 360 track, crane, handheld). Paid affiliate. Free alternative: Noise modifier on camera F-curves.
- Fit Lattice: auto-sizes a lattice to an object. Paid. Free alternative: Lattice modifier by hand.
- Gobo Light Textures and Gobos Plus: light cookie packs, Superhive, paid. Free alternative: any grunge image through the gobo node setup in `lighting-render-gn-lighting.md`.
- Roots by curve: a free geometry-nodes tool from a Ko-fi page, creator not named (heard).

## Dropped or covered elsewhere

- Painterly grass with Scatter on Surface (grass cards, Poisson Disk, Pick Instance), `#frame` driver, Is Camera Ray world and fog, Images as Planes, and the basic mist composite already sit in environments.md, shading-and-textures.md and workflow-and-addons.md.
- Texture-paint mask, freckle brush, image-to-PBR and shape-key notes belong to the modeling and texturing references; career, sponsor and pipeline-tool talk (Milanote, PureRef, Omniverse) was dropped.
