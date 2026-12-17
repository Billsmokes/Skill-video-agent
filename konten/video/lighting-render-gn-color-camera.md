# Color, compositor and camera — full steps

Detail for `lighting-render-and-gn-recipes.md`. Checked against Blender 5.2: routes use 5.2 names, older names after "was". `(heard)` = no value seen on a frame; `untested` = route only inferred.

## Color and camera

**AgX, ACES 2.0, Standard and curves**: choose a view transform and fix a washed-out look.
- Steps: Render Properties > Color Management > View Transform: Standard, AgX (replaced Filmic in 4.0), ACES 2.0 (new in 5.0). Working Space defaults to Linear Rec.709 (also Rec.2020, ACES); change it only at the start of a file. ACES is darker: Exposure about 0.75, tick Curves, drag the white point left, add a shadow point pulled down for contrast;
  on the Blue channel add a midtone point pushed up to put blue in green water. Looks (Punchy, High Contrast in AgX, 4.2+) replace the old Filmic "Medium High Contrast". Test with a spectrum-to-white ramp plus a very bright emissive tube.
- Principle: flat grey images are log-like data, not a bug; fix it with exposure and contrast at the grade.
- Other tools: three.js `renderer.toneMapping = THREE.AgXToneMapping`; Unreal and Godot ACES or AgX variants.
- Pitfall or use when: Standard blows highlights out to cyan; compare views on a test ramp.

**Grade EXRs in Resolve**: when Blender's compositor is too technical.
- Steps: render OpenEXR, import to Resolve's Color page, add LUTs (frame: eight nodes, Film Look Creator Contrast 1.25, Highlights 0.35, Fade 0.285, Subtractive Sat 1.2, RGB Mixer, a custom curve).
- Principle: grade on wide-gamut data, not baked 8-bit. Fusion is the free compositing alternative.

**Compositor glow, streaks and dispersion**: bloom, star streaks and fringe in post (EEVEE Next has no Bloom checkbox).
- Steps: Glare node Bloom (Quality High; older "Fog Glow": Mix 0, Threshold 5, Size 8) for a mug or glass; Streaks (4 streaks, Strength about 0.54, Iterations 3, Angle Offset 45, Fade 0.9, Threshold 5 so only highlights bloom). Lens Distortion with Projector on, Distortion 0, Dispersion 0.015 (subtle) to 0.15 (strong). Alpha Over with black on top for a logo on black.
  Tear or highlight element: its own collection and View Layer (other layer set to Holdout or Indirect Only), two Render Layers nodes, Mix Add Factor 1.0, Glare Streaks High Iterations 5 Color Modulation 0.25, add the result back, Lens Distortion, Composite.
  Compositor Glare was reworked in 5.0 and has no Use Nodes checkbox: adapt names, untested.
- Principle: render the highlight element alone and bloom it independently; dark gaps between highlights make glass look expensive.
- Other tools: three.js UnrealBloomPass plus a chromatic aberration shader; Fusion Glow and Lens Distort.

**Glass look from an abstract world texture**: colourful liquid-metal images light a glass logo.
- Steps: World > Environment Texture with the abstract image, Background Strength 3.0 ("two or three"); Film > Transparent on and hide the background; Shader editor World, Ctrl+T (Node Wrangler) adds Texture Coordinate and Mapping; rotate Mapping Z until there is a little darkness with highlights at the side. Pair with the glare entry above and a High Contrast look.
- Principle: glass shows what is around it, so the environment is the look.
- Pitfall or use when: the position is very particular; scroll the rotation.

**Compositor 5.x: settings are input sockets**: read before scripting any effect node below.
- Steps: in 5.x Glare, Pixelate, Posterize, Lens Distortion, Kuwahara, Blur, Ellipse Mask and Split have no node properties for their settings; set `node.inputs['Size'].default_value` and the like. Measured defaults (5.2.2): Glare Type Streaks, Quality Medium, Threshold 1.0, Smoothness 0.1, Strength 1.0, Saturation 1.0, Size 0.5, Streaks 4, Streaks Angle 0, Iterations 3. Pixelate Size 1. Posterize Steps 8. Lens Distortion Type Radial, Distortion 0, Dispersion 0, Jitter off, Fit off. Kuwahara Size 6, Type Anisotropic, Uniformity 4, Sharpness 1.0, Eccentricity 1.0, High Precision off. Blur Size is a 2D pixel socket, Type Gaussian. Ellipse Mask Operation Add, with Position, Size, Rotation sockets. Split Position, Rotation 45 degrees, two Image inputs. The old Mix RGB is the Mix node (Blend Type Multiply); the old output node is Group Output. Viewport preview: Shading popover > Compositor: Disabled, Camera or Always.
- Pitfall or use when: names heard from the video, values measured by probing 5.2; the visuals below were not all rebuilt.

**Blender 5.0 compositor presets and Glare Sun Beams**: node-group presets and shafts from bright areas.
- Steps: in the Compositor add the bundled preset node groups (Sensor Noise for a retro look, Vignette, Tune Image: contrast, colour boost, clarity, detail, sharpen), connect and adjust. Glare node Type Sun Beams (the enum name; "Sunbeams" is rejected in 5.2).
- Pitfall or use when: the names exist in the 5.2 bundled node-group list and Sun Beams was set in 5.2 bpy; not rendered.

