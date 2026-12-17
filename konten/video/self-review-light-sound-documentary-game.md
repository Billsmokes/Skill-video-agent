# Self-review faults: light, weather, sound, documentary, game

Detail for `self-review.md` in the visualize-in-3d skill. Read the main file's loop and "Every film" faults first, then the group here that matches what you built. The last entries under Game are generic scene faults that were filed there. Where an entry repeats a main-file rule (light cones, NaN/contrast, camera flights, unsupported loads), the case detail here is the point.

## Weather, light and water

Rain, water, beams, and scene faults filed with them (ground, carriers, axes, HDRI, floors, smoke). Beam, ending, contrast and camera-flight rules are in the main file.

- A beat about weather with no weather in the sky: a reroute card said "storm cell ahead" over clear clouds. Put the hazard on screen where the
  camera looks (a cumulonimbus tower with lightning lit from inside), and move it in frame as the vehicle avoids it.
- An avoidance where the obstacle moves instead of the vehicle: the storm slid aside while the plane held still in
  frame and the clouds stood still. Fix the obstacle in world
  space, turn and bank the vehicle against a camera that does not turn with it, and keep the ground or clouds
  scrolling so speed reads. Place the obstacle so it passes beside the vehicle inside the shot: r6 left the cell 13 km
  ahead on the turn side, so it barely moved in 4 s and the plane still looked headed into it.
- An object that appears with no visible mechanism: a dinner rose out of a console with no hatch or lift. Show the opening, the platform and the moving part before the object.
- A hand-off nobody sees: the meal vanished from the lift and reappeared on the robot, hidden under its head. Show the reach, the object moving across, and the
  carrier holding it in view on the way; frame the hand-off side-on or from above, not behind the carrier.
- A part that overhangs its housing: a lift hatch ran 9 cm past the console's end, so the sinking tray clipped the
  console face, and a lamp floated off the end. Check every opening
  and fixture against its housing's box.
- A cover under the body: a duvet thinner than the sleeper and set at mattress height sat inside her. Measure the body's top and put covers over it.
- A device that moves into a face: a tablet arm swung to the reader's head. Reach to the hands or
  lap, and put controls where the person can reach them (the reading light in the seatback ahead, tapped on).
- A beat moved in the cut keeps its old lighting: check a re-cut shot against the clock and time of day around it, and
  sample between lightning flashes as well as on them, since a flash hides a storm that is invisible the rest of the time.
- A feature shown as one on/off moment: the seat device only toggled a lamp. Show the control itself in use, with its values changing and the real thing answering.
- A camera inside a character: seats this close put an over-the-shoulder camera inside the head. Go first person and hide the head.
- An AI action people would not expect for the moment: for a sleeper the "air off her face" vent read as odd, and
  a body tilted against its reclining seat looked pushed up. Pick the
  action a real passenger knows (an eye mask, the seat, the shade, the light) and keep the body moving with the seat.
- Falling water drawn as opaque white sprites or a row of identical streaks. At phone size it reads as foam clumps or
  a barcode. Draw clear falling water as a thin, mostly transparent sheet that catches light on its edges.
  It turns white only where it breaks, and its width varies.
- Rain that falls as one uniform slant: every streak tilted by the same wind vector, same length and brightness. Keep
  rain near vertical, give each drop its own lean, speed, length and brightness, and let gusts move across the scene.

- Ground outside a building reading as a lit tan floor through a door. Point lights without shadows shine through walls, so the door lamp inside lit the alley. Give what lies outside a material that takes no lights, with its lamp pools painted into a light map, and check it with the door open.
- An item that moves before its carrier touches it, such as a bottle that slides over to a hook and then gets lifted. The carrier travels to the item, touches it, and the item is fixed to the carrier for its whole path. Set it down on its place instead of blending it there. Log the gap between the carrier and the item at each grip and each release; it must be about 0.
- A machine axis that jumps above its goal and comes back, or stops dead. Drive each axis with one planned move with acceleration and braking, pace it with the travel, and log height against time for each pick. Direction reversals between the start and the pick must be 0. A visual trick that changes a part's length to clear a view counts as this fault.
- A view placed relative to a unit that moves sideways, which sends the camera into the facing shelf, or a view where the unit's own frame hides the working part. Place it from the aisle's middle, choose its side from where the part will be, and look at the frames of each new take, since another unit in another aisle can fail where the last one passed.
- A moving part with nothing under it, such as a crossbar above the top of its masts. Compare the part's highest position with the real bounds of what holds it, and add a mount that goes down to the base.
- A black disc in a mirror or sky at night, or white blotches on glossy parts. The sun in an HDRI can overflow half float into Infinity. Load the HDRI as float and clamp its peak before the environment map is built.
- A wipe or paint trail that does not sit under the thing making it, or vanishes outside the room. A canvas texture has flipY on: check the canvas axis against the shader uv by shooting the trail under the robot, not by reading the number that says wiped.
- A floor plane or mirror that runs past the walls: seen from above it shows the sky around the building. Discard it outside the rooms, along with roof plant and posts that stand outside.
- A whole frame washed pale or milky. Split it into albedo, sky and sun before touching materials: pale roofs in a city
  film came from a solid coping box sitting on every roof like a lid, and a milky veil came from light shafts marched
  from the camera instead of from a distance.
- Smoke or steam that starts in mid air, or a plume with nothing under it. Crop each mouth at double size: every plume
  must start at a visible pipe, stack or vent, and all plumes lean the same way.

## Sound

Any film or app with audio.

