# Textures, Retro and Print Looks, Shading, Colour and Blur

Grain, paper, halftone, dither, CRT, VHS, risograph/misregistration, engraving, boil, duotone/grit stacks, flat shading, stacked shadows and glows, chromatic split, cutout looks and blur tricks. This file holds the rules and starting values; full entries — exact After Effects (AE) steps, principle, free routes (Fusion, Blender, web/SVG/canvas, Remotion), pitfall, source check — are in the detail files at the end. Open the matching one before building where exact values matter.

## How to read an entry

- **Makes**: the look. **AE**: exact names/values/expressions as read on frame (AE 2024+ names; project settings in Properties). **Free**: Fusion, Blender compositor 5.x, web, Remotion; "untested" routes were not run.
- **Check**: `verified` means values were read from a frame; `heard` means narration only. Prefer the verified numbers.
- AE stacks apply top to bottom, so an effect higher in the Effect Controls runs first.

## Rules that repeat across every recipe

- Put the whole look on one top adjustment layer named "Effects" (Ctrl+Alt+Y) so it toggles on and off.
- Order: colour fixes first, then blur/sharpen, then glow, then displace/shake, then noise, then Tint/duotone, then Posterize Time. Tint collapses colour, so Hue/Saturation after it does nothing.
- Any texture is believable only if it changes a little every 2 to 4 frames, sits inside the shapes, and is tinted into the palette rather than left black or white.
- Match the posterize rate to the rhythm of the art: 12 in a 24 fps comp, 12.5 in 25 fps, 15 in 30 fps.
- Over-size the comp or scale the adjustment's Transform to 101% so shake, displace and rotation do not reveal edges.
- Noise and displace also touch clean vector lines. Use them for rough looks, not crisp ones.

## 1. Grain and noise

- Default grain: 50% gray solid, Overlay (invisible alone), Noise about 10 or Noise HLS Auto (Lightness 5 to 10, Grain Size 2, Speed 12 or 24); Posterize Time 12 slows the crawl. Plain Noise last: 6% crime title, 8% book cover, 10% moody, 20% colour noise off for neon 80s. Add Grain (0.5, Final Output) renders heavy. Noise on a bare adjustment layer softens everything below — hence the gray solid. Scale noise up (350% seen); never stack grain on every layer.
- Banding: project at 16 bits per channel, Noise 1% (2 to 3% if steps persist). Match footage grain by eye at 1 to 2%; skip Match Grain. Add noise before compression, and to titles over noisy footage or they look pasted in.
- Stipple: Dissolve blend turns a soft gradient into per-pixel dither (feathered inverted mask, Feather 55 to 65, Turbulent Displace Amount 30 Size 2 on top to smudge). Re-seeds every frame; hold keys for still grain. Grain inside the art only: 50% gray "Grain Texture", Noise HLS Auto Lightness 100% Speed 24, Scale 100 to 350%, Overlay, Preserve Underlying Transparency on.
- Grain shading: shadow shape parented to body, Set Matte (body alpha) above Roughen Edges (Border 100 to 200, 150 typical, 50 highlight; Scale 10, Sharpness 1, Fractal Influence 1, Complexity 2), Levels on Alpha (black about 33, white about 215), Random Seed `time*4` to boil. Roughen below Set Matte, or it roughens the matte. No effect on adjustment layers (needs alpha); pair with 12 fps.
- Hand-drawn: 4 to 5 painted grain frames looped (`loopOut()`), Fill darker tone of each part colour, Set Matte to the part, parent to it (~36 layers per character).

## 2. Paper and texture loops

- The most reused element: scanned paper (best painted black), 4 layers of 2 to 4 frames, different crops or 90/180 rotations, looped with Time Remapping + `loopOut(type = "cycle", numKeyframes = 0)`. In the shot: Screen at 50% for light specks, Multiply about 40% for dark patches. Keep Curves outside the texture comp (steep: black near 6, white near 46% input) so one texture serves light, heavy and tinted uses. Scan your own; commercial packs are paid.
- Control: Curves above Screen texture (black end about 0.2, top handle about 0.25) leaves sparse specks. Dark twin: duplicate, Multiply, Invert, rotate 180. Recolour via palette solid + Track Matte Luma, VC Color Vibrance (free) + Fill, Tint, or Extract + Fill. Tint specks a palette colour, not black.
- Per piece: 50% gray Overlay texture, Set Matte to piece, parented, second source on alternate copies. Poster warp: paper loop as Displacement Map (Luminance, Max -2/-2) + Turbulent 3/30 + `wiggle(6,1.5)` + Posterize 6, synced to texture rate. Excess map contrast = fuzzy edges.
- Wear/fills: Silhouette Luma = hole-punch wear; Motion Tile Mirror Edges tiles a small texture; re-seating one texture every 4 frames reads as a fresh sheet. Watercolour shadow: clipped blobs, opacity 25 to 35%, red-channel Curves so shade stays warm, never black. Photoshop/Krita clipping masks; texture only away from the light.

