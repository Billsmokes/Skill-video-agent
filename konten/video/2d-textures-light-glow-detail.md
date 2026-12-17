# 2D textures detail: Glows and light effects (§8, second half)

Full recipes for the main textures/retro/shading reference (`~/workspace/custom-skills/video/creator-generalist/references/upstream/plugins/2d-generalist/skills/2d-generalist/references/textures-retro-and-shading.md`), which defines `verified`/`heard`/`untested` and the rules that repeat across recipes. Open before stacked/hand-placed glow, side lights, strobes, ripple light, lightning, shine, shimmer, gradients, cutout thickness or soft 80s brush shading.

## 8. Lighting and shading (continued)

### Stacked glows and hand-placed glow
- Makes: believable bloom and light falloff.
- AE: add Glow, duplicate two or three times, raising Radius and lowering Intensity. Values seen: Radius 10/50 (Threshold 60%, Intensity 1.0); lava Threshold 85%, Radii 10/75/300 with Intensity 1.0/0.8/0.5; chrome text Threshold 99%, Intensity 0.7, Radii 10/30/70/200; stargate Radii 30/100/200/400 with Intensity 0.5/0.5/0.7/1.0; lightning Radii (default)/25/100/200. All on Glow Based On Color Channels, Composite Original Behind, Operation Add, Colors Original. Then Curves above to set glow level and threshold, adjustment layer on Screen so contrast stays; Hue/Saturation +40 to enrich colour. Hand-placed: do not stop at the plugin glow; add feathered-mask red and yellow solids on ground and sky behind the subject, a blurred yellow duplicate sun, and warm Hue/Saturation to restore colours the glow washed out.
- Principle: one glow has one falloff shape; several radii add up to the slow tail of real bloom; direct light where it would physically go.
- Free: Blender compositor several Glare nodes (Fog Glow, Threshold, Size) mixed with Add, (EEVEE bloom was removed in 4.2; in 5.x use compositor Glare); Fusion several Glow nodes with growing size; CSS stacked `drop-shadow(0 0 r colour)` or blurred copies with `mix-blend-mode: screen`; Remotion layered blurred screen duplicates.
- Pitfall: AE Glow is slow; scrub for blown areas and lower one glow. Deep Glow and Trapcode plugins are paid.
- Check: verified [Glow 1/2/3 frames, lava, chrome Glow 4, stargate Glow 1 and 2]; hand-placed glow heard.

### Luma-matte side lights, strobes and pool ripple light
- Makes: coloured side lighting from pre-lit renders, looping strobes, and caustic ripples.
- AE (side lights): three images of one statue (main on transparent, lit-left, lit-right). Bust Fill black. For each lit image a new solid under it with Track Matte Luma (red under the left, blue under the right). Brighten with Curves on the luma layer, dim with Fill to dark gray. Opacities then control each side.
- AE (ripple): Fractal Noise (Basic, Soft Linear, Contrast 100, Complexity 6 reduced to 3) on the red solid, Evolution `time*700` (800 to 900 for faster), Scale 100 to 400, luma matte back on.
- AE (strobe): adjustment layer "Strobe" with a subtle S-curve Curves, Opacity keys 0%, 100% (about 3 frames), 0% (about 6 frames), `loopOut("cycle")`; brightness from the curve, speed by dragging keys.
- Principle: a light-direction render is a grayscale mask for any colour; any noise scaled big and moved slowly reads as caustics when it modulates a light.
- Free: Fusion Luma Keyer or Channel Booleans feeding a coloured Background Merge (untested); Blender Noise Texture W `#frame*0.02`, Detail 3 into a Color Ramp driving light strength, F-curve Cycles modifier for the strobe; web CSS `mask-mode: luminance`, `feTurbulence baseFrequency="0.01" numOctaves="3"` with animated seed, `@keyframes` infinite.
- Pitfall: needs a source that is pre-lit from the sides (the mock-up pack used was paid; reproduce with Blender lights).
- Check: verified [luma-matte layer frame, Fractal Noise frame with `time*` typed, Strobe Opacity keys and `loopOut("cycle")`]; 700 heard.

### Lightning and flash light
- Makes: a flash that swaps a dark and a lit painting, a frozen forked bolt, and a flash blob at the strike point.
- AE (flash): paint subject and background twice (dark, lit). Key the lit subject's Opacity 0, 100, 0, 100, 0 with uneven spacing (quick flashes close together, then slower). Link the lit background by pickwhip: `thisComp.layer("Bat Light").transform.opacity`. Eyes at 80% so black eyes sit in the colour. Study slow-motion lightning with Shift+arrow keys (strong flash, slow fade).
- AE (bolt): Effect > Generate > Lightning (listed Obsolete but still present; Advanced Lightning also exists); drag Start and End, precompose "Lightning 1", set the comp to 1 frame (or Time > Freeze Frame), Outer and Inner colour white, Width 2, Core 1, blend Add; glow stack Radii (default)/25/100/200, Threshold 60%, Intensity 1.0, Add; Opacity 100% then 0%; strike reveal: Pen mask over the lower half, Subtract, Feather about 390, key Mask Path. Change Random Seed per bolt (duplicate comps with Ctrl+D in the Project panel, Alt-drag to replace).
- AE (strike light): very pale purple solid, Pen mask at the top, Feather 390, Add, Mask Path moves up and shrinks in a few frames while opacity falls.
- Principle: one driver value, all lights follow; four glows of rising radius give falloff; freezing a procedural effect in a 1-frame precomp is the workaround for effects that do not hold still. For logo-shaped bolts, add many Lightning effects stuck to a rounded mask edge (Advanced Lightning outline alone looked "shocking").
- Free: Blender driver on a light-version Mix factor, point light with keyframed energy, geometry-nodes branching curves with Glare (untested); web one CSS variable `--flash` read by both layers, SVG path from seeded midpoint displacement with layered `feGaussianBlur` glow, canvas random-walk bolts with `shadowBlur`.
- Check: verified [opacity pickwhip text, 1-frame precomp Time Remap, Glow 2 radius 25 and Glow 3 typing 100, Subtract mask feather 390]; logo bolts AE values heard.

