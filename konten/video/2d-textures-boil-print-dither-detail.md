# 2D textures detail: Boil, print looks and dither (§3–5)

Full recipes for the main textures/retro/shading reference (`~/workspace/custom-skills/video/creator-generalist/references/upstream/plugins/2d-generalist/skills/2d-generalist/references/textures-retro-and-shading.md`), which defines `verified`/`heard`/`untested` and the rules that repeat across recipes. Open before boil/stepped-time/shake, halftone, CMYK, misregistration, photocopy, engraving or dither work.

## 3. Boil, stepped time and shake

### Posterize Time: on twos
- Makes: smooth digital motion that reads as traditionally animated.
- AE: Effect > Time > Posterize Time, Frame Rate 12 in a 24 fps comp (12.5 in 25 fps, 15 in 30 fps, 6 for chunkier stop motion). On an adjustment layer it steps everything below it; as the first line of an expression, `posterizeTime(6);` steps only that property (the boil but not the art).
- Principle: fewer distinct frames hide tweening, unify layers of different rates, and 12 fps is the traditional hand-drawn rate.
- Free: Remotion `Math.floor(frame/2)*2`; CSS `steps()`; Blender Output Frame Step 2 or Stepped F-curve modifier (Blender 5.x unverified); Fusion Time Speed hold (untested).
- Pitfall: Posterize Time as an effect affects only layers below the adjustment layer.
- Check: verified [Frame Rate 12.0 and 12.5 frames in several comps]. Noise 8% plus Posterize 6 on the stop-motion "Effects" layer verified for the Noise 8% and field; final 6 heard.

### Hand-drawn boil stack (Turbulent Displace)
- Makes: clean vectors that look redrawn every frame.
- AE: adjustment layer "Hand Drawn Effects". Turbulent Displace 1 ("boil"): Displacement Turbulent, Amount 2 to 4 (3 on Size 50 for tattoo-type, 12 on Size 3 for character art, 50 default is too strong), Size 40, Complexity 2. Evolution Options > Random Seed expression `posterizeTime(6); time*1500` for a stepped, fast re-seed, or the shorter `time*4`. Note `time*4` raises the seed 4 per second, so the visible change is about 4 times a second, not every 4 frames; raise the multiplier to 6 or 8 for faster, 2 for calmer. Turbulent Displace 2 ("texture"): Amount 30, Size 2, Complexity 2 to 4 for edge grit. Posterize Time 12 below the whole stack. Optional on the line layer only: Roughen Edges, Edge Type Rusty, Border 1 to 1.5, Scale 200, for pencil. Transform with Position `wiggle(12,2)` added for tattoo-type work; Posterize Time 8 in that piece. Turn off Roughen in Illustrator before import so AE owns the boil.
- Principle: three things make hand-drawn read: line boil (frame-to-frame wobble), line texture (small noisy edge) and low frame rate. Small, loose boil reads as pencil; larger reads looser. Size sets the width of the wave, Amount sets how far.
- Free: Fusion Displace driven by Fast Noise with seed or Z shifted by `floor(time/4)`; Blender Grease Pencil Noise modifier with a stepped seed or compositor Displace with a stepped W (route untested); web SVG `<feTurbulence baseFrequency=... seed={Math.floor(t*6)}>` into `<feDisplacementMap scale=2>` (proved 2026-11-07 at 960x540: `baseFrequency=0.025` numOctaves 2 with `scale=10` shows a clear per-frame wobble; `baseFrequency=0.012` at scale 18 is invisible; the seed must be an integer, `Math.floor(t*4)+1`), plus a second at scale 30 with high baseFrequency, redrawn at 12 fps (Remotion `Math.floor(frame/4)`).
- Pitfall: two Turbulent Displace instances with the same expression move together (intended); over-size the comp because edges shift.
- Check: verified [Amount 2/Size 40/Complexity 2 with the two-line expression; `time*4`, Amount 4, Amount 12/Size 3; second displace 30/2/2; `wiggle(12,2)`]; Posterize 8 heard.

### Fine grit on edges and Roughen Edges layering
- Makes: shapes that lose the clean vector edge (hand-cut paper, rough brush, printed ink).
- AE: Turbulent Displace on an adjustment layer: Amount 30.0, Size 2.0, Complexity 5.0 (1 in other pieces), Evolution 0, Offset 960,540, Pinning Pin All, Displacement Turbulent, Antialiasing Low. For a brush illustration match: Roughen Edges, Edge Type Roughen, Border 6, Edge Sharpness 2.04, Fractal Influence 1, Scale 11, Complexity 3. For layered edges: Roughen Edges twice (large Scale with a larger Border, then small Scale with a small Border) plus Simple Choker (negative then positive) to force rounded corners.
- Principle: multiscale noise on an edge reads as paper or ink. Keep Evolution static for still grit, animate for boil.
- Free: SVG `feTurbulence baseFrequency~0.5 numOctaves=5` plus `feDisplacementMap scale=30` (scale 2 to 4 for subtle); Fusion Displace with Fast Noise; Blender compositor Displace with a noise texture.
- Check: verified [Fine Grit comp values; Roughen Edges panel; always-on distress stack with Posterize 12.5 in a 25 fps comp]; double Roughen heard.

