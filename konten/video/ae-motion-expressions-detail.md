# After Effects expressions — seen values, check labels, effect rows

Detail for `after-effects-motion-design.md`. Open when you need the exact values the tutorials used, or
whether a value was read from a frame (`verified [frame]`) or only heard in narration (`heard`).
The expressions and free-tool routes are in the main file; this file keeps the evidence and the
less-common effect-map rows.

## Seen values

- `time*N`: `time*400` on Fractal Noise Evolution (400 default, 600 or 800 faster, 200 or 100 slower),
  `time*700` pool reflection, `time*200` gradients, `time*500` glitch map, `time*250`, `time*200` and
  `time*100` on Turbulent Displace Evolution, `time*50` on Venetian Blinds Direction and on Rotation
  (50 degrees per second).
- Boil: `time*4` Roughen Edges Random Seed, `time*3` Fractal Noise seed, `posterizeTime(6);` then
  `time*1500` on Turbulent Displace Evolution, `posterizeTime(3);` then `wiggle(3,1000)` on a texture
  position. `time*4` adds 4 per second, not "a new seed every four frames" (corrected in the source).
  For a line, `time*1500` gave a new line each frame while 500 looked smooth.
- `wiggle`: `wiggle(12,3)` null shake for a whole scene (parent all layers to a null, scale it 101% to
  hide edges), `wiggle(12,1)`, `wiggle(6,2)` and `wiggle(6,1.5)` on a Transform effect's Position for
  film or VHS jitter, `wiggle(6,15)` halftone sequence, `wiggle(8,50)` on opacity (base 50, ranges
  0 to 100) flicker between a dark and a bright duplicate, `wiggle(1,50)` rotation, `wiggle(0.5,...)`
  gentle sway.
- Counter-scale burst: null Scale 84%, a "Galaxy" layer at scale 50% in the same build.
- Stroke width: stroke 3 px with Scale keyed in the demo comp; expression text from Adam Plouff's
  public document, not read from a frame.
- Sliders: Source Text linked to a slider showed `0.75630` before `Math.round` was wrapped around it.
- Ratio link: Mosaic Horizontal Blocks 10 × 0.56 = 5.6, displayed as 6.
- Exponential zoom: two Scale keys over a 5 s work area; Master Scale null at 234% with baked keys.
- Posterize: Posterize Time effect on an adjustment layer on top of the comp; exact semicolon lines
  came from transcripts.

## Check labels

- `time*N`: verified [nutm 02:03 `time*400`; Drwv 00:50 `time*50`; 4:10 `time*100` shown red because
  expression-driven; 3 and 8 frames for `time*200`, `time*500`].
- Boil: verified [Roughen seed 3:03 `time*4`; 3:42 posterize Turbulent; 17:55 texture position];
  `time*4` heard elsewhere.
- `wiggle`: verified [`wiggle(8,50)` 10:30; `wiggle(6,15)` 7:30; `wiggle(6,2)` 10:04; `wiggle(6,1)`
  16:30]; `wiggle(12,3)` heard.
- `loopOut`: verified [gBBry 07:45 `loopOut("cycle")`; t_1s5 11:13 Time Remap; Street Art 03:00].
- Posterize Time: verified [frame 06:20 Posterize Time effect and comp, 13:00 adjustment layer on top].
- Pick whip / links: verified [Pmmv 1:00 `*-1`; atVK 06:49; 9Sa1 6:40; JiYw 875 s `effect("Fill")(3)`];
  `+value` heard.
- Counter-scale: verified [-warf 03:10 expression text; 02:57 null Scale 84%, Galaxy scale 50%;
  rsW4 01:45 comp 02].
- Stroke width: verified [rsW4 00:40 comp 01, stroke 3 px, Scale keyed]; text from the document.
- Sliders: verified [rsW4 11:00 `effect("Slider Control")("Slider")`; 08:50 `comp()` autocomplete].
- Ratio link: verified [N17 5:38 and 5:41].
- Path link: verified [4:50 and 12:02, 16:30].
- Exponential scale: verified [2:05 two keys, 5 s work area; 3:10 Master Scale null at 234% with
  baked keys].
- `valueAtTime`, `linear`, `ease`, `+value`: not typed on screen in the notes. From Adobe's expression
  reference, https://helpx.adobe.com/after-effects/using/expression-language-reference.html — untested
  here, listed so the cheat sheet is complete.

## AE effect map — less common rows

The main file keeps the recurring rows; these complete the map. Fusion node names are from the
Resolve 18 to 20 node list. All routes are untested unless the last column names a reference file
that already walks through it.

| AE effect | Fusion node | Blender node (compositor or shader) | Web / SVG / CSS | Steps in |
| --- | --- | --- | --- | --- |
| Mosaic | Pixelate | Pixelate | `image-rendering: pixelated`, canvas downscale | untested |
| Venetian Blinds | Rectangle masks repeated (Replicate), or Wipe | Mix with stripe gradient (Gradient Texture, Color Ramp) | `repeating-linear-gradient()` mask | untested |
| Corner Pin, CC Power Pin | Corner Positioner | Corner Pin | `transform: perspective() rotateX()`, `matrix3d()` | `fusion-effects.md` |
| Twirl, Ripple, Wave Warp | Vortex, Ripple (untested) | Displace with gradient or Wave Texture | `feDisplacementMap` | untested |
| Extract (keying by luma) | Luma Keyer, Bitmap | Luminance Key | `mix-blend-mode`, canvas | untested |
| CC Radial Fast Blur | Directional Blur (radial) | Blur + Translate (zoom), Vector Blur | `filter: blur()` + scale, canvas | untested |
| Color Halftone | Custom Tool dot expression | Pixelate + threshold on rotated pattern | radial-gradient pattern, canvas | `fusion-effects.md` |
| CC Sphere | Shape3D sphere with image texture | UV sphere with image texture | three.js sphere | untested |
| Echo, Time Blend | Echo fuse, Time Speed | frame blend through Time offset | canvas accumulation | `fusion-effects.md` |
| Dissolve blend (crisp grain) | Merge Dissolve, mask | Mix with a mask | canvas random threshold | untested |
| Blur + sharpen trick | Blur then Sharpen / Unsharp Mask | Blur then Filter (Sharpen) | `filter: blur() contrast()` | untested |
