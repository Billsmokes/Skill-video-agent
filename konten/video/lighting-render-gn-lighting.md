# Lighting recipes — full steps

Detail for `lighting-render-and-gn-recipes.md`. Checked against Blender 5.2: routes use 5.2 names, older names after "was". `(heard)` = no value seen on a frame; `untested` = route only inferred.

## Lighting

**Light roles and classic setups**: key, fill, rim, background, motivated, and the named film setups.
- Steps: add lights one at a time with all others off. Key: the main light, 25 to 45 degrees off the subject, on the side of the frame that has
  the most space. Fill: opposite the key, always dimmer, a soft Area light. Rim: a Sun or Area behind and slightly high, aimed through the
  edge (this is also what makes fuzz or fur visible: fuzz is invisible without a back light). Background light separates subject from set.
  Motivated: justified by a visible source. Skull example (Blender 2.8 era): Sun rim Strength 10, large Angle; cool cyan Area 500 W behind in top view;
  warm Area 500 W in front scaled by 3 and flipped for soft fill; a Point 50 W below in red to catch the underside. Three-light clay: Sun
  Strength 5, Angle 10 degrees, orange; two crossed Area lights, Power 100 W and a larger warm 250 W, Size 1 m.
  Named setups: three-point, Rembrandt (key about 45 degrees plus a white reflector card opposite), butterfly (light above, card below),
  split (key from the side), under-lighting (spooky), two-point (fill moved back), silhouette (backlit).
- Principle: a light has one job: shape, soften, separate or justify. Cool back with warm front, plus one accent from a third direction.
- Pitfall or use when: all lights the same brightness and plain white gives a sterile render.

**Light types, power, Exposure and Normalize**: what each type is for and which numbers matter.
- Steps: Point: watts, Size (radius) sets shadow softness; small coloured splashes. Sun: only rotation matters; Strength about 10 for a
  bright sun in a Filmic-era scene, Angle 0.5 degrees default; raise Angle to 5 to 15 for soft shadows, 25 for very soft (a very high Angle
  can glitch shadows). Spot: Spot Size and Blend. Area: most used; Shape Square, Rectangle, Disc or Ellipse (shape shows in highlights and eyes); size softens;
  Spread 180 default. Area light Portal: tick it on an Area light placed in a window or wall opening to cut interior noise (needs a World light).
  Mesh emission works for exact shapes but is noisy. Light Properties also has Temperature (Kelvin: tick it beside the Color row, `Light.use_temperature`; it replaces the swatch. Real sources to type: candle about 1800 K, warm household lamp about 2700 K, midday daylight about 5500 K, heard; also use it to match a plate), Exposure and Normalize. Exposure only scales power: right click Exposure > Copy as New Driver, paste on each other light's Exposure,
  and one value dims the whole rig keeping ratios. Normalize off (default): a bigger light is brighter; on: brightness stays, softness still follows size.
  The manual has a power table for real sources and sun strength for clear, cloudy, overcast and moonlight.
- Principle: size sets shadow softness, then power sets brightness; sun strength is a different unit from watts.
- Other tools: three.js DirectionalLight, PointLight, SpotLight, RectAreaLight (no shadows, needs RectAreaLightUniformsLib); Unity and Godot have the same light types.
- Pitfall or use when: Filmic became AgX in 4.0 and the same Sun Strength looks different; judge by the picture.

**Key to fill ratio, falloff and colour**: reading contrast and choosing light colour.
- Steps: inverse square: a light 2 m away gives a quarter of the brightness at 1 m. Ratios: 1:1 flat, 1:2, 1:4 dramatic, 1:8 stylized (frame: key 75 W,
  fill 9.375 W). Colour: complementary colours across the wheel, one set in the background and one in the foreground (blue key against orange and
  red background); warm foreground with cool background. Fire as a yellow-to-orange-to-purple gradient, moon spill in blue, one neutral Area light to bring back original colours.
  Lights slightly behind the subject at a fraction of the fill brightness add depth. Save palette images and view them in the Image editor.