### Gate weave and misregistered shake
- Makes: film moving through a loose gate; a scanned-poster wobble.
- AE: top adjustment layer, Effect > Distort > Transform, Alt-click Position, `wiggle(12,1)` (12 times a second, 1 px; most used), `wiggle(12,3)` stronger, `wiggle(6,2)` or `wiggle(6,1.5)` for misregistration (6 shifts a second), `wiggle(12,12)` for tension trimmed to about 0.5 s, `wiggle(6,15)` for a heavy image-sequence jump. Scale 101% to hide edges. Copy the Transform to a title for parallax at half values. Hand-keyed alternative: a null parented to everything, nudged on each other frame.
- Principle: nothing in old media is perfectly still; the rate should match the animation rate (12 shakes a second for 12 fps).
- Free: Fusion Transform Center with a Perturb modifier; Blender Noise modifier on an empty's location (Strength 1, low Scale) or Transform node with a noise driver; Remotion `random(seed + Math.floor(frame/7))` offsets or `@remotion/noise` `noise2D` at 12 Hz; CSS stepped `translate`.
- Pitfall: do not apply on both comp and title at full strength.
- Check: verified [`wiggle(6,2)`, `wiggle(12,1)` typed on frames]; `wiggle(12,3)` and the 7-frame variant heard.

### Frame-by-frame sources: flame, traced drawings
- Makes: real analogue texture inside a digital piece.
- Flame: sine wave drawn and shifted up per frame as a guide (loops in 7 frames), flame drawn around the wave as its spine with the base still and the tip following (same volume every frame), 14 frames on twos, printed, edges burned with a lighter, photographed on white and yellow card, aligned in AE with rotation and scale; the inverted version (white on black) hides ash specks as film damage. Free: Krita animation, Blender Grease Pencil with onion skin, Fusion image-sequence loader with Invert and Curves.
- Traced loop: build a 12-frame loop, print a pale-grey plan with registration marks and a Timecode counter, render a PNG sequence, trace each frame on a light pad (15 to 20 minutes a frame), scan, set each anchor to the registration mark, Curves and a mask around smudges. Social grid: 12 offset copies of the comp.
- Principle: use the computer for plan (timing, geometry), the hand for surface; the wave is a template for secondary motion (hair, smoke, fire).
- Check: verified [wave, flame-over-wave, 14-scan import and inverted result frames; Curves and mask on a scan]; process steps heard. About 3 to 6 hours of work each.

## 4. Print looks

### Halftone from lens blur
- Makes: dots that grow where the picture is dark, live and animated, with no plugin.
- AE: (1) precomp the animation "Animation Base"; (2) white solid at the bottom; (3) black solid "Dots" with CC Ball Action (Grid Spacing 4, Ball Size 12; Spacing 6 and Size 24 for bigger dots); (4) adjustment layer above with Camera Lens Blur: Blur Map Layer = Animation Base, Effects and Masks, Channel Luminance, tick Invert Blur Map, Blur Radius 5 to 6, Iris Hexagon; (5) Levels on it, pull the black arrow far right so dots stay solid; (6) on Animation Base Curves darkening shadows and Gaussian Blur 8 so lines between dots soften; (7) `wiggle(12,3)` on Dots, Posterize Time 12 on the top layer; (8) for pure whites, duplicate Animation Base above Dots, remove effects, Levels plus grayscale Hue/Saturation, Screen; (9) paper texture loop for newsprint. CC Ball Action is a bundled Cycore effect (Simulation).
- Principle: halftone is blur size controlled by luminance, then clipped to a hard threshold, so dot size becomes tone.
- Free: Blender compositor Voronoi or dot texture, Math Greater Than against blurred luminance, or Pixelate plus Color Ramp; Fusion Dirt/Grid pattern plus Blur with matte (untested); canvas loop drawing circles with radius from sampled luminance; SVG filter with `feColorMatrix` plus a dot-pattern mask; Photoshop Filter > Pixelate > Color Halftone.
- Pitfall: lines fall between dots; blur the base 5 to 8 px. Proved 2026-11-07 (canvas, 960x540): 8 px grid, radius `0.72*8*(1-luminance)^0.8` from the 6 px blurred base, dot origin jittered by a hash stepped per frame (the `wiggle(12,3)`), gave Ben's look: solid in shadows, small dots in lights (his Levels crush lights harder).
- Check: verified [CC Ball Action, Camera Lens Blur, Invert Blur Map, Curves and Gaussian Blur 8 frames].