### Shine sweeps and flash shadows
- Makes: highlight glints and camera-flash strobes.
- AE (shine): a very long rectangle shape layer with Wave Warp for a wobbly edge, moving across the lens or prop, as the Alpha Matte of the shine target (Set Matte would do too); Curves to brighten the prop with a keyframed mask path along it. The shimmer-sweep final Curves shape was unverified.
- AE (camera flash): four drawings "flash 1 to 4" sequenced end to end, 8 frames each; each with Opacity keys 100 at 0, 0 at frame 4, 100 at frame 6, right-click Toggle Hold Keyframes; a rotated rectangle with a scale pulse as the flash star; looping texture Screen on top.
- Principle: a travelling highlight signals shine and gives anticipation; switch drawings then punch brightness with hold keys.
- Free: Blender emission strip through an alpha-clipped material, Constant-interpolated keys; Fusion Rectangle mask plus Ripple plus Matte Control (untested); web `mask-image` animated linear-gradient, `animation-timing-function: steps(1)`.
- Pitfall: strobes can be intense.
- Check: verified [flash layer opacity keys at 8-frame spacing]; shine sweeps heard or unfrozen.

### Heat shimmer and animated gradient backgrounds
- Makes: atmospheric refraction on a sun, and soft shifting colour fields.
- AE (shimmer): Turbulent Displace warped horizontally on the sun (wavy-edged yellow sun behind a black silhouette; exact values not shown).
- AE (gradients): solid with Fill, Pen mask, Mask Feather very high (511 px), Effect > Distort > Turbulent Displace (Displacement Turbulent, Amount 50, Size 100 or 350, Complexity 1), Evolution `time*200` (`time*100` slower). Duplicate per colour, move the masks, a different Random Seed each (copies warp identically otherwise). Only neighbouring hues on the colour wheel (green into pink makes mud). A vertically flipped copy as an Alpha Matte with Wave Warp (Sine, Height 10, Width 200, Direction 90) gives a wave reflection. A mid-colour tip: add a warmer 50% gray in the middle of a black-to-white gradient fill. Add Noise against banding.
- Principle: feathered colour blobs warped by shared turbulence; different seeds make them drift apart.
- Free: Fusion Displace with Fast Noise on Ellipse with Soft Edge (untested); Blender Noise Texture driving a Gradient vector input; web blurred radial gradients animated, or SVG `feTurbulence` distorting blurred circles; `feTurbulence` plus `feDisplacementMap` for shimmer.
- Check: verified [Fill orange, Turbulent Displace Amount 50 Size 100, `time*200`, Feather 511, Wave Warp 10/200]; shimmer result look verified, values heard.

### Thickness and inner glow from one alpha (pumpkin cutout)
- Makes: a glowing cutout (logo reveal, Halloween title) with thickness, inner gradient, light rays and edge highlight, all driven by one alpha layer.
- AE: comps: Cutout (any shape on transparent, also the matte for the skin), Interior (fire on orange), Exterior skin. Thickness: "Cutout Thick" with Fill Invert; bottom copy scaled about 84%; 10 stacked copies each +2% scale; smooth with Simple Choker (Choke Matte 5, a second at -5). Shading: Fill darker, Multiply, Radial Blur (Zoom, Amount 40) matted by "Cutout Thick"; inner light: "Thick highlights" Fill bright yellow inverted, CC Radial Fast Blur, Add, matted; rays outside: Interior-only comp, CC Radial Fast Blur Amount about 80, Overlay; edge highlight: Bevel Alpha very subtle plus black Fill on Screen so only the highlight remains.
- Principle: thickness is offset copies of one alpha; shade with a blurred inverted copy (zoom blur from the centre); light with radial blur on Add or Overlay.
- Free: Blender Solidify or extrude plus a point light inside (3D route), or compositor Dilate/Erode, zoom Blur, Mix Add/Overlay/Multiply; Fusion Erode/Dilate, Directional Blur Zoom (untested); web canvas drawing the mask at 10 scales, `feMorphology` for choke.
- Pitfall: heavy to preview; a flatter 2D version renders much faster.
- Check: verified [finished frame and Effects panel search]; steps 1:00 to 6:40 heard.

### Soft 80s glow shading by clipped brushes (Photoshop)
- Makes: a planet or character shaded with soft saturated clipped brushes.
- Photoshop: Illustrator > Export As > Photoshop (Write Layers, Maximum Editability). Soft round brush; number keys set brush opacity (5 = 50%) or layer opacity with the Move tool. Alt-click between layers for clipping masks. Shade a crescent on the side away from the light; a more saturated blue clipped layer underneath for the dark falloff and a pink rim; behind the subject a soft blue then pink glow layer under the main layer with a larger brush; drop to a small brush to lose the subject edge; cast shadows with the darkest palette colour at about 30%; add noise and paper texture.
- Principle: stacked, clipped, low-opacity soft brushes in saturated hues (blue shadows, pink rim, yellow highlight).
- Free: Krita Inherit Alpha, same brush workflow; Blender Texture Paint or Grease Pencil Alpha Lock; Fusion Merge with soft Ellipse masks (untested).
- Pitfall: watch banding in soft gradients (fix with noise).
- Check: verified [clipped layers, pink rim at 20%, finished glow with Add Noise and Screen texture].
