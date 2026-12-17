# Self-review faults: apps, motion, vehicles

Detail for `self-review.md` in the visualize-in-3d skill. Read the main file's loop and "Every film" faults first, then the group here that matches what you built. Where an entry repeats a main-file rule (support, light cones, camera flights, clipping), the case detail here is the point.

## Apps and UI

Interactive apps, dashboards and their films.

- A click mark that lands beside its target. Project the target's world position to the screen on the click frame, and put the mark on that point. Check small targets at full size.

- The film spends its time dragging the time scrubber. Allow one short drag at most; the cursor works inside the world: hover, click a machine, follow a unit.
- A moving unit gives no sign of where it is going, or a machine's state cannot be read at a glance. Draw each unit's path along its real route, and give running, idle and fault marks of different shapes, all from sim state.
- Trails drawn as every unit's whole route at once, all one colour: a tangle no one can follow (ATC round 5, about 180 km of line per frame). Draw a time window around each unit that grows in when the unit appears: the next minute or so ahead as a bold solid line, the part just travelled as a thin dim dashed line, one distinct colour per unit, and the unit's name written along its own line (kept upright, never over another label or a panel). Many small units such as apron vehicles get only a short line ahead.
- Trail labels and colours that pass on paper and fail on screen (ATC round 6): a label drawn on a 2D canvas showed through the tower glass, a label on a climb-out floated in the sky, and nine colours for 13 aircraft on the field gave the two subjects sharing the runway the same green. Count the units present at once and give the palette at least that many colours, give units that appear one after another far hues, put labels on ground lines first, and skip a label whose anchor a solid hides from the camera.
- Hand-drawn icons for known things (departure, arrival, alert) that read as blobs at panel size (they looked like slime). Use a real glyph from an open icon set (Material Symbols, Lucide) and check it at its real pixel size.
- A stretch of more than about 2 s where the cursor and camera hold still while the script waits for the sim. Speed it up in the edit or wait before recording starts.
- A sound cue for an event that is off screen. A sim's event log covers the whole site, so check each cue against the frame at its time.
- A close-up that lands after the action it came for. Trigger the click on the sim's work (first stroke laid, tool on the surface), not on the phase starting, and start it from a pick test so a click on a target behind a moving unit does not select the unit (Paint Studio t1: three wrong selections, knife close-up on nothing).
- Two materials from one patch function look identical: three.js shares a program when `onBeforeCompile` source matches, so a variant silently renders the first one's shader. Give variants a `customProgramCacheKey` (Paint Studio: the wooden palette read flat brown for hours).
- A step that generates paid assets from a copied script: check the prompts it will send before running, since a text patch can miss on CRLF and generate the old subject (Paint Studio: 20 forklift sounds and 2 music tracks wasted).

- Too many controls on an interactive page: panels in several corners, labels on every object at once, controls over
  the subject. Use one dock at the bottom, one menu open at a time, and labels only for the current step. A phone card
  must leave the subject in view.
- A cut that leaves part of the scene standing: a custom ShaderMaterial ignores `clippingPlanes` unless its shaders
  include the clipping_planes chunks. Shoot every cut view and look for water, sky domes or effects left in front of
  the section.
- A surface that looks right headless and wrong in a real browser (a moat gone white from sky reflection). Check the
  published page in Chrome at the default hour before reporting.
- The main event is missing from the picture while the numbers say it happens: a flood stage that shows dry rooms
  with "46 cm" in the HUD. Shoot every stage and check that the event (water, fire, smoke) is drawn in every
  view, the section view included.
- A state that contradicts itself on screen: corridor lamps and bulbs still lit in a "Blackout" stage. Check every
  light source against the state that should switch it.
- A result or end card drawn translucent over a busy scene, so its text mixes with the rooms behind. A card with
  more than one line of text sits on an opaque surface.
- A cut-away neighbour faded with a coarse dither reads as a ghost polka-dot block. Fade it to a clean low alpha or
  cut it to stub height like the main building.
- A map layer toggle that draws nothing readable: thin world-width lines vanish at overview zoom. Shoot each layer at
  overview and close, and draw network overlays with screen-space width lines and moving particles.
- A time scrubber that moves the numbers but not the world. Show the data's real rhythm in the scene: quiet days empty,
  peaks packed, areas rising and falling at different times. Shoot a quiet, a normal and a peak position side by side;
  they must differ at a glance.
- A tool that misses what it works on. Blending poses joint by joint swings the end off its contact even when both poses are right. Log the end's distance from its target in millimetres on every frame of the film's own path, and hold the end on the target with the rig's own joints each frame.
- A spot light placed at a lamp's centre, shadowed by its own housing, so the room is lit but no pool lands. Start the light in front of the glass and check that the pool falls on the subject.
- A cross on the floor from a reflection blurred along two directions with a very bright point in it. Cap samples before the blur.
- A real place that reads as sci-fi or cluttered. Check against photos of the real place before shooting: real proportions, its own colour cues, fewer and
  larger elements, nothing decorative, readable at 1280x720.
