<!-- skill-navigation:start -->
## Reading map

Read the quick map and core recipe first, then open the one detail file for the technique you need and read its whole entry.

- [Paid tools to Resolve, Remotion and Blender](#paid-tools-to-resolve-remotion-and-blender)
- [Quick map (untested)](#quick-map-untested)
- [Art direction: the "analog Vox" system (core recipe)](#art-direction-the-analog-vox-system-core-recipe)
- [Texture and colour rules](#texture-and-colour-rules)
- [Line, markup, camera and transitions](#line-markup-camera-and-transitions)
- [3D pop-up scene](#3d-pop-up-scene)
- [Sound design](#sound-design)
- [Workflow and presets](#workflow-and-presets)
- [Detail Files](#detail-files)
<!-- skill-navigation:end -->

# Paid tools to Resolve, Remotion and Blender

After Effects, Premiere, Twixtor, Saber and Element 3D style effects mapped to free tools. All mappings are UNTESTED: the first set of lines was written from memory and the replacements come from tutorials, not from a run on this machine. Run an effect once and look at frames before you rely on it. The creative recipe (Vox look, art direction) belongs to `2d-generalist`. This file only says how to build each piece with free tools. Full builds for the techniques summarised below are in the detail files listed at the end.

## Quick map (untested)

| Paid tool or effect | Free replacement | Where the steps are |
| --- | --- | --- |
| Twixtor | Resolve Optical Flow retime with cleaned frames, Render in Place | `retime-and-speed.md` |
| CC Time Blend | Fusion Time Blend with Loop nodes | `fusion-effects.md` |
| Saber | Fusion Glow plus Blur on a Text+ or mask, Neptune style glow | `fusion-effects.md` |
| Element 3D, Depth | Fusion 3D (Replicate 3D, Text 3D) or Blender then import GLB or EXR | `fusion-effects.md` |
| Roughen Edges, Halftone, Turbulent Displace | Fusion nodes of the same job | `fusion-effects.md` |
| Lumetri, Dehancer | Resolve Color page (Dehancer is paid OFX) | `color.md` |
| Warp-O-Matic, Tween | Displace plus Create Bump Map (Studio free fallback) | `fusion-effects.md` |
| Premiere and AE transitions | Adjustment-clip Fusion transitions | `transitions.md` |
| AE camera shake, Wiggle | Fusion Camera Shake, Shake modifier, Anim Curves | `shakes-and-camera.md` |
| AE Posterize Time | Frame hold in Resolve Retime or Remotion frame quantising | core recipe below |

## Art direction: the "analog Vox" system (core recipe)

### Analog-over-digital stack (Vox look)

Makes a flat 2D comp read as paper, screen or print instead of vector. Apply as the last adjustment layers over every comp in a piece. Vox frame rate sits near 12 and eases are long (1 to 2 s); almost no solid colours, every fill is mapped to a texture.

1. Background never pure white: pick a warm or cool tone and nudge about 4% (paper absorbs room light).
2. Roughen sharp lines: Roughen Edges, border size 2 to 3.
3. Texture layer (halftone grunge from texturelabs.org, scaled down, 50% grey) on an overlay-family blend mode.
4. Adjustment layer "chromatic aberration and vignetting": Quick Chromatic Aberration about 0.8 (1.5 looks amateur) plus Lumetri Color > Vignetting.
5. Light-leak texture on top, blend mode Add (black background, so use the lighten family).
6. Adjustment layer with Posterize Time 12 (8 for a collage look).

Free equivalent — Fusion: Background (warm grey) > Merge with Loader (halftone) in Overlay mode > custom chromatic aberration via three Channel Booleans with offset Transform nodes on R and B > Vignette node > Merge (Add) light leak > frame-hold via Fusion `Time Stretcher` or a `Fuse` posterize. Remotion: stack `<AbsoluteFill>` layers with CSS `mix-blend-mode: overlay|add`, SVG `feColorMatrix` and `feOffset` per channel for aberration, CSS `radial-gradient` vignette, and quantise time with `const f = Math.floor(frame/2)*2` (12 fps from 24).

### Posterize Time / cutting on twos or threes

The choppy hand-made frame rate. Adjustment layer named "posterize", Effect > Time > Posterize Time, frame rate 12 (24 on twos); 8 on threes for a stronger collage feel. Stop-motion versions: 8 fps on page turns, 4 fps for a macro paper slide. Apply once per comp on a top adjustment layer, not per layer.

Free equivalent — Remotion: wrap time (`useCurrentFrame()`, `Math.floor(frame/2)*2`) before computing any animation. Fusion: Time Speed node set to hold, or Resolve Edit page "Retime" > "Frame Hold on N". Blender: F-curve Stepped Interpolation modifier (Graph Editor > Add F-Curve Modifier > Stepped Interpolation, step size 2).

### Footage homogenization, layered backgrounds, motif

Mismatched archival clips look like one source when every clip gets identical treatment — the exact effects matter less than identical treatment, and grade-matching comes before texture. The reference stack: film grain, blur map (edges soft, centre sharp), chromatic aberration, with each clip's grade pulled toward one muted, slightly cool look. Full values and free equivalents are in the texture detail file, along with layered backgrounds (2 to 4 subject images, precomped, Tint mapping blacks to dark grey and whites slightly brighter, plus texture) instead of flat solids.

Recurring motif for creator identity: a colour, pattern or signature sound repeated in every video (grid lines in a "blueprint" series; a gasp sound effect). Several motifs stacked build recognition.

## Texture and colour rules

### Blend mode and texture normalisation

Stops a texture shifting colours. White-background texture: Darken family (Multiply). Black-background texture: Lighten family (Screen/Add). For Overlay or Soft Light: desaturate, then add Levels and move the middle grey (gamma) point to the histogram peak so the texture centres on 50% grey; stack a second Levels to strengthen. Control strength with a Curves effect on the texture itself, not layer opacity (opacity muddies colours).

Free equivalent — Fusion: Loader > ColorCorrector (Saturation 0) > ColorCurves/`Gamma` match to 0.5 > Merge with Apply Mode Overlay/Soft Light, strength via Blend slider after curves. Remotion: pre-process with CSS `filter: grayscale(1) contrast(x) brightness(y)` then `mix-blend-mode: overlay`. Blender: Compositor Mix node (Overlay/Multiply) with a Color Ramp or RGB Curves on the texture.

### Scale, frequency channels, text in a surface

Free textures (texturelabs.org) are huge, so scaling them down runs out of texture: tile them (AE CC RepeTile, Photoshop Pattern layer, Fusion `Tile` or Transform with Edges: Wrap, CSS `background-repeat: repeat; background-size`, Blender Texture Coordinate > Mapping (Scale) into an Image Texture with Extension Repeat). Drop a quarter (coin) on the design as a real-world size reference, scale until detail sizes look right next to it, delete the coin. Seams are fine for overlays.

Texture as frequency channels: highs = fine noise; mids = halftone pattern (medium density); lows = animated light refractions (broad soft distortions). One texture per band; two mids in the same band go muddy.

Text must not look pasted on: break its sharp edges (Turbulent Displace size down to 2), bend it with the surface (Displacement Map mapped to the texture beneath), match grain inside the text to the texture, never use pure white or pure black text, and set text on Multiply. The same family covers print decay, the full Netflix-documentary typewriter build, real-looking paper (opacity down about 5%, highlights pulled down about 10%, never pure white), risograph overprint, halftone/moire, collage cohesion, analog crunch, animated shadow patterns, movie-title halation, fractal-noise light streaks and three-layer photo depth — full steps and free equivalents in the texture detail file.

## Line, markup, camera and transitions

Full builds are in the line/camera detail file: gate weave and exposure flicker (`wiggle` on Position and on Exposure, e.g. `wiggle(24, 0.05)`, plus grain), screen/CRT treatment, pencil/pen line draw, marker highlighter, contrast and focal callouts, radio-wave location pulse, ink-bleed and logo reveals, Vox animated text presets, Spotify Wrapped 2025 look, stylised audio visualizer, 2.5D parallax from a still, Vox-style map animation and page turns on documents. The rules that decide most of them:

- Pencil line: rough path, stroke 5 px, Trim Paths End 0 to 100 over 1 s, Roughen Edges border about 3.5 — border must stay below stroke width (border 8 on a 5 px stroke erases it). Edge boil: Random Seed `time*4`, Posterize Time 12 on top. Free: Remotion SVG `strokeDashoffset` (or `@remotion/paths` `evolvePath`) with `feTurbulence` seed changed every 3 frames; Fusion Polyline mask Write On plus Displace; Blender Grease Pencil Build + Noise modifiers.
- Marker highlighter: yellow stroke about 25 px on Multiply so black text shows, Trim Paths with minimal easing (viewer is reading along), stagger duplicates line to line. A highlighter cannot cover a big header.
- Jitter instead of wiggle for paper-cutout motion: values snap to a new random offset every few frames rather than smoothly oscillating. Remotion: `const step = Math.floor(frame/4); const x = (random(`x${step}`)-.5)*8;` Fusion: Perturb modifier plus held Time Speed; Blender: Noise F-Curve modifier + Stepped Interpolation.
- Cutting the curve (seamless cut): keyframe scale/position with heavy ease in and out, parent the second object to the first so they share the movement, and hard-cut at the peak of the velocity curve in the Graph Editor. Cut on action, never on stillness. Free: reuse one Remotion `interpolate`/`Easing.bezier` transform across the cut `Sequence`; Fusion Transform keys with a 0-frame Dissolve at peak velocity; Blender shared F-curve on an Empty parent with a timeline-marker camera cut.

## 3D pop-up scene

The cinematic documentary pop-up scene (folder opens, a bank building unfolds from paper, camera flies through the door) is an 11-step AE build: Photoshop cutouts with clean plates, layered PSD imported retaining layer sizes into a 1920x1080, 24 fps Advanced 3D comp with Sketchfab GLB props and a Poly Haven EXR, hinged folder and building sections parented in chains, bend curvature keyframed through the fold, a 50 mm camera on a three-null orbit rig, focus pulled via a linked null, and spotlight lighting over an environment light. Front/back cover edges must line up or gaps appear; nested comps need Collapse Transformations; supporting lights stay weaker than the key.

Blender does all of this natively and is the free route: Import Images as Planes for the cuts, Empty parents for hinges, Simple Deform (Bend) for curvature, camera parented to a three-Empty rig, Depth of Field focused on an Empty, Poly Haven HDRI in World nodes, Spot Lights with shadows, Cycles/EEVEE Motion Blur. Fusion (ImagePlane3D, Merge3D, Camera3D, DepthBlur) and Remotion (`@remotion/three` group pivots) routes, and every AE value, are in the pop-up/sound detail file.

## Sound design

Vox workflow: Soundly (free version) as library index with six folders — mechanical, tech, tactile, ambience, whooshes, miscellaneous — about 10 audio tracks, tactile SFX (paper movement stacked under whooshes, marker for drawn lines, stopwatch ticks pitch-varied for chart motion), restraint (sound only the most important element, not every arrow and text), offsets of a few frames are fine for the choppy style, and J-cut sounds slightly before the scene. Levels: dialogue about -6 dB, music about -20 dB, SFX between -10 and -20 dB; music gets a "Make Room for Vocals" mastering preset (frequency pocket). Free equivalent: Resolve Fairlight (Sound Library, Dialogue Leveler, EQ dip around 1 to 3 kHz on music or sidechain ducking); Remotion `<Audio>` in `<Sequence>` with a `volume` callback; Blender VSE sound strips with Volume keyframes.

Layered illusion: build a scene from textures and search for audio textures, not the literal sound (rain from bacon sizzle, thunder from a bowling ball roll). Documentary music stays neutral and non-competing: marimba gives curious/playful discovery, pizzicato strings give an investigative feel; preview against the timeline before licensing. The full SFX placement list is in the pop-up/sound detail file.

## Workflow and presets

Preset workflow (DRY editing): build a stack once, reuse it — shift-select properties and save an animation preset, FX Console (free) as a search bar for presets, a transform preset (overshoot, wiggle) so motion stacks non-destructively, Motion plugin for easing instead of the graph editor, and keep a "sauce" adjustment layer. Free equivalent: Remotion reusable components/hooks (`useJitter`, `<InkFilter/>`) in a shared package; Fusion macros and Bin settings; Blender node groups and Asset Browser.

Rebus typography: weave images and icons into the text layout, replacing words; match the image scale and alignment to the type.

Free assets named across these builds: Texture Labs (texturelabs.org, free, commercial use) for halftone/paper/dust/light-leak/cardboard textures, Quick Chromatic Aberration, Depth and Saber (free AE plugins), FX Console, Soundly free tier, freesound.org, OpenStreetMap and Library of Congress for clean maps, Google Earth Studio (free, non-commercial), Poly Haven CC0 EXRs, and the Blackmagic Camera app. Paid or licence-check items (Motion, Musicbed, KPM, Adobe Stock, Substance, Photoshop, Sketchfab GLBs) are listed with their uses in the pop-up/sound detail file.

## Detail Files

- `~/workspace/custom-skills/video/paid-to-free-texture-type-detail.md` — full builds for footage homogenization, layered backgrounds, authentic scanned texture, text in a textured surface, print decay, the Netflix typewriter build, real paper, risograph, halftone/moire, collage cohesion, analog crunch, animated shadow, movie title, light streaks and photo depth, each with Fusion/Remotion/Blender equivalents. Open with `muse.read` when building any texture, type or print look.
- `~/workspace/custom-skills/video/paid-to-free-line-camera-detail.md` — full builds for gate weave/flicker, screen/CRT treatment, pencil line, marker highlighter, contrast/focal/radio-wave callouts, ink-bleed reveals, animated text presets, jitter, Spotify Wrapped look, audio visualizer, cutting the curve, 2.5D parallax, Vox maps and page turns, each with free equivalents. Open with `muse.read` when animating lines, markup, callouts, camera depth or transitions.
- `~/workspace/custom-skills/video/paid-to-free-popup-sound-detail.md` — the full 11-step AE pop-up case-file build with Blender/Fusion/Remotion equivalents, the full Vox sound-design placement list, layered illusion and tactile categories, documentary music choice, preset workflow, rebus typography, and the complete add-ons/assets/tools table (free or paid, what for). Open with `muse.read` when building the pop-up scene, designing sound, or checking a named tool's licence.
