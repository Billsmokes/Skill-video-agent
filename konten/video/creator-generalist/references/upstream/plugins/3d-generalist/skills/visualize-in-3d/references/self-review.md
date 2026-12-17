# Self-review loop

<!-- skill-navigation:start -->
## Reading Map

- [Self-review loop](#self-review-loop)
- [Each round](#each-round)
- [Generic faults](#generic-faults)
- [Growing the lists](#growing-the-lists)
- [Previews and the final render](#previews-and-the-final-render)
- [Detail Files](#detail-files)
<!-- skill-navigation:end -->

Every pass that produces something to watch (an app, a film, a documentary, an action short) runs this loop
itself before it reports. Run up to three rounds. The goal is that the main session and the user find nothing a
measurement or a look at the frames could have found.

## Each round

1. **Measure.** Copy `{{SKILL_DIR}}/scripts/frame-guard.js` into the project. In the frame function, log
   `measureSubjects` for each thing the viewer must follow (actors, the selected unit, a moving vehicle, a
   figure). List smoke, steam, beams, captions and panels that can cover them as occluders. After a fast draft
   render, run `findFaults` and fix every fault outside an `allowed` window (a planned exit, a cut to another place).
2. **Look.** Render a fast preview (half size, 30 fps, no motion-blur subframes) and make timestamped frame sheets:
   `bash {{SKILL_DIR}}/scripts/contact-sheet.sh <film> <sheet folder> 4` (frames per second: 4 for action, 1 for a
   slow documentary). Look at every sheet in order, then at full-size stills of each peak moment (a hit, a reveal, a
   click result, the last shot), cut with `ffmpeg -ss <time> -i <film> -frames:v 1 <png>`. An app also gets
   screenshots at the real window size.
3. **Judge.** Check the film against the plan file (a viewer reads every beat or feature it promises at phone size,
   without a caption), the fault list of the mode (`film.md` Checks, `action.md` Faults seen, `brief.md` checks),
   and the generic faults below.
4. **Write and fix.** Write the round's findings to `notes/review-<n>.md` with times, fix them, and render again.
   Stop when a round finds nothing new. Report the remaining gaps honestly.

## Generic faults

Read "Every film" always, then only the groups that match what you built. Camera and books are below; apps, motion,
vehicles, weather/light/water, sound, documentary and game are in the detail files at the end.

### Every film

- A model breaks into scattered shards after mesh decimation while its code is unchanged. Shoot every decimated
  model and compare it with the original; if a code revert does not fix it, restore the original file first (a
  scissor lift at ratio 0.05 came out as loose plates and floating debris, and a worker hunted it in the code).
  Also check the decimation target or re-export is not bigger than the original compressed file (the same lift
  grew from 11 MB to 32 MB, without meshopt).
- Whole frames go dark in a repeatable run while camera pose and sim are valid: a few NaN pixels spread by a bloom
  or AO blur. Render that frame with the composer off and read the scene buffer for non-finite values. In one port
  film the source was zero-length vertex normals in the glbs, NaN only when lit; repair them on load instead of
  clamping the blur. Guard shaders the same way (`pow` of a negative, `normalize` of zero).
- Corners and far walls turn white, or a dark scene breaks into hard white/black shapes with speckle, while the
  raw HDR image is clean: a contrast post effect pushes near-black below zero and the next effect (or the sRGB
  encode, via NaN) turns it bright. Remove `BrightnessContrastEffect`, clamp to zero after every grade step, read
  the raw target for NaN and negatives before blaming lights or materials, and grade with lights and tone mapping.
  Test by screenshot; `readPixels` reads the wrong framebuffer behind a composer. A dark clear colour shows this
  as a whole white background.
- A framing number measured by a separate still script while the film's own path moves the camera differently (a
  V8 measured 271 px on stills and never appeared in the film, because a car click turned on follow). Measure on
  frames from the film's own path.
- Physical realism, on consecutive frames as well as stills: an object with no support, a load lifted with no
  contact or carrier (a forklift raising a beam), a warning light floating in air, an effect no physics would
  make, a tool tip off the tube it works on (measure tip to surface in mm), a vehicle too big for its room (measure it against the door and a person in the same frame, using the real
  dimensions). For every moving load and prop above the floor, name what holds it and show that contact in frame:
  forks under the beam, a pole or wall bracket under the lamp. No named support is a fault.
- Light shown as a visible cone, beam mesh, glowing rod or state icon in the air. Light reads through what it
  falls on: a pool on the floor and objects that change as it arrives; any visible cone edge, flat fill or hard
  tip is a fault. A small practical light (an EXIT sign) gets
  a glow on wall and floor, not a volumetric beam; state goes on a lamp mounted on the machine or a post that
  stands on something. But removing a cone with nothing in its place is also a fault: a working beam stays visible
  as one thin soft ray fading with distance and toward its edge, drawn from the lens, landing on a line that moves
  on the thing it scans, with faint haze and a little hand drift if held.
- A light with no source on screen: a soft lamp added to lift a dim subject, or a point light offset 1.5 m off a
  wall fitting. Move a real fitting so it lights the subject and aim it, with a shadow.
- A beacon, lamp, tow bar or other mount placed by a typed-in height or position beside a model, not read from
  it: a robot beacon at a fixed y floated next to its mast and hid in stills where the mast overlapped it; a lamp
  and tow bar hung in air because the robot was a flat base with two side racks; a stock mop stood upright
  touching nothing. Read the mount point from the model's vertices, turn it with the unit's heading, check part
  bounds at the mount height (the body may be open there), then crop a frame.
- A strip laid behind a vehicle whose end drifts away from it: position by a curve's parameter and draw by arc
  length disagree on an ellipse (the boom's end ran ahead of its robot). Resample the path evenly by length, and
  give the strip a source on the vehicle (a reel that shrinks).
- A camera flown in a straight line between shots, through objects, or kinking mid-flight. Fly a smooth curve
  that rises above the tallest object between two low views, arcs around units in the middle of the room, and
  eases with a quintic from the present velocity and acceleration. Log the distance from the camera to every mesh
  box (instances included) each frame, between shots too, with a no-draw dry run; any frame inside a box, or under
  0.25 m, is a fault. Also measure speed, per-frame acceleration, look rate and the turn over a 1 s window, which
  sees a stop-and-reverse a frame-to-frame angle skips (one flight had 373 mm clearance yet a 146 degree turn over
  1 s, 9.3 m/s and a 29 m/s2 jolt at each end). Do not run a flight through OrbitControls: its polar limit kicked
  the camera sideways at 47 m/s. Trail a moving unit through one filter in flight and after it, so landing makes
  no corner.
- A bright streak on a floor or a spark on steel near a fire, in no reflection any viewer expects. A flame's point
  light glints on anything polished, and a model's roughness map can keep a surface polished after its `roughness`
  value is raised. Drop the map on walls and slabs, and keep mirror reflection to the wet patch.
- Moving parts clip into static ones: a vehicle or rail through a tool, a support post through a machine, OHT legs
  sunk through tool roofs. Measure clearance in code from the model bounds and require it above zero before
  looking at frames; check a vehicle and its load against every prop on each frame.
- A refine or remake is shown before it stands next to the old film, frame against frame at the same moments.
  Better parts do not count if the whole film reads worse.
- "More realistic" came out as dirt: blotchy tiled ground filling the frame, stains on skin, grey gloom,
  over-reflective glass. Realism comes from shape, clean light and soft shadows; keep the stage calm and bright
  unless the subject asks otherwise.
- The camera hides what the step is about: a lowered flap seen from above and ahead sits behind the wing and only
  its track fairings show, as spikes. Film a moving part from the side where it moves into view.
- The subject the viewer follows leaves the frame or shrinks under about 40 pixels tall, or an effect or panel
  covers it for more than 0.3 s.
- A colour, material or texture breaks for a few frames (a flat tint, a missing texture, z-fighting flicker where
  two surfaces share a plane). Keep ground below every floor under the footprint, stop each wall at the face of
  the wall it meets, and lift overlapping caps a few millimetres.
- An action or change happens off camera, or too fast to read at playback speed; motion (effects, impacts, camera
  moves) too small to read on a phone.
- The ending is small, far away, covered, or cuts on the climax (a film stopped 3 s after touchdown). Let the
  action finish and settle (rollout to a stop, a held beat), then the end title where it does not cover the
  subject. No result card or toasts over a last beat that should end on the world itself; end on the simulation
  unless the plan asks for a card.
- Programmer art: a placeholder box, a default material or a model from memory where a real one belongs.
- Stale outputs: sheets or stills older than the film they claim to show.
- Ghost copies of the whole frame: a camera shake or jump that differs between the motion-blur subframes of one
  frame. Camera offsets are set once per output frame.
- A colour cast added by the encode grade: compare one raw render frame with the same frame of the encoded film.
  Run `eq` and `vignette` on YUV and the blend on gbrp; an `eq` on gbrp frames before a screen blend turned a
  whole film purple.
- A beat renders empty or wrong only when the render runs into it from the beat before. The cause is state
  (opacity, visibility, near plane) set inside one beat's branch and never reset: a vanished cabinet stayed
  invisible through the next shot. Reset such state on every frame. After any partial re-render, sheet the whole
  film at 1 fps before sending, not just the spans you changed.
- An image-reading subagent's report that says "fine" is not a pass. When the user has already named a fault, open
  the frame yourself and look for exactly that fault before sending anything back.

### Camera and framing

Any shot with a moving camera; the flight rules are in "Every film" above.

- A symbol in the frame centre: an emblem at the vanishing point, or wall parts that line up into a cross. A
  statue's raised arm can also read as a salute. Check every documentary shot about a regime for these.
- A close shot from inside the subject's own clutter: tall dark parts (pylons, racks, masts) fill the frame and
  nothing reads as one object. Pull back until each part has space around it. In an app film, shrink the dashboard
  so the world fills most of the frame.

### Books and illustrated plates

Pop-up books, cutaway plates, painted textures.

- A pop-up page that reads as a greeting card: one flat cut-out on one plane in front of a wall of text. A pop-up
  needs depth layers at different distances, box folds with volume and a scenic backdrop; its layers rise in a
  staggered order and shadow each other.
- Stiff programmer drawing on painted textures: straight strokes, hard polygon edges, flat fills. Illustrated art
  needs curved, tapered ink lines, soft washes and organic shapes.
- Close-ups that go soft or show only part of the detail. Paint each texture at 1.5 times the texels of the closest
  shot, and draw text at that size. Use maximum anisotropy and frame the whole detail.

## Growing the lists

When the user or the main session finds a fault this loop missed, add it to the matching mode's fault list in the
same turn, with the case. Add it to the generic faults when it can happen in any mode: "Every film" above, or
the matching group in a detail file.

## Previews and the final render

Show the user fast previews while the cut is still changing: half size, 30 fps, no motion-blur subframes. Run the
full final render (full size, subframes, master and web copy) only after the user approves the cut.

## Detail Files

- `~/workspace/custom-skills/video/self-review-apps-motion-vehicles.md` — Apps and UI (clicks, trails, HUD, cut views, flights), Motion and physics (contacts, grips and arm ranges, creatures, seated figures), and Vehicles, roads and terrain. Open it with `muse.read` when the build is an interactive app or dashboard film, anything walks, crawls, drives or is simulated, or it is a built place with traffic and ground.
- `~/workspace/custom-skills/video/self-review-light-sound-documentary-game.md` — Weather, light and water (beams, rain, hand-offs, HDRI and floor faults), Sound, Documentary screens and evidence, and Game (bot playtests, plus generic scene faults filed there: floating plants, unfinished buildings, fake screens). Open it with `muse.read` when the build has weather, water or beams, any audio, screen/archive/document shots, or is a playable web game.
