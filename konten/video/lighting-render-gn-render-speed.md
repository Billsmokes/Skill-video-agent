# Render speed — full steps

Detail for `lighting-render-and-gn-recipes.md`. Checked against Blender 5.2: routes use 5.2 names, older names after "was". `(heard)` = no value seen on a frame; `untested` = route only inferred.

## Render speed

**Cycles settings checklist**: stop paying for rays and polygons that do not change the picture.
- Steps: Sampling: Noise Threshold 0.01, Max Samples 1000, Denoise on (render OpenImageDenoise, viewport OptiX or OpenImageDenoise), Albedo and Normal passes. Light Paths: Max Bounces 12 to 8, Transmission, Volume and Transparent to 0 or 2 where unused; Filter Glossy up and Clamping for fireflies; Fast GI approximation (about 20 percent).
  Subdivision: Dicing Rate Render 1.0 px, Viewport 8 px. Performance: Persistent Data on for animation. Textures: 4K only on near or large objects, 1K to 2K elsewhere. Emissive meshes are noisy, use real lights, or a Light Path mix factor to look emissive without emitting.
  Ray Visibility off on unseen paths. Convex Hull (Edit Mode, Mesh > Convex Hull) for collision. Decimate or Multires on backgrounds; bump instead of displacement (Material Settings: Bump Only). Save to OpenEXR or TIFF.
  Vector Blur instead of motion blur: View Layer Z and Vector passes; Compositor Render Layers Depth > Vector Blur Z and Vector > Speed. Defocus node with the depth pass for DOF. Simplify: max subdivision, texture limit 1024, camera and distance culling.
  Adaptive Subdivision with a displacement map (Feature Set Experimental in older builds) instead of sculpting millions of faces. Measure Experimental, tiles and Z pass again in 5.2: tile size has been automatic since 3.0, and the Z pass is now Depth.
- Principle: light paths and memory are the two cost centres; push blur, DOF and fog to the compositor.
- Pitfall or use when: Fast GI and Filter Glossy trade accuracy; Persistent Data uses more VRAM. Frame values beat transcript values: one video said Noise Threshold 0.1 while the panel showed 0.0100.

**Light Tree**: less noise at the same samples when a scene has many lights.
- Steps: Render Properties > Sampling > Render > Lights > Light Tree (Light Threshold 0.01). On by default since 3.5. Compare with Render Slots in the Image Editor. Big many-light scene: 1000 samples 20 s, Light Tree at 1000 samples 15 s, at 600 samples 10 s with the same noise.
- Principle: the tree picks the most important lights per shading point.
- Pitfall or use when: a single character gains little (10 to 15 percent more time per sample); forests with volumetrics, heavy HDRI and glossy sheen got more fireflies, so lower indirect, raise Filter Glossy or switch it off there.

**Denoise: passes, OIDN and OptiX**: render at low samples and keep edge detail.
- Steps: Render Properties > Sampling > Render > Denoise on; Denoiser OpenImageDenoise or OptiX (RTX only); Passes Albedo and Normal (old name: View Layer Denoising Data plus a compositor Denoise node with Image, Albedo, Normal wired; 10 samples took 14 s against 5 min 22 s at 500). Adaptive Sampling is on by default. Viewport denoise OptiX.
- Principle: the denoiser reads albedo and normals as guides so it does not smear edges.
- Pitfall or use when: soft on straight edges, bubbling when animated, not for blown-up stills.

**Temporal denoise of an animation**: removes per-frame noise boiling so lower samples work.
- Steps: Preferences > Interface > Developer Extras on. Cycles, Device GPU Compute, Denoise OptiX with Albedo and Normal. Output: OpenEXR MultiLayer, Color Depth Float (Full), Codec ZIP, Color Management Override sRGB. View Layer > Passes: Combined, Vector, Denoising Data. Render the EXRs, then F3 > "Denoise Animation"
  (cycles.denoise_animation). The screen freezes and the EXRs are overwritten. To PNG: Compositing, an Image node loading the EXR sequence, output PNG, Ctrl+F12.
- Principle: a window of frames is denoised together, so the pattern is consistent across frames.
- Other tools: Resolve Studio temporal noise reduction node; Neat Video on the same EXRs.
- Pitfall or use when: needs an NVIDIA card (OptiX); verify the operator still shows in F3 in 5.2 before relying on it.

**Render at 75 percent and upscale**: 20 s to 13.5 s at 1000 samples on an RTX 4090.
- Steps: scene named Scene_75%; New Scene > Linked Copy named Scene_100%. In Scene_75% set Format % 75 and render. In Scene_100%: Compositor with Render Layers pointing to Scene_75%; Scale node (Render Size, Stretch); Filter node Box Sharpen (or Diamond) Fac about 0.1 (frame 0.093). Export from Scene_100%.
- Principle: a 20 to 25 percent cut is hard to see after upscale and platform compression; a light sharpen restores detail.
- Pitfall or use when: heavy sharpening gives halos. The compositor node tree is made from the Compositor panel in 5.x (no Use Nodes checkbox); verify the click path.

**Indirect Only layers and Alpha Over**: cut memory by moving heavy far objects into a separate layer.
- Steps: put hills or a forest in its own collection; Outliner filter > enable the Indirect Only toggle on it (or View Layer > Filter > Indirect Only). It keeps its shadows and bounce on the rest but hides from camera. Render each layer, then Alpha Over in the Compositor.
  Baked-plane version: import each rendered layer as a plane (Images as Planes) and offset the planes in depth so DOF and parallax read.
- Principle: indirect-only keeps the object's light on the scene while the picture comes from a cheap plane.
- Pitfall or use when: foreground the camera passes must stay 3D; planes must differ in depth.

**EEVEE ray tracing and shadows (EEVEE Next)**: better GI and reflections, shadow control.
- Steps: Render properties > Raytracing on, Method Screen-Trace, Resolution 1:1 (1:16 is one sixteenth of the resolution), Precision 1; Denoising on; Fast GI Approximation: Resolution 1:1, Rays 12, Steps 16 (heard). Shadows: raise Rays (max 4) and Steps (max 16), resolution; Light > Shadow Jitter plus Overblur. Light > Influence sliders (Diffuse, Glossy, Transmission, Volume Scatter): Glossy 0.5, Diffuse 0.75 softens a backlight on a normal-mapped character.
- Principle: resolution fraction is a divisor; Influence sliders cheat energy per light for art control.
- Pitfall or use when: Fast GI cost grows with rays and steps. To use Cycles lighting in EEVEE, bake it to textures (Simple Bake, see Add-ons in `lighting-render-gn-workflow-addons.md`) and keep dynamic lights only on the animated character.

**EEVEE depth of field (legacy, 2.93)**: where the old bokeh sliders were. Not applicable as written to EEVEE Next.
- Steps: Camera data > Depth of Field (Focus on Object, F-Stop 2.4, Focal Length 85 mm). Render tab > Depth of Field: Max Size 67 px, Sprite Threshold (higher means more highlight sprites, slower), Neighbor Rejection (lower is better), Denoise Amount (0.75 to 1.0), High Quality Slight Defocus, Jitter Camera, Over-blur.
  In 4.2 and later DOF follows the camera aperture and these sliders are gone (untested in the app).