### CMYK colour halftone with overprint
- Makes: three-ink overprint with a real dot screen on every frame.
- AE: 1080 by 1080, 24 fps, 2 s; three circles cyan, magenta, yellow on Multiply (overlaps make blue, red, green, black); parent all to a "Rotation Null" turning 0 to 360 over the loop; adjustment layer Radial Blur Type Spin, Center 540,540, Amount keyed 10 to 60 and back (F9), duplicated as Zoom. Render a PNG sequence. Photoshop: record an action "CMYK halftone 01" with Filter > Pixelate > Color Halftone (Max Radius 4 to 12; 6 chosen; Screen Angles seen 105, 75, 90, 45), Save As, Close; File > Automate > Batch with Override Action "Save As" Commands (under a second per frame). Back in AE: import as PNG sequence, rough paper on Multiply, distress paper (Light_Texture with Curves lifting the blacks) on Screen, `wiggle(6,15)`, Posterize Time 6 (12 if harsh).
- Principle: each ink plate prints a dot grid at its own angle; Multiply gives overprint; the screen must be applied per frame or the dots slide.
- Free: web canvas, split C, M, Y, rotate the sampling grid per channel angle (textbook 15, 75, 0, 45), circle radius from channel value, composite with `multiply` (route confident, code ours, untested); CSS `mix-blend-mode: multiply` for overprint; Blender has no Color Halftone, build with rotated Wave or Checker textures per channel (untested); ImageMagick ordered dither `-ordered-dither h6x6a` (ImageMagick only; ffmpeg paletteuse has no halftone pattern; untested for CMYK angles).
- Pitfall: the batch needs Photoshop (paid).
- Check: verified [Radial Blur values, Color Halftone dialog and angles, Batch dialog, `wiggle(6,15)`, Posterize 6].

### Misregistered print (plates split)
- Makes: black outlines and colour fills that jitter apart, like a cheap print.
- AE (A, luma-matte split): duplicate the main comp "Main - Matte", Hue/Saturation Master Saturation -100 and a steep Curves (raised black point) to make black and white; set the original's Track Matte to Luma Matte (colour only); duplicate both again and use Luma Inverted Matte for the outlines on their own layer. Parent the fill's matte to the fill and nudge its Position every 2 frames with arrow keys, then copy keys to fill the comp; keep Light_Texture on Screen and Multiply 40% above, Displace and 12 FPS adjustment layers on top.
- AE (B, Extract split): on the finished animation add Extract (Channel Luminance, Black Point 57, White Point 255, softness 0, Invert off) to leave colours only, Ctrl+D, reverse the histogram for the line art, offset Position of either, add a looping texture.
- Principle: print plates are separate inks; shifting one a pixel or two gives the effect. Dark halo leftover is part of the look.
- Free: Blender threshold the render into a mask, multiply to split lines and fills, offset with Translate and a stepped driver; Fusion Luma Keyer (inverted for the copy) plus Transform (untested); web SVG `feColorMatrix` threshold then `feOffset` with `steps()`.
- Pitfall: keep the offset small or it looks wacky.
- Check: verified [Master Saturation -100, steep Curves, Luma and L.Inv layers with position keys; Extract values on the pineapple comp].

### Photocopy newsprint and collage borders
- Makes: high-contrast black and white cutouts with nested flat frames.
- AE: on the precomp, Hue/Saturation Master Saturation -100, then Curves RGB with an S-curve (darker low midtones, brighter highs; the exact bend heard). Borders: double-click the Rectangle tool for a comp-size shape, Fill None, Stroke Solid, width about 250 px (dark) below the cutout and about 100 px (lavender) above it, colours eyedropped from the icon.
- Principle: desaturate then S-curve for punch on the precomp so one effect covers all frames; nested flat frames in palette colours read as printed collage.
- Free: Fusion Color Corrector Saturation 0 plus Color Curves; Blender Hue Saturation Value plus RGB Curves; CSS `filter: grayscale(1) contrast(1.4)`, `border` or `outline` layers.
- Check: verified [Master Saturation -100 frame, Border 1 and Border 2 layers, final lavender and dark blue frames]; widths heard.

