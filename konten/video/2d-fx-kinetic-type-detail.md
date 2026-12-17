# 2D FX detail: kinetic type and text animators

Full recipes for §6 of the main `2d-fx-type-and-compositing.md` reference (creator-generalist), which defines `verified`/`heard`/`untested`. Open before animating type.

## 6. Kinetic type and text animators

### Entrance: position, opacity, colour and blur
- Makes: the title entrance that fits most client work.
- AE: Position a small offset up or down, Opacity 0 to 100, both with F9 and a steep Graph Editor curve. Fill effect keyed red to white, a little shorter than the animation. Gaussian Blur 20 to 0. A barely visible red flash adds a premium moment unnoticed.
- Free: Fusion Text+ with an animated Color Corrector and Blur; CSS `filter: blur()` plus colour transitions; Remotion `interpolate`.
- Check: heard (colour and blur values); position graph seen.

### Text coming out of a line
- AE: white 2 px line with Trim Paths; draw outward from the middle: Start 0, End 100 at the end; both 50 at the start. Rectangle "Matte" above the text, bottom aligned to the line, text TrkMat Alpha Matte; nudge the matte down 1 px to close the gap; for the line below duplicate text and matte with Alpha Inverted. Start the text once enough line is drawn.
- Principle: the mask stays at the rest position while the text moves behind it.
- Free: CSS `clip-path: inset(...)` or an overflow-hidden wrapper plus transform; SVG `stroke-dashoffset` for the line.
- Check: verified [line, Matte, TrkMat column].

### Animated tracking (letter spacing grows)
- AE: Character panel Tracking 600; Text > Animate > Tracking, Tracking Amount 0 at start to 30 to 40 about five seconds later (stacks on the panel value); opacity fades in over a second. Franklin Gothic at 120 px in a crime title. Wide spacing that keeps widening reads as serious and slow; keep the delta small.
- Free: CSS `letter-spacing` keyframes; Remotion `interpolate` on `letterSpacing`; Fusion Text+ spacing keys; Blender Text has no per-frame tracking (use per-letter objects or Geometry Nodes, untested).
- Check: verified [Tracking 600, animator keys, Franklin Gothic].

### Thin outline with a rising translucent fill
- AE: stroke-only type 2 pt (1 to 4); duplicate with white fill at about 35%; rectangle mask on the lower half, Mask Feather about 400 (384 in frame), Mask Path keyed so the gradient rises.
- Free: CSS `-webkit-text-stroke` plus `mask-image: linear-gradient(...)`; Fusion soft Polygon mask.
- Pitfall: thick strokes distort glyph corners.
- Check: verified [Mask feather 384].

### Linked text (Source Text pickwhip)
- AE: on the lower layer, Text > Source Text, Alt-click the stopwatch and pickwhip to the top layer's Source Text (`text.sourceText`). Create Shapes from Text (right-click) for editable letter shapes; the Decompose Text script splits by word or character.
- Free: Fusion Text+ StyledText connect; a single variable in code. Blender text drivers are limited (untested).
- Check: verified [expression text]; the shape and script tips heard.

### Random-letter fade with a Range Selector animator
- AE: Text > Animate > Opacity 0%; Range Selector Start 100% to 0% over about 10 frames (frame shows Start 60%); Advanced > Randomize Order On; F9 on the end key; copy the animator to the second word and change Random Seed. Tracking 500, Roboto Medium; parent both words to the centre symbol and key Scale 100 to 104.
- Principle: the selector range says which letters are affected; animating it staggers the entrance.
- Free: per-letter spans with a seeded random delay in Remotion; Fusion Follower; Blender Geometry Nodes with a random per-instance threshold.
- Check: verified [Animator 1, Range Selector, Tracking 500].

### Natural typewriter (burst timing)
- AE: Effects & Presets > Animation Presets > Text > Animate In > Typewriter; drag the Range Selector Start keys; add keys with small positive and negative jumps for bursts and pauses; word by word: key Start at each word boundary, select, Toggle Hold Keyframe. Out from centre: key text Position, the left edge at screen centre at the start, F9 on both.
- Principle: humans type irregularly; irregular key timing is the trick.
- Free: Remotion `text.slice(0, n)` with `n` from an array of frame offsets; CSS `steps()` (uniform, use JS for bursts); Blender Text `body` driver.
- Check: verified [keys only, not exact percentages].