## 3. Boil, stepped time and shake

- On twos: Posterize Time 12 @24 fps, 12.5 @25, 15 @30, 6 for chunky stop motion. As an expression first line, `posterizeTime(6);` steps only that property. The effect steps only layers below its adjustment layer.
- Hand-drawn boil needs three things: line boil, line texture, low frame rate. Turbulent Displace Amount 2 to 4 (12 on Size 3 for character art; 50 default is far too strong), Size 40, Complexity 2, Random Seed `posterizeTime(6); time*1500` or `time*4` (that is about 4 changes a second, not every 4 frames; 6 to 8 faster, 2 calmer). Second displace Amount 30 Size 2 for edge grit. Posterize Time 12 below the stack. Web route proved 2026-11-07: SVG `feTurbulence baseFrequency=0.025` numOctaves 2 into `feDisplacementMap scale=10`, integer seed `Math.floor(t*4)+1`, redrawn at 12 fps.
- Fine grit: Turbulent Displace 30/2, Complexity 5 (1 in other pieces), Pin All, Antialiasing Low; or Roughen Edges twice (large then small Scale/Border) plus Simple Choker for rounded hand-cut corners. Static Evolution for still grit, animated for boil.
- Gate weave: Transform Position `wiggle(12,1)` most used, `wiggle(12,3)` stronger, `wiggle(6,2)` misregistration, Scale 101%. Rate matches animation rate. Half values on a title for parallax; never full strength on both.
- Real sources: flame around a shifting sine-wave spine (14 frames on twos, printed, edges burned, photographed); traced 12-frame loop over a pale plan with registration marks (15 to 20 min/frame). Computer for plan, hand for surface; 3 to 6 hours each.

## 4. Print looks

- Halftone, no plugin: dot grid (CC Ball Action Grid Spacing 4 Ball Size 12; 6/24 bigger) under Camera Lens Blur whose Blur Map is the animation (Luminance, Invert Blur Map, Radius 5 to 6, Iris Hexagon), Levels crushing dots solid, base blurred 8 so lines do not fall between dots, `wiggle(12,3)` on dots, Posterize 12. Canvas proved 2026-11-07: 8 px grid, radius `0.72*8*(1-luminance)^0.8` from the 6 px blurred base, origin jittered per frame.
- CMYK: cyan/magenta/yellow Multiply, Radial Blur Spin/Zoom, PNGs, Photoshop Color Halftone per frame (Radius 6, angles 105/75/90/45) via action + Batch, paper Multiply/Screen, `wiggle(6,15)`, Posterize 6. Screen per frame or dots slide. Batch needs paid Photoshop; canvas rotated channel grids are free.
- Misregistration: split line and fill by luma (desaturate -100 + steep Curves, Luma Matte for colour, Luma Inverted for outlines) or Extract (Black Point 57, White 255, and reversed for lines), nudge one plate a pixel or two every 2 frames. Dark halo is part of the look.
- Photocopy newsprint: Saturation -100, S-curve, nested flat stroke borders (about 250 px dark below, 100 px palette colour above).
- Engraving: five luminance bands (Posterize 5), each a hatch weight (Zig Zag 5/30, Repeater about 439, strokes 1/2/5/7, Extract White 111 to 32/Softness 30, cross-hatch 45/-45). Blur 2 + Levels tapers grays; Fractal Noise dashes them. High-contrast source; heavy render.

## 5. Dither

