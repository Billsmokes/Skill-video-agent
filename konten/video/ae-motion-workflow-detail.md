# After Effects workflow — shortcuts, hygiene, preferences, passes, tips

Detail for `after-effects-motion-design.md`. Open when setting up a project, hunting a shortcut the
main hotkey table does not list, planning storyboard/approval passes, or reading the remaining tips. Windows keys; use Cmd
for Ctrl and Option for Alt on a Mac. Check labels: `verified [frame]` read from a frame, `heard`
narration only.

## Lesser-known shortcuts

- Right-click > Invert Selection. While drawing a mask, type the mode letter: N none, A add,
  S subtract, I intersect, L lighten, D darken, F difference. Hold Space to reposition while drawing
  a shape. Ctrl + scroll in the expression editor enlarges text; in the expression editor Ctrl+D
  duplicates the line and Tab indents.
- Double-click a tool to reset it (selection tool resets scale, rotation tool rotation, Pan Behind
  the anchor point). Hold a tool's key (W for rotation) to use it temporarily. Right-click a layer >
  Select Children. Ctrl+Shift+E removes all effects from selected layers (a caption reading
  Ctrl+Shift+E was Ctrl+Shift+D, split layer, misheard).
- Ctrl+` shows all properties, so Ctrl+A then Ctrl+` collapses all. Ctrl+Alt+Shift+N: new folder in
  Project. Alt-click two keyframes shows the duration in the Info panel.
- From the 50 tips: Tilde `~` over a panel toggles full screen; Tab shows the Mini-Flowchart; lock a
  Comp viewer to see a pre-comp in a split view (Viewer Lock); View > Snap to Guides; right-click
  work area > Trim Comp to Work Area; Region of Interest then Composition > Crop Comp to Region of
  Interest; Keyframe Assistant > Sequence Layers to stagger; Keyframe Assistant > Time-Reverse
  Keyframes; Alt-drag the first or last key to scale the selection of keys keeping proportions;
  Time > Time Stretch (50% twice as fast); Layer > Transform > Auto-Orient > Orient Along Path;
  Alt + drag a project item onto a layer to replace it and keep animation; Reveal in Composition /
  Project / Explorer; numbers 1-9 set layer opacity with the Move tool; Ctrl-click a twirl-down
  arrow opens all children; Shift while dragging the Z arrow moves 10x faster; Shift while dragging
  a keyframe point restricts movement to one axis; Title/Action Safe grid gives a centre crosshair.

## Project hygiene and structure

- Folders `00. Precomps`, `01. Assets`, `02. Comps` (number prefixes sort). Rename layers, colour-code
  with Labels (matte layers purple, lightning yellow, shadows red), name the top adjustment layer
  `Effects`. Label every layer: it costs seconds and saves hours.
- New comp 1920x1080 at 24 fps; make the comp longer than the shot (a 5 s comp for a 1 s shot) and
  trim later.
- Put effects on an adjustment layer at the top so footage underneath can be swapped. Put the effect
  source in a pre-comp (one comp per shot, one per colour when a texture needs Preserve Underlying
  Transparency) so changes update every copy; duplicate the pre-comp in the Project panel to get
  Lightning 2 and 3.
- Import an Illustrator file as Composition (Retain Layer Sizes), not Footage, so layers survive;
  Overlord (paid) pushes Illustrator shapes in as shape layers.
- Put the style frame on the top layer of the shot comp so one click toggles reference against the build.
- Save workspaces (Window > Workspace > Save as New Workspace); a screen recording workspace with a
  keystroke overlay helps tutorials.
- Check: verified [11 frame 00:50 folders; whFa 235 s workspace tabs; geBX 1:00 and 7:35 project layout].

## Preferences and fixes

- Edit > Preferences > General (Mac: After Effects > Settings): Default Spatial Interpolation to
  Linear; Center Anchor Point in New Shape Layers; Enable Home Screen unchecked; Auto-Save every
  5 to 10 minutes (default 20), Maximum Project Versions 15 (default 5). Check: verified
  [whFa 100 s list]; Auto-Save values heard.