### Write-on text with the Stroke effect and masks
- AE: Effect > Generate > Stroke on the type layer; each pen stroke is its own mask (7 for the sample; Brush Size 2, Hardness 79%, Spacing 15%); Path = All Masks with Stroke Sequentially on; raise Brush Size until it covers the glyphs (about 12); key End 0 to 100 with Easy Ease; Paint Style = Reveal Original Image, so the stroke is the matte. Fix a stroke spoiling the next line by adding a point to the mask and bending it away. Works best with even-weight brush fonts.
- Principle: a thick invisible stroke follows the pen path and reveals the hidden artwork.
- Free: SVG `<mask>` with a thick path and `stroke-dashoffset` (the reliable route); Blender Grease Pencil Build modifier or Geometry Nodes Trim Curve; Fusion Paint stroke animation (untested).
- Pitfall: crossing strokes leak a spoiler without an extra matte.
- Check: verified [mask list and Stroke values].

### Rough, boiling type (Roughen Edges)
- AE: Effect > Stylize > Roughen Edges: Edge Type Roughen, Border 8 down to 4, Edge Sharpness 1, Fractal Influence 1, Scale 100, Complexity 2; Alt-click Evolution Options > Random Seed, `time*4` (new seed every 6th frame at 24 fps); a second instance Border 2, Scale 20 for fine noise. A scan above with the type's matte set to Luma Inverted cuts the texture out of the letters. Slow on large type.
- Free: SVG `feTurbulence` plus `feDisplacementMap` on text with a stepped `seed`; Blender Displace with a Noise whose W steps every few frames; Fusion Fast Noise > Displace plus Erode/Dilate.
- Check: verified [Border 4, Sharpness, Fractal Influence, Scale, Complexity].

### Per-letter bounce, TextEvo and quick tools
- AE: Illustrator letters on separate layers, anchors dragged to the baseline; Position (Separate Dimensions, Y only) with three keys: rest at about 1 s, an earlier key at the same value, start below by the letter height; Graph Editor value curve so the letter overshoots; copy keys to all letters, drag layers 2 frames apart left and right alternating; the i-dot later, higher, with Rotation 90. A colour flash by Fill keyed dark to light green to dark. TextEvo (aescripts) gives one-click per line, word or letter position and opacity in/out; all your text animations start to look alike. Type Array applies delays or markers to characters.
- Free: Remotion spans with `animation-delay: calc(var(--i) * 83ms)` at 24 fps; Fusion Text+ Follower (delay 2 frames); Blender Geometry Nodes Instance on Points per character with an index time offset.
- Check: heard (timeline not on a frame); plug-in docked panels verified.

### Loki font shuffle (luminance as a time index)
- Makes: a title that cycles random typefaces and settles, editable by changing the master letters.
- AE: comp 1920x1080, 24 fps, 20 s. Solid "noise": Fractal Noise Contrast 300, Random Seed `time*3`, then Mosaic Horizontal Blocks 8, Vertical Blocks 1, Sharp Colors on (8 columns flickering black and white). Six master type boxes (guide layers; type M while sizing), copies linked by pickwhip to Source Text. Ten 2 s sections, each a different font, size and vertical position; type LOKI in the middle four columns. Pre-comp "Text 02 Random" under the noise; Time Displacement with the noise as the layer, Max Displacement Time 20 s, so white columns jump 20 s ahead and black 20 s back. Posterize Time 3 fps on both layers (new font every 8 frames); Tint maps black to 50% grey; second noise `time*3+value` lets you drag the seed. Settle: noise Brightness 0 at 8 s to about 150 at 12 s. Jitter: duplicate noise as "Noise Fade", Displacement Map 3 px.
- Principle: luminance as a time index turns one comp of ten fonts into controlled randomness.
- Free: Remotion: seed a PRNG with `Math.floor(frame/8)` and the column index, pick from a font array, settle by raising the probability of the final font to 1. Blender via a handler (untested). Fusion has no direct Time Displacement (untested).
- Pitfall: fonts from Adobe Fonts are missing when a free project file opens; repeats are real dice rolls, add fonts rather than hand-edit.
- Check: verified [Time Displacement panel, noise layer]; other values heard.