- Ordered dither, no plugin: Bayer pattern (8x8, also 2x2/4x4/line/blue-noise) on Overlay above footage, Threshold (Level 128) on an adjustment layer above. Duplicate pattern at 50 to 100% for more gray steps. Error diffusion (Floyd-Steinberg) needs code or a paid plugin (Retro Dither about 50 USD, Pix Dither about 20 USD).
- Chunky pixels: Mosaic sized by expression `thisComp.width/effect("Dither Scale")("Slider")`, pattern Scale multiplied by the same slider (never 0, integers only), Sharp Colors on, pattern layer Draft quality, render Current Settings not Best. Colour: Tint after Threshold, or Posterize 2 per channel for 8 colours. Distort the pattern layer (Wave Warp, Turbulent Displace, CC Lens), not the picture. Plan dither from the start; it steals the show.

## 6. Screen and analogue looks

- CRT: per-channel phosphor mask. 30x23 red/green/blue cell tiled by CC RepeTile to 3840x2160, alternate rows offset (Venetian Blinds 50%/0/Width 60 + Displacement Map Max 6), footage split by Shift Channels + Set Matte per channel, grid at 50% sets dot size.
- VHS: layer small imperfections — Wave Warp Square Height 8 Width 800 Speed -0.5, flicker Curves with Opacity `wiggle(12,100)`, feathered colour bars, Gaussian Blur, three stacked Glows. Quick version: Noise 25% colour, Posterize 12, Blur, Sharpen 200.
- LED glitch: Block Fractal Noise (Contrast 400, Scale Width 650 Height 72.7, Complexity 6, Evolution `time*500`) as Displacement Map (Max Horizontal keyed 0 to 281) then CC Ball Action (Spacing 2 to 5, Ball Size 55 to 83). Deep Glow is paid; stacked Glows stand in. Same noise on Overlay 30% is a glitch overlay; Colorama with the noise as phase source recolours hyper-colour.
- Era = limits, not filters: 70s linear elements + VHS jitter + real CRT capture; 80s emerald facets + retro stack + highlight copies blurred H/V for flare crosses (Blender Glare Streaks); 90s anime degrade = Find Edges Screen 50%, directional blurs, Saturation -41 Soft Light, CC Vignette 75, `wiggle(12,1)` 101%, Blur 2, Noise HLS Lightness 3%, Posterize 12.

## 7. Finishing stacks (one adjustment layer)

- The usual three: Transform `wiggle(12,1)` Scale 101, Noise HLS Auto (Grain Size 1, Speed 24), Posterize Time 12. Unifies mixed assets; keep shake that small.
- Retro halation (4K; soften 1080p): Blur 8, Sharpen 300, Curves white down, glow (Deep Glow paid/stacked Glows), Curves 2, `wiggle(6,2)` (`6,1` @1080p) 101%, Noise HLS Lightness 5 Size 2 Speed 12; Drop Shadow 25% per element (cel shadow), texture Screen 50%.
- Gritty duotone: Hue/Saturation Red Lightness about -60 first (or reds turn purple), Noise 40% colour, hard S Curves, Tint to one colour, Posterize 15 @30 fps or 12 @24. Noise below about 40% and the shape dies.
- Hand-animated: blurred duplicate on Pin Light for bloom, Gradient Ramp Overlay 50% haze, Turbulent Displace 30/2/1 + Posterize 12 (12.5 read on frame), textures on top.
- 80s glow/noise/tint: Glow Threshold 80% Radius 200, Noise 10% (fixes banding), Tint dark blue to red; neon version three Glows, Noise 20%, Curves crushing blacks/whites so grain lives in greys, Posterize 12.5.
- Degrade and unify: Gaussian Blur 4 to 5 then Sharpen to about 300 (or Unsharp Mask 100 to 150, Radius 4); reduced fidelity makes 3D and stock belong together.
- Match character to plate, not reverse: Saturation -12 to -23, Lightness -10, channel Curves (whites yellow, shadows purple), Blur 2 to 3, Noise HLS Lightness 4 to 5%; shared grade after. Biggest problem first.

## 8. Lighting and shading

