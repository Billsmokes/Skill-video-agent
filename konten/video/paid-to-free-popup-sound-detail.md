# Paid-to-free detail: pop-up 3D scene, sound, workflow and tools

Full step-by-step builds for the techniques summarised in `paid-to-free.md`. All mappings UNTESTED — run once and look at frames before relying on them. Open when building the cinematic pop-up case-file scene, doing Vox sound design, setting up presets, or checking whether a named add-on/asset is free or paid.

## 3D in After Effects: cinematic documentary pop-up scene

### Pop-up case-file scene (full AE build)
folder opens, a bank building unfolds from paper, camera flies through the door.
  - Steps:
    1. Photoshop: AI artwork for folder front cover, its reverse, back cover and paper (front and back folding edges must match); isolate building
       (Object Selection tool or Pen), Layer via Copy; load selection (Ctrl-click thumbnail), Select > Modify > Expand about 15 px on the background, Generative Fill to remove the
       building from the ground; split building into sections with Rectangular Marquee and Layer via Cut; cut left and right doors, slightly enlarge them; save layered PSD.
    2. AE import: Composition - Retain Layer Sizes (so each cut has its own bounding box). New comp 1920x1080, 24 fps, Advanced 3D renderer. GLB models from Sketchfab (police car, lamp, phone, ashtray), a Substance material and an EXR environment imported; for each model use Make Comp Size; centre anchors with Ctrl + double click on the Pan Behind tool.
    3. Desk: 3D plane, X Rotation -90; apply Substance wood, darken; lower render and shadow quality while working. Folder comp: 3D on, X -90 on the desk; arrange props with top and left views (side view to check contact).
    4. Folder thickness: duplicate paper layer (Ctrl-D) several times with small offset and rotation, 3D on, press P, Ctrl+Alt drag Z to distribute. Front cover has inside and outside layers close together; Pan Behind anchor on the left edge (hinge); parent inside to outside; keyframe Y Rotation 0 to about 180; fix the gap by keyframing Position so both sides sit flush when open (check bottom view).
    5. Bend: Geometry Options on the cover: Curvature 0 at start, -44% at about 90 degrees, +40% at 180 degrees, Segments 44; copy the three keyframes to the inside layer with segments 44.
    6. Building: 3D on sections; anchor each section at the bottom edge fold (doors on outer vertical edges: left door hinge left, right door hinge right); parent each upper section to the one below (bottom is base); keyframe X Rotation upward slightly past 90 then counter-rotate the upper sections back toward zero as the lower rises; keep slight variations for a handmade look; F9 Easy Ease. Enable Collapse Transformations on nested comps (building into folder, folder into main) so 3D stays in one scene. Doors: parent to bottom section, Y rotation inward.
    7. Police car: separate light bar model with Time Remapping and `loopOut()` (alt-click stopwatch); parent to car; car arrives with a position overshoot (go past, return a few frames later) and X rotation 0 to about 1 and back for braking pitch.
    8. Camera rig: 50 mm camera parented to X-rotation null > Y-rotation null > Position null (3D nulls placed away from the camera as pivots, so the camera orbits); two views while animating; shape the spatial motion path with the Pen tool Bezier handles; add an extra null for the final push; arc over the car hood; Easy Ease and sync car arrival, braking and door opening to the camera.
    9. Depth of field: background image 3D behind the desk; camera Depth of Field on, Aperture about 12, Focus Area Width about 30 (start values); "focus target" null: select null then camera, right-click camera > Camera > Link Focus Distance to Layer; animate the null for focus pulls; animate aperture, focus width and near/far blur through the fly-through.
    10. Transition inside: split layers (Ctrl+Shift+D) after the doors open, trim unused desk/folder; bank interior image 3D filling the doorway (flat image, no real parallax); move focus target inside.
    11. Lighting: Environment Light with Poly Haven "studio small" EXR at reduced contribution; main Spotlight (casts shadows, falloff Inverse Square Clamped) near the desk lamp, tune intensity, radius, cone angle, feather; secondary cool blue spotlight; weak third spotlight on the building; finish with grade, vignette, CC Force Motion Blur on an adjustment layer.
  - Use when / pitfalls: front/back cover edges must line up or gaps appear; nested comps need Collapse Transformations; keep supporting lights weaker than the key.
  - Free equivalent: Blender does all of this natively: Import Images as Planes add-on for the cuts, Empty parents for hinges (origin set via Shift+C/Object > Set Origin), Parent-child chain for the building sections, Simple Deform (Bend) modifier for curvature, camera parented to a three-Empty rig (Ctrl+P), Depth of Field with Focus Object = Empty (Camera data > Depth of Field > Focus on Object), Poly Haven HDRI in World nodes (Environment Texture), Spot Lights with Shadow, and Cycles/EEVEE Motion Blur. Fusion route: ImagePlane3D per cutout, Merge3D, Camera3D with Transform3D parents, Renderer3D with Depth of Field via `Z` depth and `DepthBlur` node. Remotion route: `@remotion/three` with `<group>` pivots and `rotation` driven by `interpolate`.