- A jump scare nobody planned: a level jump of more than about 12 dB within a second, usually near silence before a hit.
  Print half-second levels of the final mix; do not trust a cue's own check, which passes because the hit is loud.
- Music that measures fine but nobody can hear: many cues keep the duck on and bury the bed. A median cue margin above
  about 12 dB means the music is too low.
- A generated recording asked for 3 s that is really 0.6 s of sound and then silence, while the picture keeps going.
  Measure each cue's level over time; a long action gets several recordings, not one stretched hope.
- A bright line on the mix sheet is not yet a fault: the spectrogram is log scale. Measure that band per stem first. A
  14 kHz line that looked like a whine was -68 dBFS, inside the music track.

- Loud, hissy foley on a gentle action, such as leaf-rustle recordings used for page turns. Keep paper foley soft and
  low-passed under the music, with few snaps, never louder than the beat it marks.
- Stacked sounds on one action, and "magic" stingers: a page turn with a creak, snaps, chimes and marimba at once.
  Use one sound per action, and no wind chimes or sparkle on a reveal.
- A rain bed that hisses, sounds dull or rings. A distant rain wash is a band of hiss, low-passing it sounds cheap,
  and offset copies of a mono bed comb-filter into a ringing room. Pick a close recording whose energy sits mostly
  at 250 Hz to 4 kHz at a steady level, measure its band shares before mixing, and keep it quiet under the cues.
- Sound tails that read as reverb in fast stretches (a howling wind bed, a clank left ringing, a thunder with a long
  fade) and a low tone under the whole film (a bed whose loudest band sits at 80-250 Hz). Keep wind thin, cut one-shots
  to their dry attack, drop ambience with no picture event, high-pass rain near 500 Hz and water near 150 Hz.
- A silent input: a click, wheel step, key press or drag in an app film with no sound on its frame. Check the
  recorder's input log against the cue list.
- An empty opening: a cold open with only a faint hum or room tone before the music starts. Viewers leave in the
  first seconds. Music plays from the first second; keep true silence for one punch line later in the film.
- A long gap between two music pieces: 7 s of room tone under a documentary punch line read as "empty, boring". Bridge with a drone or a pulse; true silence stays at 1 to 2 s.

## Documentary screens and evidence

Screen recordings, archive pages, documents, titles.

- A screen shown flat and still, filling the frame. Film it as an object: the plane at an angle, shallow depth of
  field on the action, a camera that pans with the cursor or typing and makes eased push-ins to close-ups. Typing, windows and cursor moves each get a sound.
- Evidence as flat frames on black: empty boxes with labels and a red strike read as slop. Put the
  papers, photos and objects on a lit desk in 3D, with close-ups and a moving camera.
- A close-up everywhere, or a push-in before the viewer has seen the whole. Show a plain screen straight on; when a close-up earns its place, hold the full view 1.5 to 2 s,
  then push in slowly with eased, continuous camera curves (no speed jumps between segments).
- The narration names a state the picture does not show: "headaches, nausea" over a child standing still. Act it out
  (posture, sway, hands to head, a slow double-vision blur) without gore.
- A title cut away before it is read. Let it land, hold still about 2 s,
  then move on with a camera move (a tilt down into the next scene) rather than a hard break.
- A paper or white flash frame between dark shots: one bright frame in a dark film reads as a glitch. Keep exits dark.
- A body that acts a symptom in silence: a headache, nausea or a nightmare acted with no breath, groan or cough
  under it. Give the figure its own voice sounds (no words).
- A title that only fades. Give it a short motion: assembling from slices, a light sweep, slow tracking, a break-up
  on exit.

## Game

A playable web game (`game.md`).

- A game balanced by feel: no bot playtest (idle, simple and good players, several seeds) with survival times against targets.
- A post about a game made from a render or a mock-up instead of a recording of the real build being played.

- Plants and trees floating above the ground. A typed
  base height (0.3 m for a shrub whose lowest vertex sits 0.575 m above its pivot) hung 36 bushes up to 83 cm in the
  air. Read each mesh's lowest point from the file the renderer loads, seat it on the lowest ground under its
  footprint (sample a ring, not the centre, on a slope), and measure every placed plant's gap in code before rendering.
  A seated base is not enough: a tree whose own branches droop into arcs that end in mid-air (Poly Haven
  tree_small_02, tips about 1.6 m up even in the scan) still reads as floating wood. Pick trees whose every part ends in the crown or the ground, and look at the trees in a rendered frame, not
  only at the placement numbers.
- A building that reads unfinished: walls cut low so the camera sees in. A real building has every wall. Glass partitions are not the answer in a real-time renderer: at low opacity
  the panes vanish and the frames read as a cage with no walls. Build inner walls as
  plaster with windows and framed doors, and give the glass a tint and reflection that show in the frame.
- A body through its seat: a robot wider than the armrest gap sits with the arms through its sides. Measure the gap
  between armrests against the body's width and use armless chairs when it does not fit.
- Screens with fake code or stretched letters. When the film is about agents writing code, the monitors show the real
  tool's session (prompt, tool calls, a diff with line numbers, a test run) with real code, sharp enough to read in the
  close shot. Measure the screen's size against its UV span and draw the texture at the screen's aspect: a square
  texture on a 0.535 x 0.29 m panel stretched every letter about 2 times sideways.
- Sound that is loud and soft-toned for machines: robot steps and seats with wooden creaks over a calm track. Robots
  get mechanical sounds (servo whir, metal steps, a latch), kept under the music's level, and the track fits the
  subject (a bright "innovation" piece for a working tech office).