- Four-step flat shading: form shadow, AO (Multiply, feathered mask, Subtract where no shadow, Mask Feather tool varies softness), reflected light (black fill, Inner Glow, Screen), highlights (sharp for juicy, blurred for rough); optional translucent gel (gradient + feathered solids + displace). Do not shade everything; some projects skip steps.
- Feathered masks are the cheap light: Feather 12 rim, 55 to 100 head shadow, 500 blob, 1000 passing shadow. Vignette and spotlight the same way (two solids for a spotlight centre, not one radial gradient).
- Layer styles follow alpha, re-shade on base-colour change: ball = Inner Shadow (Multiply 75%, Angle 120, Distance 85, Size about 100) + Inner Glow (Choke 20%, Size 100) + Bevel (Size 215 max, shadow recoloured) + Gradient Overlay on Overlay. Animated art: Inner Glow Overlay, not Screen.
- Form shadow clipped to body: loose Pen shadow overextending the edge, Wave Warp Sine 5/80/60/0.3, Set Matte to body, Simple Choker 20 after the matte so a lit rim shows; parent to a light null.
- Shadows are stacks: paper 30%/3/10, 15%/6/25, 10%/10/50 (opacity/distance/softness), Direction 125 to 135, Bevel Alpha Thickness 1 (never above 2; above about 1 looks bad); natural four up to 20%/80/300. Tint shadows toward the background, link Directions to one control (Copy with Relative Property Links). Three or four layers enough; render time rises fast.
- Reactive shadow: dark fill + CC Radial Fast Blur 86 to 94 Zoom Brightest + CC Composite, Center pickwhipped to light Position. Contact: flattened duplicate, Feather 480 to 500, Blur 100 to 200, 50%. Reflection: Flip Vertical, Overlay, Feather 1000, 50%, Blur about 50. Circle reflected light: neighbour copy, Set Matte, Blur 87 to 150, Set Matte again.
- Glow is stacks too: duplicate Glow two or three times, Radius up, Intensity down (lava 10/75/300 at 1.0/0.8/0.5, Threshold 85%; chrome text 10/30/70/200, Threshold 99%). Then hand-place feathered colour solids where light would fall and restore washed-out colour. AE Glow is slow; Deep Glow/Trapcode paid. Blender: compositor Glare (EEVEE bloom removed in 4.2).
- Light effects: luma side lights (pre-lit renders as masks for any colour); pool ripple Fractal Evolution `time*700`; strobe S-curve, Opacity 0/100/0, `loopOut("cycle")`; lightning dark/lit paintings swapped by uneven keys, one driver pickwhipped, bolt frozen in 1-frame precomp, glow (default)/25/100/200; shine = travelling wobbly rectangle matte; shimmer/gradients = feathered blobs (about 511) under Turbulent Displace 50, Evolution `time*200`, seed per colour, neighbouring hues only; cutout thickness = about 10 alpha copies +2% scale, Choker 5/-5. Soft 80s: clipped saturated brushes, blue shadows, pink rim.

## 9. Colour and channel looks

- Palette: eyedrop five squares from a moodboard, then nudge hue, saturation and brightness together in HSB; few colours, one accent. Worked palette: #181A1F, #632929, #B82A25, #674E99, #F8E9CE.
- RGB split: three Shift Channels copies (one channel each, others Full Off) on Add, nudged 1 to 3 px (yellow/cyan fringes); Directional Blur about 10 along the offset for CRT fringe; Optics Compensation FOV about 15 grows split toward edges; breathing version Turbulent Displace 30/100/1 per channel, different seed each, Posterize 12.5.
- Additive RGB recombines to white/secondaries without mud. Kaleidoscope: CC Radial Fast Blur 84, Gaussian Blur 100, Twirl 230/30, CC Kaleida 50 Starlish, CC Lens 107/100, Noise HLS Lightness 10 — blur above mirror. Gray = no move in displacement; white/black push opposite.
- Colorama: luminance into a hue cycle (Phase Shift 0 to 360 rainbow; `time*100` on a gradient over 50% gray type on Overlay = chrome reflections; better on thin type).
- Star glow without Starglow (paid): Directional Blur 45/-45, Length about 260/344, steep S Curves, Screen. Slit-scan/glitter in detail; pre-render before four Glows.

## 10. Stop-motion and cutout looks

- Paper boil: Wiggle Paths Size 20, Detail 0 to 10, Corner, Seed `posterizeTime(6);` then `time*50+(index*100)` (first line; index = per-layer seed). Reused pieces: `posterizeTime(6)` + `wiggle(6,2)` Position. Paths for re-cut, position for reused.
- Utilities: matte from footage (Blur 25.8, Threshold 128, Extract White 0/217 or Black 31/255, one only); warp matte not artwork; cycling fills 4-frame steps `loopOut("cycle")`; spiral Scale 89%/layer; Motion Tile Phase 180 = brick rows; turntable PNGs fake 3D.
- Strata-cut clay: photographed frame by frame, geometry fixed in post, background a soft blurred echo of the subject. Digital mirror background dropped as too digital.

