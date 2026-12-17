# 2D FX, Mattes, Transitions, Type and Compositing (After Effects recipes, free-tool routes)

For blur-plus-levels effects (goo, smoke, fire, liquid, rain, lava), loops, kaleidoscopes, mattes, transitions, kinetic type, and graphics into footage. This page is the index and shared rules; full After Effects (AE) recipes — exact values, principle, free route (Fusion, Blender, web/CSS/SVG/canvas, Remotion), pitfall, Check line — are in the detail files at the end. Open the matching one before building; do not build from these summaries.

`verified` = a frame showed the values; `heard` = narration only. Prefer verified, keep heard labelled, and note routes marked "untested" were not run.

## Currency notes

- AE 2022 and later show Transform and layer settings in the Properties panel as well as the timeline; the shortcuts (P, S, R, U, E E) still work. Roto Brush is now version 3 and Content-Aware Fill exists; these entries do not rely on them.
- Camera tracking: the 3D Camera Tracker effect (Effect > Perspective) is also reachable from the Tracker panel as "Track Camera". Same solver.
- CC Toner, CC Plastic, CC Ball Action, CC Particle World, CC Drizzle and CC Rainfall are older built-in plug-ins; they shipped in AE 2023 and were not rechecked later. Each has a free route in its detail entry.
- Mocha AE ships with AE. Fusion's Camera Tracker node is Studio-only in DaVinci Resolve; the free Resolve has the Planar Tracker and Tracker nodes. Blender's Movie Clip Editor is the free camera-solve route.
- Deep Glow, Autofill and similar are third-party plug-ins; treat as ideas, use Glow (built in) stacked at three radii instead.

## Rules that recur across entries