- A film a stranger cannot read in two seconds. Small realistic people, identical stations repeated down the hall and a close camera hide the idea.
  Use big friendly units in the subject's own brand colours (a mascot-like bot for software), a different station
  design per role with a label sign, the links between stations drawn by their real volume, and open on the full
  overview.
- A click in a film that lands on the wrong thing or on nothing (the camera stayed on a forklift
  after clicks meant for a line and a dock, and another forklift's hit box caught a third). Read the selected unit after
  every scripted click and fail the take on a mismatch. Give the app a real way back to the overview for the cursor to use.
- A half-size draft that fails or misleads because the HUD is in fixed pixels (at half viewport a read-only strip sat on the click point and took the click, and the HUD looked twice its final size). Read-only panels get `pointer-events: none`; judge HUD size and overlap on a full-size frame.
- A click planned from a world point that is off screen or behind a unit with higher pick priority (five of eight clicks in the first dry run). Run the recorder once without saving frames, choose each click point from a grid over the unit's box by asking the app what it would pick there, and stop the take at the first mismatch instead of finding it after a long render.
- A close-up that lands on an idle unit or behind a prop (for example an empty belt, an empty dock, a forklift hidden by
  its rack). Give each kind of unit a view that shows its work, and search the seed for the pre-roll where each unit is
  busy on the second it is on screen, instead of hoping a live sim obliges.
- Work overlays left on after the work ends (route lines and markers on the floor at 08:00). Tie them to the same state the clock announces.
- A mechanism too thin to read (for example a carton on a rod, a scan arm crossing a chair back). Widen it to a real tray or rail and route it above the furniture. Check a crop before accepting a reader's "floating": both arms were attached.

## Motion and physics

Anything that walks, crawls, drives or is simulated.

- An item that moves by itself to the gripper before the pick. The gripper travels to the item and touches it first, and the item then moves only while attached to a carrier.
- A lift or mast that overshoots and comes back: the item is level with the bar, but the bar jumps higher and slides back down. Plan one monotonic move to the pick height with acceleration and deceleration, and log height against time: a pick has 0 reversals before it reaches the item.
- A device sunk into the surface that holds it. Mount it the real way: its base touches the surface and its body stays outside.
- Spilled liquid that vanishes when the flow stops. Stop only the flow. Pools and trails stay, then dry or drain over time.
- A seeded sim that plays a different night in Node and in the browser, so a shot plan misses. A sort with a random comparator gives a different order in each engine. Shuffle with a seeded Fisher-Yates, and run the same night in Node and Chromium once to compare.

- A thin object resting on a surface that sinks into it or z-fights: a curled sheet of paper whose middle passes
  through the desk read as see-through. Run the contact check (`measureContacts` in
  `scripts/frame-guard.js`) on every frame for each object that rests on another; a vertex below the surface or
  within the z-fight gap is a fault.
- A character merged with what it lies on or under: a body sunk into a mattress and a sheet passing through it. Lay the body on the surface with the contact check (sample the
  skinned vertices), and drape a blanket over it by shrink-wrapping a cloth grid onto the body and mattress with a
  small offset, never a fixed shape that intersects.
- A change the viewer cannot read: an empty corner meant to say "the machine vanished" looked like "the machine was
  smashed". Show the before and the after in the same framing, so the change itself is on screen.

- A transition clip played on loop: a "sit" clip that is really the sit-down motion stands people up and sits them
  down every cycle. Check each clip's first and last root pose; a clip that ends in a different pose plays once and
  holds its last frame, or the model gets a separate held pose.
- A legless body that wiggles on a clock: a time-based wiggle on a follow-the-leader spine reads as flapping. Push side to side in proportion to speed (a serpenoid path driven by distance travelled), with no sideways slip and no motion at rest.
- A creature that goes through objects or moves in lockstep with its neighbours: bodies must follow the head's path, climb objects and each other with capped layering, and carry seeded per-creature randomness (wavelength, amplitude, speed, hesitation).
- A propeller or wheel that looks still in the film.
  A two-blade rotor that steps near 90 degrees per frame aliases to frozen. Spin it at 25-35 degrees per frame, add a
  faint blur disc, and make the blades thick and light enough to read at phone size.
- Flying units that pass low over signs and stations and cover them. Rise vertically, cruise above the
  tallest object, and descend vertically into an open spot. Paint station names on the floor like the belt labels
  instead of on floating sign cards, and keep landing spots off that text.
- A figure that glitches while it reaches. A solver that answers each frame on its
  own can land on another pose in the next frame. Bake its answers, hold and smooth them, play them back by time, and fail the
  render on travel per frame (above about 12 cm for the pelvis or 22 cm for a hand at 30 fps). Also smooth facing across a path's corners.
- A hand that floats near what it holds. Every hold, pull or
  turn gets a socket on the prop, a contact on the hand, two-bone IK and a registered grip: `registerGrip` / `measureGrips`
  in `scripts/frame-guard.js` fail the render above 1 cm. Then look at the shot: an arm that cannot reach makes the body lunge.
  Measure the torso against the prop per frame too: every grip passed while the reach solver walked a chest 17 cm into a cabinet. Use the
  hand on the prop's side, and read a solver's largest reach: a value at its cap means it failed. A held prop rides the hand (`carryProp` in
  `scripts/human-arm.js`); only rails or a slot may lead it until it clears them. Hold things upright in the fist, palm on the long side.
- A hand that touches but is bent like no hand can bend: the grip took its whole rotation from the prop, wrist at 149 degrees, and the palm axis had been
  written backwards. `scripts/human-arm.js`: read the palm axis off the finger bones (where they curl, where the thumb sits) and never
  assume it. A socket says only what the contact fixes (palm normal on a face, thumb side along an edge); the hand takes the rest
  from the forearm and is clamped to the comfortable range. `keepArmInRange` is the last stop on every posed arm, stock clips too.
  Fail the render on the anatomical range: elbow 0-145, pronation 80, supination 85, wrist flexion 80, extension 70, radial 20,
  ulnar 30. `scripts/arm-audit.mjs` lists every fault in a film without capturing. Look at each grip with a lit close camera,
  because a black figure hides this. Ask what holds the prop up: a palm on one side of a box holds nothing, so wrap an edge, or
  put fingers behind and the thumb in front. And which side of a door or panel the body is on before choosing push or pull.
- Props that collide by keyframe (a book shutting through its cover). Bake a rigid-body sim in Blender and play the
  transforms back by time, with a per-frame gap probe; the film stays in three.js.
- Units that stand still while idle or working. Give each role its own readable work loop with the station's prop (typing, page turns,
  scanning with a magnifier), idle fidgets out of sync (bounce, look around, turn to a neighbour), and a small payoff
  when a task ends. Moving units also leave a path trail, flights included.