## 11. Blur (shape, depth, look)

- Rounded corners and gooey merge: Gaussian Blur about 20, then Levels on Alpha, triangles toward the middle until crisp (leave a slight gap or jagged). On an adjustment layer the same pair merges nearby shapes like metaballs. More blur, larger radius; re-tighten Levels.
- Depth of field: grayscale map (white = maximum blur) driving Camera Lens Blur Radius 50, Iris Hexagon, Highlight Threshold 204; animate Blur Focal Distance to rack focus. Compound Blur takes maps too, looks worse. High render time.
- Breathing focus: Blur Radius 0 to about 4 at 1 s back to 0, Easy Ease, repeat 6 and 8 px at story beats. Hexagon highlights; about 1.03 s a frame at 75 px. Use Gaussian Blur when render time matters.

## 12. Organic FX

- Ink bleed: Camera Lens Blur with a Fractal Noise map (Smeary, Soft Linear, Contrast 250, Scale 500, Complexity 6), Blur Radius keyed 0 to 150 over about 2 s; new seed re-rolls the pattern; Subtract mask (Feather 99 and 300) keeps letters legible; Find Edges on Multiply pools pigment at edges. CSS alone cannot do it.
- Light leaks: Fractal Noise (Scale 600, Contrast 50, Complexity 1), Tint red/blue, Screen, Ellipse mask Feather 1000 keyed about 6 frames following a real leak's timing. Noise, not flat colour, so light has turbulence.
- Scan lines and dirt: Fractal Noise (Contrast 200, Brightness -50, Scale 300) + Venetian Blinds (Completion 50 to 59%, Direction 90, Width 4), Blur 4, Multiply, plus a second noise-only Multiply solid. Stack structured and random noise so no layer is clean.

## Licences, paid items and plugin stand-ins

- Free from source: project files (texture loops, dither patterns, Hand Drawn setups) behind creator email form/links, third-party textures removed, not downloaded here. Named Photoshop brushes behind creator links/Adobe; Krita is free. VC Color Vibrance free, name your price.
- Paid, ideas only: Deep Glow (stacked Glows or Blender Glare), Trapcode Starglow (Directional Blur ±45 or Glare Streaks), Shadow Studio 2 (stacked Drop Shadows), Retro Dither and Pix Dither (Bayer plus Threshold), Yellow Images 360 heads, pre-lit bust packs, stock textures, Epidemic Sound lightning SFX, paid engraving project, Kyle T. Webster brushes (Adobe subscription).
- AE status: Lightning Obsolete but present (Advanced Lightning current); CC Ball Action/Kaleida/Lens/RepeTile bundled Cycore, still ship; Posterize Time, Turbulent Displace, Roughen Edges, Camera Lens Blur, Noise HLS Auto, layer styles ship today.

## Detail Files

Read with `muse.read` before building the look.

- `~/workspace/custom-skills/video/2d-textures-grain-paper-detail.md` — §1–2 grain, stipple, grain shading; paper loops, texture control, per-piece texture. Open for grain/paper work.
- `~/workspace/custom-skills/video/2d-textures-boil-print-dither-detail.md` — §3–5 boil/shake, print looks, dither. Open for boil, shake, print or dither work.
- `~/workspace/custom-skills/video/2d-textures-screen-finishing-detail.md` — §6–7 CRT/VHS/LED/era looks; all finishing stacks. Open for screen looks or a finishing stack.
- `~/workspace/custom-skills/video/2d-textures-shading-detail.md` — §8 first half: flat shading, masks, layer styles, shadows, reflections. Open before shading flat art.
- `~/workspace/custom-skills/video/2d-textures-light-glow-detail.md` — §8 second half: glows, side lights, strobes, lightning, shine, shimmer, gradients, cutout thickness. Open for glow/light work.
- `~/workspace/custom-skills/video/2d-textures-colour-cutout-detail.md` — §9–10 palette, RGB split, kaleidoscope, Colorama/chrome; cutout boil/utilities, clay. Open for colour or cutout work.
- `~/workspace/custom-skills/video/2d-textures-blur-organic-licences-detail.md` — §11–12 blur, ink bleed, leaks, scan lines, licences. Open for blur/organic work or plugin/pack status.