- **Blur, then crunch the alpha.** Blur + Levels on Alpha (triangles to the middle, tiny gap against aliasing) merges shapes into goo; more blur is rounder. Same move smooths the explosion; SVG `feGaussianBlur` + `feColorMatrix` (`0 0 0 20 -9`) is the CSS/SVG goo filter.
- **Match the choppy rhythm everywhere.** Posterize Time 12 at 24 fps (12.5 at 25), adjustment layer under the light texture, over everything else; `loopOut("cycle")` for boil. Keyframed motion next to choppy art looks wrong; Loki at 3 fps is the deliberate exception. Code: `Math.floor(frame/2)`, `frame % period`, CSS `steps()`.
- **One matte drives many layers.** A track matte acts on one layer (pre-compose to stack); Set Matte frees the matte from layer order; Stencil/Silhouette Alpha and Preserve Underlying Transparency act on everything below. One animated matte (liquid level, growth, noise) can drive every dependent layer.
- **Luminance is a control signal.** Alpha = transparency, luma = brightness. Threshold/Extract make two-tone graphics or moving slices; displacement moves pixels by brightness, 50% grey = no move (backgrounds must be exactly 50% grey). CC Toner / 5-stop Color Ramp maps luminance to a palette: grayscale comp, colour on one top layer.
- **Continuously Rasterize** vector/shape layers on both sides of a matte, and Collapse Transformations on a matte pre-comp, or position will not follow and nested art blurs at extreme scale (infinite zoom).
- **Alt-drag** a Project-panel item onto a layer to replace it while keeping its effects — used to swap explosion clouds, tattoo art and any pre-comp contents.
- **Glow is a stack, not one effect:** built-in Glow at three radii, large radius at low intensity (Loki and glitch entries give the numbers), colour effects above the glows or colours go wrong.
- **Offset the duplicates** in time, rotation or seed (plumes, splashes, explosion colours, bounce letters, twinkle); identical copies look cloned.
- **Expensive effects only where needed** (Liquify on a wipe's last two frames, low noise complexity under Camera Lens Blur); prerender heavy static backgrounds.

## 1. Mattes

Detail §1: `2d-fx-mattes-elements-detail.md`.

- **Track mattes (alpha, luma, inverted):** matte layer directly above, TrkMat on the layer below; the matte hides itself. Luma Inverted with a scan/texture cuts texture whites out of type; bleeding-ink footage as Luma Inverted is an ink reveal; Curves on a luma matte reshapes the reveal. Matte layers of a different size stretch — that is what Set Matte fixes.
- **Set Matte:** matte anywhere in the stack, from Source, Masks or Effects & Masks, alpha or luma, invertible, Stretch Matte to Fit unticked when sizes differ. Hidden-copy trick: duplicate and extend a board, hide it, matte a bird against the copy so it can rise out and stick above; a stroke-only copy on top restores the outline.
- **Stencil Alpha / Silhouette Alpha / Preserve Underlying Transparency:** one layer cuts or restricts everything below (Silhouette punches holes in smoke; Stencil Luma cuts the noise dissolve; Preserve paints shading/grain only where layers beneath are opaque, like a clipping mask).
- **Footage or art inside text:** duplicate footage, top copy Alpha-Matted by huge bold type (about 450 px), trimmed at the cut frame; a white solid below because the comp background colour does not render. Poster variant: lines slide in through shape mattes, Scale Y on top and bottom lines.

## 2. Goo, smoke, fire, liquid, lava, rain

Detail §2: `2d-fx-mattes-elements-detail.md`.

- **Goo smoke:** bent plumes rise a pillar, looped 10–18 s of 20 s, pre-comp oversized so blur spares the top edge; Blur 100, alpha Levels 114/119; Silhouette holes (50%→150%, ×4); Vegas stroke duplicate; Posterize 12. SVG proved 2026-11-07 (`stdDeviation` 22, filter box `-50%/-50%/200%/200%`, sRGB).
- **Cartoon explosion:** two-circle cloud duplicated/rotated/corner-anchored; Extract Black Point 92, Turbulent 50/13 `time*200`, fractal break-up (Preserve + Multiply), Blur 10 + alpha Levels; black/orange/yellow are time-remapped copies, inner lagging; Posterize above, not inside, that comp.
- **Fire, splash, hand-drawn smoke:** a few limited poses read as fire/splash — four drawings, Path keys with hold keyframes, or Wiggle Paths + Posterize; splash crown keyed every 2 frames for four poses, Simple Choker to round, second splash offset. Smoke logo in passes: timing circles, mass, gap fill, shadows, slight purple tint.
- **Liquid reveal:** one "Liquid Matte" (full→empty ~12 frames→hold→refill) drives layers via Set Matte (Effects & Masks; inverted for dry), bubbles, Wave Warp (Sine 20/300/90/1, duplicate −1); Turbulent 27.3/55.6 breaks the perfect arc; hold keys hide flaws. Puppet pins changed 2023; shape rigs are long-term.
- **2D water ripple:** a stroked rectangle (not a line, so it can be a matte) warped by Ripple (Radius 0→about 40, Asymmetric, Speed 3.0, Width 60, Height about 75 heard, keyed to 0); centre far away for a clean sine; Alpha Inverted duplicate for emerging, Alpha Matte duplicate at 105% for the underwater part.
- **Lava:** Fractal Noise (Smeary, Soft Linear, Invert, Contrast 130, Scale 250, Complexity 6, HDR) with two clocks — `posterizeTime(12),time*30` boil over smooth downward drift; CC Toner Tritone (Highlights FFDB00) for colour, CC Plastic bump-mapped from the same luminance for relief; melting text by Displacement Map (52/33) + Compound Blur (150) from the lava. Noise type changes the look entirely.
- **Rain, four levels:** CC Rainfall quick (heard; Speed = fall rate + streak length); CC Drizzle + Threshold two-tone ripples (verified; solid ~3× comp height, Scale 100,40%); drizzle comp as displacement map warps text (165/25; Distant light, baked pre-comp, exact 50% grey); painted drop in greyscale, toned last (heard recipe, verified look).
- **Shooting star, twinkle, particle stream:** masked line + two Roughen Edges; high-contrast Fractal Noise (Contrast 750) as a Luma matte is a random on/off per pixel for any flicker; CC Particle World stream by animating the producer position, not the particles (final numbers not given).

## 3. Loops

Detail §3: `2d-fx-loops-transitions-detail.md`.

- **3D grid tunnel:** one eased square (Size 0→past frame) duplicated at marker-spaced offsets, Repeater 7 copies / Rotation 45 for the spokes, null Rotation 90 over a 3 s work area. Offset duplicates of one eased animation make seamless endless motion. A spiral of filled segments breaks the loop.
- **Looped boil + posterized project:** four frames sequenced, or time remapping with the last key deleted and `loopOut("cycle")` (without deleting it, it holds forever); global Posterize Time as in the shared rules; Ctrl+K lowers comp rate early for lighter renders.
- **Bricklayer repeat into a cylinder:** 10 icon rows, every other shifted half a cell, parent travels exactly one cell minus one frame (the loop point must not repeat), comp far larger than the main comp, Bezier Warp arc fakes the drum.
- **Infinite zoom:** two nested copies at a ratio equal to the zoom factor (Scale 100→about 5900–6000% in about 2.5 s, Exponential Scale keys, Continuously Rasterize), inner copy exactly one cycle behind, feathered reveal mask (131 px) hides the pop-in; grain, Turbulent Displace 30/2, paper texture, Posterize Time 12.

## 4. Kaleidoscopes and radiating shapes

Detail §4: `2d-fx-loops-transitions-detail.md`.

- **Radio Waves + CC Kaleida** (transcript "CC Collider" is wrong): expanding polygon/star outlines (Frequency 1.6, Expansion 5, Spin 3, Lifespan 10 s = comp length for a seamless loop; layer start dragged left so the frame is full at time 0), then Kaleida Size 20 Flower / 75 Starlish. "Parameters are set at" Birth vs Each Frame decides whether old rings change. Too many stacked copies turn to noise.
- **Mosaic + Twirl pattern:** Fractal Noise (Contrast 150, Scale 300, Complexity 3, Evolution `time*400`) → Mosaic 50×8 Sharp Colors → CC Toner Pentone eyedropped from a palette → Twirl; duplicate without Twirl fills the peeled edge. The 8×1 Mosaic variant is the Loki column selector.

## 5. Transitions

Detail §5: `2d-fx-loops-transitions-detail.md`.

- **Fractal noise dissolve:** Basic/Soft Linear noise, Contrast 464, Scale 155, Brightness animated near-white→about −1.7, blend Stencil Luma cuts through everything below.
- **Shape-matte wipes:** silhouette (spinning character 100%→about 20% as Alpha Matte, Liquify only on the last two frames), spiral (stroke 252.7, footage must start under it before it grows), soft feathered mask (Feather 100 px). Tie transition direction to the next shot's motion; a match cut tied to motion is the tasteful default ("a cut is fine in any context"). A glow-threshold light wipe was suggested, not built.
- **Cyberpunk glitch:** one Block-noise field (Contrast 400, 600×50, `time*500`) drives Displacement + Colorama phase; Max Horizontal 0→500→settle, kick at cuts, vertical 0→35 only; Ball Action LED pixels, Posterize 12, stacked Glow, Colorama on top. Blur noise = analogue; Noise 10% = granular.
- **Luminance-slice glitch:** Extract slice (Black/White Point keyed 0→250 over about 4 s, offset) + Invert + Hue +180/Saturation 71 + Colorama Horizon, Difference-blended; a time-offset scaled copy adds a ghost.
- **Noise-mapped lens blur:** Camera Lens Blur (Radius 5–10, Hexagon) with a hidden fractal-noise Blur Map (white = blurred, black = sharp) makes a glitch or title look shot in camera; very slow, keep noise complexity low.

## 6. Kinetic type and text animators

Detail §6: `2d-fx-kinetic-type-detail.md`.

- **Entrance:** small position offset + opacity, F9 with a steep graph; Fill keyed red→white slightly shorter than the move; Blur 20→0; a barely visible red flash reads as premium.
- **Text out of a line:** 2 px line drawn by Trim Paths (50/50→0/100), rectangle matte bottom-aligned to the line, text moves behind it; inverted duplicate for the line below.
- **Animated tracking:** panel Tracking 600 plus animator 0→30–40 over about five seconds (it stacks); wide spacing that keeps widening reads serious and slow — keep the delta small.
- **Thin outline, rising fill:** 2 pt stroke-only type over a 35% white-fill duplicate revealed by a heavily feathered (about 400) rising mask; thick strokes distort glyph corners.
- **Linked text:** Source Text pickwhipped to a master (`text.sourceText`); Create Shapes from Text for letter shapes; Decompose Text script splits by word/character.
- **Random-letter fade:** Opacity animator 0%, Range Selector Start 100%→0% over about 10 frames, Randomize Order on, new Random Seed per word.
- **Natural typewriter:** preset keys re-timed with bursts and pauses; word-by-word is hold keys at word boundaries. Humans type irregularly; irregular timing is the trick.
- **Write-on:** Stroke effect over per-stroke masks, Paint Style Reveal Original Image so the thick invisible stroke is the matte; crossing strokes leak a spoiler without an extra matte; best with even-weight brush fonts. SVG masked `stroke-dashoffset` is the reliable free route.
- **Rough, boiling type:** Roughen Edges Border 8→4, Scale 100, Complexity 2, Random Seed `time*4`, plus a fine second instance (Border 2, Scale 20); a scan Luma-Inverted into the letters adds texture. Slow on large type.
- **Per-letter bounce:** letters on separate layers, anchors on the baseline, Separate Dimensions Y with an overshoot graph, keys staggered 2 frames alternating left/right, i-dot later and higher. TextEvo/Type Array are quicker but all your text animations start to look alike.
- **Loki font shuffle:** luminance as a time index — 8×1 Mosaic noise columns drive Time Displacement (Max 20 s) over a comp of ten 2 s font sections, Posterize Time 3 fps, settle by raising noise Brightness 0@8 s→about 150@12 s. Adobe Fonts go missing in free project files; repeats are real dice rolls, add fonts rather than hand-edit.
- **Loki glow stack:** Glow ×3, paper scan matted to the text on Screen, CC Toner + Noise + Blur + `wiggle(6,1)` adjustment, top paper texture stepped with `posterizeTime(3)`.
- **Paint-brush reveal:** one reusable stepped brush-stroke sequence (Photoshop layers sequenced at one frame each, Freeze on Last Frame) with text at Stencil Alpha; per-letter rotation/offset, 14% guide copy, second un-stencilled coat offset about 2 frames.
- **Text over busy footage, six fixes in order:** soft drop shadow; black solid at 20%; feathered ellipse version; frosted panel (Blur 40 adjustment + black at 61%); white-stroke rectangle so it looks designed; Tint eyedropped from the footage. Separate by luminance, soften edges so the fix does not read as a fix.
- **Title kit look:** dark navy gradient, heavy gold caps sans, white bullets, few and short; colours estimated by eye (gold about `#E5B04D`), project file behind an email form — a link for the user to open, not downloaded.

## 7. Putting graphics into footage

Detail §7: `2d-fx-compositing-detail.md`.

- **Track the camera:** 3D Camera Tracker (Detailed Analysis about 30 s for 6 s), Fixed Angle of View, Create Camera, graphic made 3D; simple camera moves only. The solve places it; matching the plate (next) makes it belong.
- **Match the plate:** Tint blacks/whites eyedropped from the plate, Blur 6→10 as the graphic recedes, Noise 10% with Clip Result Values, final Grade (Saturation 23, Blue-channel Curves).
- **Reflections:** flip, fade, ripple — vertical flip on Screen, feathered mask, Turbulent Displace horizontal Amount 500/Size 3 and vertical 25/20 (or Wave Warp for stylised); pond shape as Alpha Matte limits it; sphere reflection is a blurred, bulged, 180°-rotated copy of the plate inside the object's alpha, centre keyframed about five times because it is not tracked.
- **Multiply art onto a wall:** Multiply keeps only dark values so art takes the wall's texture; Corner Pin for angled walls; Subtract-mask matte hides windows/floor; white-wall subjects keyed out with Extract or Color Key (tolerance 21); opacity 85%.
- **Ink under the skin:** blurred, blue-lifted tattoo on Multiply under a Screen skin copy matted by the art so only highlights show through the ink; fresh ink is more contrast, less blur, red glow copies.
- **Growth-matte title:** a growth simulation (paid Autofill) becomes a matte stack at Stencil Alpha revealing text, CC Toner Pentone colours, one lens-artefact adjustment (chromatic aberration 3, CC Lens, Camera Lens Blur rack focus, grain 3%) glues it.
- **Cinematic title stack:** cheap Screen/Multiply overlays (vignette Feather 750, paper, light leak, fingerprints at Time Stretch 400%, inverted desaturated stock), one per-channel grade, Camera Lens Blur 5→2 and Noise 6%; animate layers in opposite directions for depth. Light leaks and stock are not shipped.
- **Gradient map (CC Toner):** grayscale comp, Pentone on top; shapes filled exactly 100/75/50/25/0% white in a pre-comp get a different palette per instance while the animation stays editable.
- **Small effects and shadow tricks:** Radial Wipe, CC Sphere, Mesh Warp, CC Power Pin, Bezier Warp, CC Bend It after Grow Bounds, Mirror, Transform effect, Simple Choker, Roughen Edges ×2, Timecode + Time-Reverse countdown, CC Ball Action LCD look, Mosaic, Checkerboard 16, CC RepeTile, Echo −0.033/1/1.0 Add, CC Radial Fast Blur + CC Composite; shadow = Fill + CC Slant flattened behind.
- **EbSynth + tracker repair:** painted keyframe propagated along motion (~30 min/5 s 1080p; more keys fix teeth/heads/pupils; Liquify keyframes fail). Transfers texture, not a new look. Repair: tracked null (Position+Scale, two points) parents the still; Subtract mask Feather 30 over eyes/nose/mouth for blinks. Cleanup needed, ~1 h/painted frame; "wouldn't hold up in a studio setting".
- **Project hygiene:** pre-compose (Ctrl+Shift+C) for reuse, Copy with Property Links, parent to one animated layer or a null (95→100% over 1 s is a gentle push) then delete the null, Continuously Rasterize imported vectors, Viewer Lock to edit a nested comp while watching the parent, Tab for the comp flowchart, prerender heavy static backgrounds. Nesting equals a component.

## Licences, paid items and dropped material

- Paid or third party: Autofill (growth), Deep Glow, TextEvo and other aescripts items. Treat as ideas; use the free routes.
- Project files in the videos sit behind email forms or on Gumroad; they are links for the user to open, not downloads. Fonts from Adobe Fonts need a subscription. Stock footage (embers, light leaks, skin plates, free 4K stock) comes from stock sites and is not shipped; check each licence.
- EbSynth is free; confirm its licence on its site before commercial use.
- Dropped as out of scope or filler, do not re-add: the Illustrator global-swatch style-frame workflow and Milanote mood-board sponsor read (design and brief, not this file), the beans-scene workflow (no verified steps), the Photoshop-only egg-white drawing, and transcript talk.

## Detail Files

- `~/workspace/custom-skills/video/2d-fx-mattes-elements-detail.md` — §1–2 in full: all mattes, footage in text, goo, explosion, fire/splash, liquid, ripple, lava, rain, stars/stream. Open with `muse.read` before any matte/element build.
- `~/workspace/custom-skills/video/2d-fx-loops-transitions-detail.md` — §3–5 in full: loops, kaleidoscopes, transitions, glitches, lens blur. Open with `muse.read` before any loop/kaleidoscope/transition build.
- `~/workspace/custom-skills/video/2d-fx-kinetic-type-detail.md` — §6 in full: all type animators, Loki shuffle/glow, brush reveal, busy-footage fixes, title kit. Open with `muse.read` before animating type.
- `~/workspace/custom-skills/video/2d-fx-compositing-detail.md` — §7 in full: camera track, match plate, reflections, wall/tattoo, titles, Toner, small effects, EbSynth, hygiene. Open with `muse.read` before compositing into a shot.