**Painterly look with Kuwahara**: oil strokes from a render.
- Steps: Kuwahara, Type Anisotropic, Size about 10 (20 looser). Classic gives square dabs. Sharpness up crisps edges; Eccentricity sets stroke length (0 is blobby); raise Uniformity until it stops changing.
- Pitfall or use when: Anisotropic is slow in the viewport. Heard; defaults measured in 5.2 (above). For more painterly looks see `stylized-shading-recipes.md`.

**Vignette from three nodes, with a before and after split**: darker edges.
- Steps: Mix node (Blend Type Multiply, Factor about 0.8), Ellipse Mask (size nearly fills the frame, position on the subject) into the second input, Blur (Size 100 x 100) between mask and Mix. Before and after: Split node, Render Layers Image in the first input, the vignette in the second; remove it before the final render. M mutes a node (Mix passes the first image).
- Pitfall or use when: heard, names verified in 5.2.

**Pixel art with flat colour bands, and lens distortion looks**: two cheap post effects.
- Steps: Pixelate (Size about 12) then Posterize (Steps 4, or 2 for few colours); muting Pixelate leaves a cel-shaded look. Lens Distortion: Distortion 0.3 for barrel (tick Fit to remove black corners), negative pinches; Dispersion 0.1 for subtle fringes, 0.5 for a glitch; Type Horizontal for a VHS colour shift, Radial is the default.
- Pitfall or use when: heard. A subtler dispersion range (0.015 to 0.15) is in the glow entry above.

**Dolly zoom, Lens Shift and orthographic cameras**: three lens tricks, all keyframable.
- Steps: Dolly zoom: Focal Length 50 mm, subject framed. Frame 1: hover Location and press I, hover Focal Length and press I. Frame 120: G Z Z pulls the camera back along its axis until the subject is clearly smaller, raise Focal Length until the subject size matches frame 1 (compare its top and bottom edges), key both again, then adjust the last focal value and re-key if it drifts. Lens Shift: level the camera (X rotation 90, Y and Z 0) and raise Camera Data > Lens > Shift Y until building tops return to frame, with no converging verticals. Orthographic: Camera Data > Type Orthographic; Orthographic Scale sets the framing (lower is tighter) and moving the camera along its axis does not change the size, which suits diagrams.
- Pitfall or use when: heard; `Camera.lens`, `shift_y` and `ortho_scale` exist in 5.2. A different dolly zoom (pivot scale) is in `animation-and-nla.md`.

**Camera shake with a Noise modifier**: handheld feel without a plug-in.
- Steps: select the camera, Numpad 0, Graph Editor, click the X Euler Rotation curve (one key is enough), Ctrl+Shift+M > Noise. N > Modifiers: Strength 0.1 (the default 1.0 is wild: it is radians), Scale 5. Add a Noise to Z Euler Rotation too with Phase 2 (a different seed); later 0.05 for subtler. Settings are live. Each axis needs its own modifier; the panel shows only the active curve.
- Pitfall or use when: Noise defaults in 5.2 are Strength 1.0, Scale 1.0, Phase 1.0 (measured). Heard.

**Cinematic camera**: shot types, lens, DOF, handheld.
- Steps: Camera data > Lens Focal Length (35 to 50 mm eye-like; wide exaggerates, long flattens), Depth of Field with F-Stop (lower is blurrier; low f-stop on a small subject gives a toy look), Viewport Overlays > Guides > Composition Guides > Rule of Thirds. Handheld: a Noise modifier on the camera location and rotation F-curves. Shot names: cowboy mid-thigh up, medium from the waist, close-up chest up, extreme close-up neck up. Canted is wrong or surreal, low angle power, high angle weak, 180 degree rule.
  Keep real scale so DOF reads. Camera at f 0.3 and 125 mm on a flame shows how extreme DOF looks (light groups video).
- Principle: shot size and lens set space and feeling.
- Other tools: three.js PerspectiveCamera fov from focal length, BokehPass for DOF.

**Ray Portal BSDF (Cycles)**: a plane that shows a room elsewhere in the scene.
- Steps: plane, replace Principled with Ray Portal BSDF (Color, Position, Direction). Position: Texture Coordinate (Object) > Mapping (Point) > Position. Direction (from CG Matter): UV Map > Tangent; Geometry Normal and Incoming; Cross Product(Normal, Tangent); Incoming > Vector Math Scale -1; three Dot Products of the scaled vector with Tangent, Cross, Normal in X, Y, Z order > Combine XYZ > Direction.
  Room: a cube 1 m below, inset the top face and extrude inward. More portals: duplicate plane and cube 5 m on X, new material, offset its Mapping by 5 on X. Four planes at 90 degrees form a cube you can see into; keep plane scale 1.
- Principle: the shader rewrites ray origin and direction as if the plane were elsewhere.
- Other tools: render-to-texture portal camera or stencil buffer portal; parallax interior cubemap for single rooms.
- Pitfall or use when: Cycles only; rotation can glitch.

**Looking Glass quilt**: render for a hologram display.
- Steps: install and enable the Looking Glass add-on from their GitHub; sidebar Camera Setup: pick camera, clip start and end, focal plane on the subject; Quilt Setup: device and quilt (2k Quilt, 32 Views shown; 48, 88, 91, 180 also); Render Quilt or Render Animation Quilt; drag the quilt into the Looking Glass software.