- A seated character offset from the seat: Blocky passengers sat 0.26 m back, their torsos inside the seatback. Measure the seated body against the cushion and
  the backrest's front face, not the seat's bounding box, which includes the seatback and tray.
- A recline that turns the whole part: rotating the whole seat about the floor tipped it forward. Split the moving piece (the backrest out of a one-mesh seat, by triangle position) and
  hinge it where it meets the fixed part; check the hinge angle's sign on a still.
- A soft chain built from dozens of tiny rigid physics links: it is unstable (in Unreal Chaos, links of about 2 cm exploded on the first tick and force-driven chains flew apart). Drive the motion kinematically and use physics only for contact.

## Vehicles, roads and terrain

Built places, traffic, ground.

- A vehicle that corners with its front wheels straight, stutters through a turn, or drives backwards when the real one would not. Research how the real vehicle and operation run first. Measure heading against velocity, steering angle against path curvature, wheel rotation against distance and frame-to-frame jumps.

- A town or site with no streets: houses and cars standing on grass because the layout had lots but no road graph.
  Every built place gets its circulation first (roads with curbs, sidewalks and lane paint, driveways, yard paths),
  and every vehicle drives on it.
- A vehicle that could not do what the story asks: a quadcopter docking with an airliner at cruise. Check speed, range and size against the real class before modelling;
  a 900 km/h rendezvous needs a fixed-wing drone that matches speed and a capture rig.
- A vehicle that pops between cuts: the drone rose straight out of the bay across a cut. Drive arrivals and departures on one continuous clock across the cut, and let a departing vehicle
  leave the frame fully before the next shot.
- Vehicles that ignore the ground and the road: a car keeps its flat height and yaw on a hill, so it sinks into the
  slope going up and floats going down, or points off the lane. Sample the ground under the front and rear axles every
  frame, set height and pitch from them (and roll from both sides), yaw from the lane tangent, wheels spinning with
  distance; check the gap at each wheel on the steepest road (under 5 cm). A site also needs believable traffic
  density for its size, not a handful of cars.
- Bare ground in the frame: neighbours cut low so the subject stays visible leave a flat empty field behind them.
  Put a next row of full-height buildings behind the subject (behind it as seen from the camera, so it hides
  nothing) with facades turned toward the camera, never plain rear walls, then low plots out to the distance fade.
- Dark puddle ellipses scattered on grass read as holes, and street-lamp light pools drawn as huge orange discs.
  Puddles only on paving, few and sky-reflective; a lamp pool about the lamp's height in radius.