### Engraving (banknote) look
- Makes: footage rendered as five bands of progressively thicker wavy hatch lines.
- AE: footage precomp: Tint (grayscale), Curves for contrast, Posterize 5, precomp. Lines: Pen vertical line taller than the comp, 1 px black stroke, add Zig Zag (Size 5, Ridges per segment 30, Points Smooth) then Repeater (about 439 copies, Offset negative to fill left, Transform Position X 10 for tight lines). Make 4 copies with strokes 1, 2, 5, 7. Put footage over each line layer with Extract (Luminance; Black Point 0, White Point 111 for the thinnest band, final band White Point 32 and White Softness 30) and set the line layer's Track Matte to Alpha Matte. Rotate lines 2 and 3 by 45 degrees, line 4 by -45 (cross-hatch). Fix hard islands: turn Posterize off, Gaussian Blur 2 and Levels (move black and white points together) so grays taper to points; break the taper into dashes with Fractal Noise (Scale 10, Contrast 100, Overlay, opacity 50%) inside the footage comp and `time*4` on the seed. Money colour: Tint black to dark green, white to paper green.
- Principle: luminance bands choose which line weight shows; crushed contrast turns gray fades into tapered strokes; noise makes dashes.
- Free: web canvas is the surest route (per-pixel luminance, 5 bands, sine-displaced parallel hatch lines at 0, 45, 90, -45 degrees, thicker for darker); Blender Color Ramp (Constant) to separate bands, Mix Multiply with rotated Wave texture (Bands type, distortion); Fusion per-band Threshold into Merge with line patterns (untested); SVG `feComponentTransfer` discrete for posterize.
- Pitfall: needs a high-contrast source; heavy to render; moire in zoomed-out preview. The source project is paid.
- Check: verified [Zig Zag and Repeater, Extract values at 111 and 32 with softness 30, Fractal Noise Overlay frame].

## 5. Dither

### Ordered dither (Bayer plus Threshold)
- Makes: a retro 1-bit or few-colour dithered look over footage, no plugin.
- AE: footage at the bottom; above it a 4K Bayer 8x8 pattern image (2x2, 4x4, a horizontal-line pattern and a blue-noise image work too) on Overlay; new adjustment layer "Effects" above with Threshold (Level 128 default; animate Level for a pulse). Noise above Threshold gives random dither first. For more gray steps, duplicate the pattern at 50 to 100% opacity.
- Principle: ordered dither compares every pixel to a fixed repeating threshold map; Overlay of a Bayer tile does that before Threshold crushes to 1 bit. Floyd-Steinberg and other error-diffusion types need code or a plugin.
- Free: Blender compositor Image (Bayer, tiled with Mapping) into Mix Overlay then Math Greater Than 0.5 or Color Ramp constant; Fusion Tile of the Bayer image, Merge Overlay, Threshold via Color Corrector (untested); web canvas or WebGL fragment shader comparing luminance to a Bayer matrix (`floor(c*levels+bayer)/levels`); Remotion canvas.
- Pitfall: dither steals the show, so plan it from the start.
- Check: verified [pattern PNGs in the project panel, final Threshold, Tint, Posterize stack]; Overlay and Threshold steps heard.

### Dither at any scale, colour dither, distorted dither
- Makes: big chunky dither pixels that survive compression; two-colour or palette dither; glitchy dither.
- AE (scale): precompose the pattern "Dither Pattern". On the Effects layer add Mosaic with expressions `thisComp.width/effect("Dither Scale")("Slider")` (and `thisComp.height/...`), add Slider Control "Dither Scale" (never 0; integers only; wrap in `Math.round()`), and on the pattern layer set Scale to `transform.scale*effect("Dither Scale")("Slider")` pickwhipped to the slider. Tick Sharp Colors on Mosaic; set the pattern layer's quality to Draft; render with Current Settings (not Best Settings) so the pattern is not re-smoothed.
- AE (colour): after Threshold add Tint (Map White To a colour, Amount below 100% to soften, Swap Colors to invert). For palette dither delete Threshold and Tint and use Posterize (2 per channel gives 8 colours). Frame stack: Mosaic (Sharp Colors), Dither Scale slider 2, Threshold 176, Tint black to green, Posterize 7. Curves on the footage first for contrast.
- AE (distorted): put Wave Warp (low speed and height), Turbulent Displace, CC Lens or Ripple on the pattern layer, not the picture; Glow on top only subtle (dial in then halve).
- Principle: the pattern's pixels must equal the comp's pixels (shrink the comp by N with Mosaic, scale the pattern by N).
- Free: Blender Scale node with Nearest interpolation at 1/N plus Mapping scale; web render to a small canvas (width/N) with `image-rendering: pixelated` then upscale; SVG `feDisplacementMap` on the pattern.
- Pitfall: very slight misalignment from the Bayer file at high scale. Plugin alternatives: Retro Dither (about 50 USD) and Pix Dither (about 20 USD), with Floyd-Steinberg and fixed palettes such as Game Boy (paid).
- Check: verified [Mosaic `thisComp.width`, Dither Scale slider 20 and `transform.scale`, Mosaic 960 by 540 with Sharp Colors, final effects panel]; distorted dither heard.