## Sound design

### Vox sound design workflow
tactile layered SFX plus mix.
  - Steps: Soundly (free version) as library index with six folders: mechanical, tech, tactile, ambience, whooshes, miscellaneous; sources Musicbed,
    freesound.org, Soundly Pro; Soundly preference to copy dropped sounds next to the project (Premiere); add about 10 audio tracks; place camera shutter for black-to-white flash, low-frequency whoosh for emerging objects, paper movement
    stacked under whooshes, marker for drawn lines, stopwatch ticks for chart motion with R (rate stretch tool) to pitch-vary, Alt-drag to duplicate; mouse click, laptop keyboard stroke, cloth
    movement for collapsing windows, subtle digital sound for pixelation, projector hum ambience; restraint: sound only the most important element, not every arrow and text; offsets of a few frames are fine for choppy style; J-cut sounds slightly before the scene.
    Levels: dialogue about -6 dB, music about -20 dB, SFX between -10 and -20 dB; on the music track add Special > Mastering effect, preset "Make Room for Vocals" (frequency pocket).
  - Free equivalent: DaVinci Resolve Fairlight: Fairlight page tracks, Sound Library, Dialogue Leveler, and an EQ with a dip around 1 to 3 kHz on music (or Fairlight "Ducker"/Dynamics sidechain compression); Remotion: `<Audio volume={...} />` inside `<Sequence from={frame}>` with `volume` callback for ducking; Blender VSE: Sound strips with Volume keyframes.

### Layered illusion sound design
build a scene from textures (rain from bacon): distant wind, light rain ambience, thunder crack (a bowling ball roll), close drops (bacon sizzle); search for audio textures not the literal sound.

### Tactile sound categories
paper rustle, felt marker, film camera snap, set click; layer, adjust levels.

### Documentary music choice
neutral, non-competing with narrator, emotionally neutral library music (KPM-style; Vox's source is expensive); marimba gives curious/playful discovery, pizzicato strings give investigative feel; preview tracks against the timeline before licensing (Adobe Stock panel in Premiere).

## Workflow and presets

### Preset workflow (DRY editing)
build a stack once, reuse.
  - Steps: shift-select the properties and Save to the library as an animation preset; FX Console (free plugin) as a search bar for presets; make a transform preset (overshoot, wiggle)
    so motion stacks non-destructively; Motion plugin for easing instead of the graph editor; keep a "sauce" adjustment layer; quick expression shortcuts via an effects search bar.
  - Free equivalent: Remotion: a library of reusable React components/hooks (`useJitter`, `<InkFilter/>`) in a shared package; Fusion: save macros (right-click a node group > Create Macro) and settings in the Bin; Blender: node groups and Asset Browser.

### Rebus typography
weave images and icons into the text layout, replacing words; match the image scale and alignment to the type (IBM logo letters).

## Add-ons, assets and tools named

| Name | Free or paid | For |
| Texture Labs (texturelabs.org) | Free, commercial use | halftone, paper, dust, light-leak, cardboard textures |
| Quick Chromatic Aberration | Free AE plugin | chromatic aberration adjustment layer |
| Depth (AE plugin) | Free | one-click 3D Disperse of layers |
| Saber (AE plugin) | Free | glow on text |
| FX Console | Free | search bar for effects and presets |
| Motion (AE) | Paid (named) | easing presets |
| Soundly | Free tier and Pro | SFX library index |
| freesound.org | Free | SFX |
| Musicbed | Paid | music |
| KPM library | Paid | documentary music source |
| Adobe Stock panel (Premiere) | Paid | overlays, TV frames, music |
| Google Earth Studio | Free, non-commercial | black-and-white map and aerial animation |
| OpenStreetMap, Library of Congress | Free | clean map sources |
| Poly Haven (studio small EXR) | Free CC0 | environment light |
| Sketchfab GLB models | Mixed, check licence | props in AE 3D |
| Substance material | Paid (Adobe) | desk wood |
| Photoshop (Generative Fill, Object Selection) | Paid | cutouts and clean plates |
| Blackmagic Camera app | Free | slow-shutter flash transition footage |
