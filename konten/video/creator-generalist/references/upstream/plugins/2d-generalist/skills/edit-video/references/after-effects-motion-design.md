<!-- skill-navigation:start -->
## Reading map

- [Quick map: AE expression to free tool](#quick-map-ae-expression-to-free-tool)
- [Expressions](#expressions)
- [AE effect to free-tool map](#ae-effect-to-free-tool-map)
- [Workflow and hotkeys](#workflow-and-hotkeys)
- [Tips and tricks](#tips-and-tricks)
- [Render and output settings](#render-and-output-settings)
- [Plugins, presets and resources](#plugins-presets-and-resources)
- [Detail Files](#detail-files)
<!-- skill-navigation:end -->

# After Effects motion design: expressions, effect map, workflow, resources

AE motion-design tutorial tricks merged into one reference, each with its free-tool route: Fusion
(Resolve), Blender (drivers, F-curve modifiers, compositor), web code (JS, SVG, CSS, canvas,
Remotion). "Untested" routes were not run on this machine — run one and look at frames first. Look
and story belong to `2d-generalist`; recipes are in `premiere-and-after-effects.md`,
`fusion-effects.md`, `paid-to-free.md`. Seen values and check labels (`verified [frame]` = read from
a frame, `heard` = narration only) are in the expressions detail file.

AE's JavaScript expression engine is default since CC 2019 (Legacy ExtendScript optional; `time`,
`wiggle`, `loopOut`, `posterizeTime` unchanged). The Properties panel (AE 2022+, widened since) does
not change the steps below. Menu names drift, check them. Time units: AE `time` = seconds; Fusion
`time`, Blender driver `frame` and Remotion `frame` = frame number (seconds = `frame / fps`).

## Quick map: AE expression to free tool

| AE expression | Fusion | Blender | JavaScript / Remotion |
| --- | --- | --- | --- |
| `time*N` | `time/fps*N` in an expression field (untested) | driver `frame/24*N` | `frame / fps * N` |
| `wiggle(f, a)` | Shake modifier (Modify With > Shake) | F-curve Noise modifier (Scale = 1/f frames, Strength = a) | `a * noise1D(seed, floor(t*f))` |
| `loopOut("cycle")` | Spline Editor loop (Set Loop, untested) | F-curve Cycles modifier | `t % duration` |
| `loopOut("pingpong")` | Spline Editor ping-pong (untested) | Cycles modifier plus mirror keys | `abs(((t % (2*d)) - d))` |
| `posterizeTime(12)` | `floor(time/2)*2` on the driving value (24 fps comp, untested) | Stepped Interpolation F-curve modifier | `Math.floor(frame / (fps/12)) * (fps/12)` |
| `thisComp.layer("A").transform.rotation*-1` | right-click > Connect To, then `=-Transform1.Angle` (untested) | driver with variable = other object rotation, expression `-var` | `-parentRotation` |
| `valueAtTime(time-0.2)` | Time Offset (spline editor) or expression on a Transform (untested) | F-curve Time Offset (NLA strip offset) or driver on `frame-5` | `fn(frame - 5)` |
| `linear(t, a, b, v1, v2)` | none, use `iif` and a ramp (untested) | driver `max(0,min(1,(frame-a)/(b-a)))*(v2-v1)+v1` | `interpolate(frame, [a,b], [v1,v2], {extrapolateLeft:'clamp', extrapolateRight:'clamp'})` |
| `ease(t, a, b, v1, v2)` | Anim Curves modifier with Curve Easing (see `shakes-and-camera.md`) | F-curve Bezier handles | `interpolate(..., {easing: Easing.inOut(Easing.ease)})` |
| `comp("A").layer("B").text.sourceText` | `=Text1.StyledText` link (untested) | no direct body driver, use a frame-change handler (untested) | pass a prop |
| `effect("Slider")("Slider")` | published control or Custom Tool number | custom property with a driver | a prop or variable |
| `Math.round(slider)` | `=floor(x+0.5)` (untested) | driver `round(var)` | `Math.round(value)` |
| `content("Shape 1").content("Path 1").path` | Polyline path link with Connect To | shape key or driver (no path link) | share one `d` string |
| `s = value[i]*100/ps[i]` (counter-scale) | animate child position only | driver `1/parent.scale.x` | position = origin + dir*radius, scale separate |
| `exp(rate*t)` zoom | expression `exp(k*time/fps)` (untested) | driver `exp(k*frame/24)` | `Math.exp(rate * seconds)` |

## Expressions

Enter with Alt/Option-click on a property's stopwatch (`E E` reveals expressions). Copy with Property
Links (Ctrl+Alt+C) and Copy Expression Only (right-click the property) carry expressions to other
layers. Maths typed into a number field (`360/12`, `+400`) is evaluated. Append `+ value` to keep a
property's own keyframes under an expression. Free-tool formulas are in the quick map above.

**`time*N` — constant-speed driver.** Steady motion without keyframes: evolving noise, spinning,
scrolling. `time` is comp seconds, so the value grows by N per second (`time*400` Fractal Noise
Evolution; `time*50` Rotation = 50°/s). Too fast looks jittery, tune N. Fusion `=time/24*N` on Fast
Noise Seethe (comp rate for 24, untested); Blender `frame/24*N` on Noise Texture W or a Generator
ramp; web `frame/fps*N`, a CSS variable per frame, or `feTurbulence` seed / noise z of `t*speed`. For a looping render make `N*duration` a multiple
of the noise period.

**Boil.** Hand-drawn redraw of rough edges, grain or engraving lines: `time*4` on Random Seed
(Roughen Edges, Fractal Noise, Turbulent Displace) adds 4 per second — not "a new seed every four
frames". Step it with `posterizeTime(6);` then `time*100`; go fast enough that frames are unrelated
(`time*1500` new line each frame, 500 smooth). Noise changes on twos/sixes while the shape stays.
Fusion `=floor(time/4)` on Seed (notes also use `time/30`); Blender `floor(frame/4)` on Noise W/Seed
or Stepped Interpolation; web `random('seed-'+Math.floor(frame/4))`. Grain above the matte so the
shape, not the matte, is roughened; different seeds on duplicates.

**`wiggle(freq, amp)`.** Random offsets: camera shake, film jitter, flicker, misregistration. Freq =
changes/second, amp = property units (`wiggle(12,3)` on a null parenting the scene, scaled 101% to
hide edges; `wiggle(8,50)` opacity base 50 ranges 0–100). Fusion Modify With > Shake, symmetric
Min/Max, Smoothness ~1, re-seed for the look (`shakes-and-camera.md`); Blender Noise modifier
(Strength = amp, Scale = frames/change); web `amp*noise1D(seed, floor(frame/fps*freq))` (`@remotion/noise`), CSS `steps()`
flicker. Shake hides track faults but is not a crutch; scale the target slightly to hide edges.

**`loopOut`.** Repeats keyed animation: `loopOut("cycle")`, also `"pingpong"` and `"offset"`; second
argument numKeyframes (0 = all). The Time Remap menu notation `loopOut(type="cycle", numKeyframes=0)`
is not the real call. Time Remap: last key one frame before the loop point. Other layers: work area
starting 1 s in keeps keys before frame 0 reachable and lets the last key match the first; guide the
loop point with Ctrl+R. Loops can drop texture frames — copying a texture to fill the loop is safer.
Fusion spline loop/ping-pong (untested); Blender Cycles, Mirror for ping-pong; web `frame % duration`,
triangle wave for ping-pong.

**`posterizeTime` / 12 fps look.** One property: `posterizeTime(12);` first line, then the expression.
Whole comp: top adjustment layer, Effect > Time > Posterize Time at 12 fps, plus displace to roughen
edges. Default step is comp rate/2 (15 at 30, 12 at 24). Twos cross-faded at 50% with a one-frame
offset soften jitter. Render Queue: Current Settings, not Best, or a pixel-locked dither breaks.
Fusion quantise the driver or frame-hold (`retime-and-speed.md`); Blender Stepped Interpolation
(step 2) or render 12/encode 24; web quantise frame, CSS `steps()`. It is a style choice — ask if the
audience wants it. Stylised finish: gate weave + Posterize 12 + Noise HLS Auto.

**Pick whip and links.** One source drives the rest: `thisComp.layer("Circle").transform.rotation*-1`
keeps Ferris-wheel cages upright; also `thisComp.layer("Bat Light").transform.opacity`,
`effect("Fill")(3)` colour, rain rotation from the first drop. Copy with Property Links shares effects so a client change is one edit. Shift+pickwhip
parents keeping visual position; Alt-click then pick-whip parents just that property. Pre-compose
blocks before duplicating. Fusion Connect To / `=Transform1.Angle*-1` (untested); Blender driver
`-var` on a Transform Channel, or Child Of/rotation constraint; web `-parentRotation`.

**Counter-scale burst** (bursts, radial reveals). Positions scale, objects keep size: each object its own pre-comp, null at comp
centre parenting all, keyframe only null Scale, this on each child's Scale (uniform scale only; own
rotation/position/scale per child for parallax), Copy Expression Only to the rest:

```
s = []; ps = parent.transform.scale.value;
for (i = 0; i < ps.length; i++){ s[i] = value[i]*100/ps[i]; }
s
```

Fusion animate position with a radius multiplier; Blender `1/parent.scale.x` (untested) or Geometry
Nodes separate position/scale; web `origin + dir*radius(t)`, scale independent.

**Stroke width under scale.** `value / length(toComp([0,0]), toComp([0.7071,0.7071])) || 0.001;`
(Adam Plouff) divides by current scale. Cheaper: animate ellipse Size, not Scale. Fusion scale
geometry (SRender stroke is pixels); Blender apply scale + bevel depth; SVG
`vector-effect: non-scaling-stroke`.

**Sliders, counters, text links.** Source Text `effect("Slider Control")("Slider")` shows decimals
(0.75630) — wrap `Math.round`/`Math.floor` (as on the Dither Scale slider); name every slider. Other comp:
`comp("COMP_NAME").layer("LAYER_NAME").text.sourceText`. Fusion Text+ link / Custom Tool numbers
(untested); Blender custom property driver, text body needs a frame-change handler (untested); web a
prop, `Math.round(interpolate(...))`.

**Ratio and path links.** Mosaic Vertical Blocks `effect("Mosaic")("Horizontal Blocks")*9/16` keeps
blocks square at 16:9 (0.5625; tutorials used `*0.56`). Fusion `=Pixelate1.Width*9/16` (untested);
web `rows = columns * 9/16`. Path: `content("Shape 1").content("Path 1").path` mirrors a path (eye
blink); cross-layer via `thisComp.layer("Spade Half - Right").content("Group 1").content("Path
1").path`. Check the
first vertex when a morph misbehaves; timeline search `path` exposes/keys all paths. Fusion Polyline
Connect To (untested); Blender shape keys; web one SVG `d` with a mirror transform.

**Exponential zoom.** Constant-looking zoom multiplies scale by the same factor per frame: two Scale
keys > Keyframe Assistant > Exponential Scale (bakes a key per frame), on a Master Scale null so
repositioning is safe. Fusion `exp(k*time/fps)` (untested); Blender `exp(k*frame/24)`; web
`Math.exp(rate*seconds)` — CSS keyframes cannot.

**Standard, not in the notes** (Adobe expression reference, untested here):
`valueAtTime(time-0.2)` reads a property 0.2 s earlier (trailing layer);
`linear(time,t1,t2,v1,v2)` clamped map, `ease`/`easeIn`/`easeOut` smooth versions. Easing is easier
in the Graph Editor or `interpolate` with an `Easing` curve.

## AE effect to free-tool map

Effects that recur across the notes. Fusion node names are from the Resolve 18 to 20 node list. All
routes are untested unless an existing reference file (last column) already walks through it. Less
common rows (Mosaic, Venetian Blinds, Corner Pin, Twirl/Ripple/Wave Warp, Extract, CC Radial Fast
Blur, Color Halftone, CC Sphere, Echo, Dissolve, blur+sharpen) are in the expressions detail file.

| AE effect | Fusion node | Blender node (compositor or shader) | Web / SVG / CSS | Steps in |
| --- | --- | --- | --- | --- |
| Fractal Noise (Evolution, Random Seed) | Fast Noise (Seethe, Seed) | Noise Texture (W) | `feTurbulence` baseFrequency, seed | `fusion-effects.md` |
| Turbulent Displace | Displace + Fast Noise (+ Create Bump Map) | Displace + Noise Texture | `feDisplacementMap` + `feTurbulence` | `fusion-effects.md` |
| Roughen Edges | Displace on alpha with Fast Noise, or Erode/Dilate | Displace on alpha, Dilate/Erode | `feDisplacementMap` on SourceAlpha | `fusion-effects.md` |
| Posterize Time | no node, quantise the driver | Stepped Interpolation modifier | `steps()`, `Math.floor(frame/k)*k` | this file |
| Transform effect + wiggle (shake, misregistration) | Transform with Shake modifier | Noise F-curve modifier, Translate | noise offsets per frame | `shakes-and-camera.md` |
| Gaussian Blur, Camera Lens Blur | Blur, Defocus | Blur, Defocus | `filter: blur()`, `feGaussianBlur` | `fusion-effects.md` |
| Glow, Deep Glow | Glow (stack three at growing radius) | Glare (Bloom or Fog Glow) | stacked `drop-shadow()`/`blur()` + `mix-blend-mode: screen` | `paid-to-free.md` |
| Curves, Levels, Hue/Saturation | Color Curves, Color Corrector | RGB Curves, Hue Correct, Color Balance | CSS `filter`, `feComponentTransfer` | `color.md` |
| Tint, CC Toner (tritone) | Color Corrector (tint), Color Curves per channel | Color Ramp | `feColorMatrix`, `feComponentTransfer` | `color.md` |
| Set Matte, Track Matte | Merge with mask input, Matte Control | Set Alpha, Alpha Over | `mask-image`, `clip-path` | `fusion-effects.md` |
| Stencil / Silhouette Alpha (blend modes) | Merge Apply Mode Stencil or In/Out | Multiply by alpha, Set Alpha | `mask-composite`, canvas `destination-in`/`-out` | this file |
| Displacement Map | Displace | Displace | `feDisplacementMap` | `fusion-effects.md` |
| Noise HLS Auto, Add Grain, 50% grey Overlay noise | Film Grain, Fast Noise + Overlay | Noise Texture + Overlay mix | noise PNG blend, `feTurbulence` | `paid-to-free.md` |
| Drop Shadow (stacked, growing radius) | Drop Shadow, Blur + Offset | Blur + Translate + Multiply | `drop-shadow()` repeated | `fusion-effects.md` |
| Chromatic aberration, RGB split | Channel Booleans, offset Transform per channel | Lens Distortion (Dispersion), Separate/Combine Color | `feOffset` per channel with `feBlend screen` | `paid-to-free.md` |

## Workflow and hotkeys

Windows keys; use Cmd for Ctrl and Option for Alt on a Mac. Verified only as UI states unless noted,
so check on your build. Lesser-known shortcuts, project hygiene, preferences/fixes and
passes/storyboard detail are in the workflow detail file.

| Key | Does | Free-tool equivalent |
| --- | --- | --- |
| S, R, P, T, M, F, U | Scale, Rotation, Position, Opacity (T), Mask (M), Mask Feather (F), keyframed properties (U); Shift adds more | Blender: I inserts a key on a hovered field; Fusion: Inspector |
| F9 | Easy Ease; then drag the first handle up for a fast start | Blender: T > Bezier; Fusion: Spline Editor |
| J / K | Previous / next keyframe | Blender: Up / Down arrows jump to keyframe |
| Ctrl+D | Duplicate layer (a mask if the mask is selected; effects in Effect Controls) | Blender: Shift+D |
| Ctrl+Shift+D | Split layer at the playhead | Resolve Edit: Ctrl+B |
| Ctrl+Shift+C | Pre-compose | Resolve: Compound Clip; Fusion: group |
| Ctrl+Y / Ctrl+Alt+Y / Ctrl+Alt+Shift+Y | New solid / adjustment layer / null | Fusion: Background / Transform / merge node |
| Alt+[ and Alt+] | Trim layer in / out at the playhead; `[` and `]` move the layer | Resolve: Q and W ripple trim |
| N and B | Set work-area end / start | Resolve: I and O marks |
| `*` on the numpad (Alt+`*` with dialog) | Layer marker | Resolve: M |
| Alt-click stopwatch, E E | Open the expression field, reveal expressions | Fusion: right-click > Expression; Blender: driver editor |
| Ctrl+Alt+click a keyframe or right-click > Toggle Hold Keyframe | Hold key, no fade (opacity, colours) | Blender: Constant interpolation |
| Ctrl+K | Composition Settings | Resolve: Project Settings |
| Ctrl+R | Rulers; drag a guide for an exact loop point | Blender: none |
| Shift+arrow on Vimeo | Step one frame in the browser (YouTube lacks it); VLC E | Blender and Resolve step frames with arrows |

Project hygiene, preferences and passes are in the workflow detail file — in brief: labelled
folders/layers, effects on a top adjustment layer with sources in pre-comps, blocking before detail.

## Tips and tricks

The ones that apply most often; the remaining tips are in the workflow detail file.

- Effects are felt, not seen: subtle chromatic aberration (0.15 in Deep Glow, 1 to 3 px split), never
  "3D glasses". Stillness makes motion land: quiet shots and rest.
- Several glows or blurs at growing radius and falling intensity beat one big one (radii 10, 100, 200
  with 0.1 on the widest; four glows at 1x, 25, 100, 200). Glow: set where it looks right, then halve it.
- Warp and blur on separate adjustment layers so their order can swap; colour corrections before Tint,
  Hue/Saturation above Tint and at the top when saturation must come before displacement.
- Screen/Add turn black transparent (keep gradient centres black); 50% grey is neutral in Overlay, the
  safest base for grain and chrome. 16 bpc plus 1% noise (or 5% on Overlay grey) removes banding.
- Gaussian Blur 99% of the time, Camera Lens Blur only for a blur map or bokeh; Repeat Edge Pixels on
  heavy blurs; never fully clear (leave 1 px of blur in a title). Roughen Edges crops at a straight
  line: add an empty mask. Fractal Noise Complexity 6 to 3 saves render time.
- Match the foreground to the plate, not the other way; never double a shadow; hard black at 80 to 90%
  opacity (or mid-grey) sits better. Hold keyframes for opacity/colours that must not gradient; split
  the layer to avoid a white flash at a swap. Trust the spoken final value over scrub values in frames.

## Render and output settings

- AE: Add to Render Queue (Ctrl+M), Best Settings (Current Settings for pixel-locked dither), Quality
  Best, Resolution Full, comp frame rate, Work Area Only. Editing/archive: ProRes 422 HQ (~200 MB/10 s
  1080p; 99% of exports, with 4444/"High Quality with alpha" for transparency and H.264). Web: Media
  Encoder H.264 (~3 MB vs 35 MB ProRes example; Render Queue listed H.264 Match 5/15/40 Mbps on AE
  2023). Lossless AVI 1.5 GB/10 s: avoid. Make Output Module templates (arrow > Make Template): PNG sequence, ProRes 422 HQ, H.264 70%.
  AE steers to Media Encoder and QuickTime output varies by build (list shown AE 2021–2023): verify.
- Resolve: Deliver ProRes/H.264, alpha 4444/EXR. Blender: FFmpeg video QuickTime/MPEG-4 H.264/ProRes,
  PNG/EXR sequence for alpha. Remotion: `--codec=h264` / `--codec=prores --prores-profile=4444`,
  `--sequence` for PNG.
- FFmpeg: web `ffmpeg -i in.mov -c:v libx264 -crf 18 -pix_fmt yuv420p out.mp4`; ProRes 422 HQ
  `-c:v prores_ks -profile:v 3`; ProRes 4444 `-profile:v 4 -pix_fmt yuva444p10le`.

## Plugins, presets and resources

Full tables in the detail file. Always: nothing from the videos was downloaded or run; an
email/Gumroad project file is a link for the user to open, never an agent download; a paid plugin is
an idea only (free route in the maps above); check licences; prices are as narrated 2019–2023 and may
have changed.

## Detail Files

- `~/workspace/custom-skills/video/ae-motion-expressions-detail.md` — seen values, verified/heard
  check labels, less-common effect-map rows. Open with `muse.read` for a proven starting value.
- `~/workspace/custom-skills/video/ae-motion-workflow-detail.md` — lesser shortcuts, hygiene,
  preferences/"20 Quick Fixes", hardware, passes/storyboard, remaining tips. Open with `muse.read`
  when setting up a project or hunting a shortcut.
- `~/workspace/custom-skills/video/ae-motion-plugins-resources-detail.md` — free/paid tool tables,
  project-file links, free asset sources. Open with `muse.read` when choosing a tool or asset.