### Loki glow, texture-in-glow and shake stack
- AE: Glow x3 (frame: Threshold 60%, Radius 100, Intensity 1.0, Composite Original Behind, Add; radii 100 and 200 at Intensity 0.1); painted-paper scan with Curves, Track Matte Alpha of the text, Screen; text Scale 150% with zoom on a null parent (85 to 100%); adjustment layer: CC Toner, Noise 25 above it, Gaussian Blur 4, Transform with `wiggle(6,1)` and Scale 101%; top paper texture with `posterizeTime(3);` and `wiggle(3,1000)` on Position, Screen, Curves.
- Principle: stack soft lights of different radii, clip a texture to the light with a matte, step the texture's motion at the type's rate.
- Free: stacked CSS `text-shadow` or `filter: drop-shadow` at three radii, texture with `mix-blend-mode: screen`, stepped transforms with `steps()` or Remotion `Math.floor(frame/8)`. Blender: three Glare (Fog Glow) nodes at different sizes. Fusion: Soften Glow duplicated (untested).
- Check: verified [glow stack, layer stack, texture position expression]; wiggle(6,1) and toner colours heard.

### Paint-brush reveal through a text stencil
- AE: in Photoshop draw a brush stroke on a transparent doc in many duplicated steps (tiny at the start, larger in the middle, smaller at the end); in AE import as a composition (Retain Layer Sizes), Alt+] trims each to one frame, Keyframe Assistant > Sequence Layers (Overlap off), Trim Comp to Work Area, Crop Comp to Region of Interest. In the type comp: stroke comp, Time > Freeze on Last Frame; text above it at Stencil Alpha. Rotate, scale and move the anchor to the stroke start per letter stroke (frames show Rotation 7, 2, 92, 88), offset in time; a 14% opacity copy of the word as a guide. Curves: Puppet Pin with 3 pins, or draw the curve in Photoshop. Second coat: duplicated strokes above the text, offset about 2 frames, un-stencilled with soft masks so extra texture pokes outside.
- Principle: one reusable animated brush plus a stencil replaces tracing every letter.
- Free: SVG `<mask>` with animated `stroke-dashoffset` paths; canvas strokes drawn in segments and clipped by text; Blender Grease Pencil Build modifier clipped by a text mask (untested); Fusion Paint stroke wipe (untested).
- Pitfall: long strokes poke outside letters; wide strokes over-warp with the pin tool.
- Check: verified [Sequence Layers dialog with 13 layers, rotations].

### Text over busy footage: six fixes
- AE, in order: (1) Drop Shadow with high Softness and raised Opacity; (2) black solid below the text at 20%; (3) the same solid with an ellipse mask feathered (F); (4) Gaussian Blur adjustment layer under the text, Blurriness 40, Repeat Edge Pixels on, rectangle mask for a frosted panel (black solid at 61% above); (5) a white-stroke rectangle round the blur so it looks designed; (6) Tint with a dark and a light colour eyedropped from the footage, Amount reduced.
- Principle: separate by luminance and soften edges so the fix does not read as a fix.
- Free: CSS `backdrop-filter: blur(20px)` on the label box plus `box-shadow`; Fusion Blur with a Rectangle mask under Text+; Blender Blur with a Box mask.
- Check: verified [Blurriness 40, solid at 61%].

### Title kit look (navy gradient, gold type)
- Look (by eye, not sampled): dark navy gradient background (blue left to near black right), heavy gold geometric sans in caps, white bullets; full-screen title is a simple move up; half-screen puts bullets right; "Coming Up" card is centred gold text. Few, short bullets; blur the background if legibility needs it. A wide-tracked serif title card (white caps on dark green with a coral frame, three sizes) is a further reference.
- Free: CSS `linear-gradient(90deg,#33406b,#222)`, gold `#E5B04D` (approximate), spring `translateY`.
- Check: verified [frames]; colours estimated.