- Principle: shapes read through shadow wrapping the form, not through brightness.

**HDRI as fill, not as the light**: keep reflections and ambience, add your own lights for direction.
- Steps: World Properties > Surface > Color > Environment Texture (equirectangular HDRI, for example from Poly Haven) or Sky Texture; set World Strength to 0.15
  to 0.25 once lights carry the shot (frame: empty warehouse HDRI at 0.150). Sky Texture for a stylised scene: Sun Size 10, Sun Intensity 1.5, then tune
  Elevation and Rotation so the sun hits from the side. Model at real scale because DOF and Area size depend on it.
- Principle: HDRI-only lighting is flat; a low HDRI keeps reflections and fill, creative lights add shape.
- Other tools: three.js HDRLoader (RGBELoader before r180) plus PMREMGenerator into scene.environment.

**IES profiles and gobos (textured lights)**: real bulb falloff, and a pattern cast through a spot.
- Steps: IES: light properties, tick Use Nodes on the light, add an IES Texture node (External, load the .ies file),
  Factor into the Emission Strength (frame: Point 1 W). Gobo: Spot light, Use Nodes: Texture Coordinate UV > Mapping (Location X and Y 0.5, heard) > Image Texture > Emission
  Strength; an Invert Color adds more shadow. Spot plus an animated leaf-shadow texture is a cheap cookie. Physical cookie: an object with holes in front of the light.
- Principle: IES stores measured intensity by angle; a texture on the light's strength casts its pattern.
- Other tools: Unreal IES profiles and light functions; Unity HDRP IES and cookies; three.js SpotLight.map for a cookie, no IES built in; Godot light cookie.
- Pitfall or use when: Cycles only.

**Cards and flags**: subtractive lighting and bounce cards.
- Steps: a large plane with a Principled BSDF in black, Roughness 1, IOR 1, Alpha around 0.43 to set how much it blocks (frame: Alpha 0.428). Put it between
  light and subject to kill a hotspot. Hide it from the camera: Object Properties > Visibility > Ray Visibility, untick Camera. A white card is a reflector bounce.
  A dirt-textured flag in front of a window sun breaks up spill.
- Principle: film flags darken instead of adding lights, which focuses the eye.

**Light Linking and Shadow Linking**: a light affects only chosen objects; a light can be ignored by a caster.
- Steps: select the light, Object Properties > Shading > Light Linking > Collection > New (makes "Light Linking for <light>"), drag objects or collections in;
  the icon toggles Include or Exclude. Shadow Linking is its own sub-panel with its own collection. Shortcut (4.3): select lights, then the object, Ctrl+L > Link Light.
  Put characters in a "Characters" collection and link the back Area light to it so the rim does not hot-spot the set. Eye highlights: Point lights linked only to the eyes.
  Lights inside a glass bottle that do not change the room. Cyclorama trick: a cyc wall with Ray Visibility on Camera only so sun passes through while the camera sees it.
  Pre-4.0 glass trick: Light Path > Ray Depth > Math Less Than (threshold 2) into the Alpha of the glass Principled BSDF.
- Principle: tell the renderer which objects a light touches instead of moving lights.
- Other tools: Unreal Lighting Channels; Unity Light Layers (URP and HDRP); Godot light cull mask.
- Pitfall or use when: Cycles; EEVEE support untested. It was first an experimental Cycles branch in 3.6 and shipped in 4.0.

**Window glass stops blocking sunlight (Cycles)**: pane geometry casts a shadow, so less sun reaches the floor.
- Steps: select the window object, Object Properties > Visibility > Ray Visibility, turn Shadow off. Light passes while the pane stays in place and visible to the camera.
- Principle: shadow rays ignore the object, camera rays still see it.
- Pitfall or use when: interiors lit by a Sun through glass. `Object.visible_shadow` exists in 5.2. Heard, no frame read.