- Edit > Purge > All Memory and Disk Cache; File > Dependencies > Remove Unused Footage, Reduce
  Project, Collect Files. A corrupt project imports into a new project.
- The "20 Quick Fixes" list: Tool Creates Mask vs shape (pen tool option); Toggle Mask and Shape Path
  Visibility; show hidden timeline columns with the three bottom-left icons; Shy layers with the
  Hide Shy icon; double-click footage opens the Footage panel; Continuously Rasterize for vectors
  and for both layers of Set Matte; edit vertices (double click, click away to deselect); gradient
  fill bar returns by selecting the fill; Set Matte size mismatch; space bar not playing (swap audio
  output device in Audio Hardware, then back); PNG sequence import unticked; front view vs Active Camera.
- Hardware per the notes: CPU matters most, more cores help little, GPU not worth the cost, RAM for
  previews, SSD (heard).
- Check: heard; list names verified [3neS 40 s Project panel list].
- Hotkeys in the main file: verified [jFbR 55:50 render frame; Alt+S key overlays at rsW4 01:45];
  the rest heard across the videos, verified only as UI states, so check on your build.
- Render settings in the main file: verified [jFbR 55:50 settings dialog; 3neS 450 s Output Module
  AVI Lossless, 462 s ProRes list; whFa 380 s templates]; file sizes heard.

## Passes, storyboard and reference

- Work coarse to fine: blocking or animatic first, details last, ease everything at the end (select
  all, ease once). Do animation approval before texture work. Send blocking to the client early. Do
  not animate what the client does not need.
- Storyboard in three passes: thumbnail (for you), board (refined for the client), style frame
  (final look). Start on paper, draw alternatives (three transition thumbnails), be detailed in
  black-and-white line close to the final design, add written descriptions per frame; share by link,
  PDF or PNG. Free board tools: Miro, Excalidraw, Penpot, Krita or Grease Pencil, PureRef (untested).
- Reference-first moodboard: write down what makes each reference work ("The Eyes!", "Match
  Lighting"). Search tricks: "cover" or "vintage" widens image searches; Pinterest related images;
  slow-motion clips on YouTube, art footage on Vimeo; step frame by frame (Shift+arrow on Vimeo) and
  read the shape of the event (a flash is a fast peak then a decay, not an even fade).
- Eight habits to stop: motion blur on for 2D motion graphics, overstuffed scenes, a messy Project
  panel, one huge comp, easing plugins in place of the Graph Editor, eyeballing centre (use the
  Align panel set to Composition), Puppet Pin beyond subtle motion, skipping passes.
- Pick music before animating to hit timings. Prove a risky look with a rough test before committing weeks.
- Check: verified [KfX6 04:45 to 12:00 boards; 4OL9 3:10 to 11:30 board; LKlX 0:20 and 3:20];
  claims heard.

## Tips and tricks (remaining)

Merged from every video; each keeps one line. The most-used tips are in the main file.

- Both layers of Set Matte must be continuously rasterized. Mosaic averages colours: tick Sharp Colors and re-colour with CC Toner.
- Dissolve blend mode with a feathered mask gives grain that stays crisp when magnified.
- Closing an eye is about twice as fast as opening; the top lid moves more than the bottom; animate one limb, then duplicate and offset.
- Camera Lens Blur and other heavy effects: preview at half or one-third resolution and split layers so effects render only where needed.
- Hard-to-read text on footage: a soft drop shadow first, a frosted blur panel last. Framing low-resolution footage inside a frame makes it look deliberate.
- Moving one source shape shifts every hue of a kaleidoscope (cheap palette finder); pick colours from references that are ugly alone (anime stills); screen a light leak with an opacity floor at about 10%. Source: https://www.benmarriott.com/project-file-opt-in-170-fun
- Pre-rendered looping textures are reusable for life (render 5 to 10 s once); a free grain brush, scanned ink and paper loops are in the resources detail file.
- Efficiency versus result: sometimes hack a few shape layers for a few frames; draw a path every few frames rather than a clever rig.
- Plugins are worth about a day-rate share: if a tool saves an hour a year it pays. Ben calls Motion v2 and Ease and Wizz easing helpers to avoid early.