**Aim lights with Track To, and the Tri-lighting extension**: lights that follow a target.
- Steps: select the light, Constraints tab, Add Track To, Target the object (Track Axis -Z, Up Y); the light follows it. Extension "Tri-lighting": Edit > Preferences > Get Extensions, search it; select the object, Shift+A > Light > the entry builds three-point lights with Track To constraints.
- Pitfall or use when: the video also said Shift+T makes a light follow the cursor, unverified.
- Check: `TRACK_TO` and the extension exist (measured 2026-11-08); the add-on's menu path was not run.

**Negative light power (unverified)**: the video says a negative Power removes light from an area in Cycles. Not tested in 5.2 for Cycles or EEVEE.

**Light Groups and flicker in post (Cycles)**: render once, animate one light afterwards.
- Steps: View Layer Properties > Light Groups, add "fire1" and "fire2". For each light: Object Properties > Shading > Light Group (it is under Object, not Light). Render. In
  the Compositor the Render Layers node now has Combined_fire1 and Combined_fire2. Mix node: image, the fire pass second, Factor = the other pass; between them
  a Brightness/Contrast node (Bright 50, Convert Premultiplied on). Keyframe Bright, then Graph Editor > Modifiers > Noise, Strength about 250 for flicker.
- Principle: each light gets its own pass, so you brighten or flicker it without re-rendering the slow image.
- Other tools: Fusion or After Effects can do the same from separate light passes.
- Pitfall or use when: EEVEE also supports light groups in current versions (untested). Source value check: 3.2 introduced them.

**Night lighting recipe**: colour contrast and softness, with faked light where reality would be too dark.
- Steps: no world light at first; add a night HDRI at Strength 1. Add a very large Area light from the moon direction (frame: purple, Power 375000 W, Size 1 m scaled huge for soft shadows).
  A moon that does not glow gets a Point light in front of it. Palette: light blue, cyan, dark blue, purple, a little pink, with one opposite accent in orange. Sun for top fill: blue,
  very high Strength, Angle 25 to 50 degrees (heard). Cookie for clouds: a big plane, Image Texture (grunge) > Color Ramp (crushed) > Principled Alpha, placed in front of the sun.
  Characters get warmer spot lights because the huge soft lights are too weak; torches and lamps are a Point or Spot light parented to the object, power above realistic. Little orange Points scattered around add contrast.
- Principle: night is colour contrast plus soft light; cheat the power.
- Other tools: light cookie in Unreal and Unity; a soft sun is a large area light in any engine.

**Cozy interior stack**: HDRI, window sun, flag, hidden warm practicals, shafts, dust, DOF, grain. (heard, one volume frame)
- Steps: HDRI only for ambient and reflections. Sun behind the window, Angle 5 to 10 degrees. Flag plane with a dirt texture to block spill. Practicals: bright, very warm Point lights hidden and enlarged so there is no harsh
  specular. Shafts: a cylinder fitted to the light with Principled Volume (pale gold, Density 1.0) into Volume output; faster: Emission into Volume with a noise group to break it up. Dust: particles with a small sphere or a geometry-nodes dust.
  Camera: strong soft DOF for a miniature feel, not overdone. Compositor: tiny Glare (Bloom), tiny Lens Distortion dispersion, 35 mm film grain mix.
- Principle: ambient and key first, then warm fill, then atmosphere.
- Pitfall or use when: Principled Volume is slow; EEVEE Next has no Bloom checkbox, use the Glare node.

**Soft focus and backlit sun for phone scans**: hide low-resolution photo scans.
- Steps: camera at 1080x1080, low angle. Camera data > Depth of Field on, Focus Object the subject, F-Stop 1.5 (default 2.8). Sun from behind, Strength about 10, slightly yellow, Angle 5 to 15 (25 for very soft); Area Strength 25 from the side, warm.
- Principle: soft focus hides scan detail loss; warm lights tie the subject to the scan.
