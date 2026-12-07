# 3D printing playbook

Shared by `print-director`, `cad-modeler`, `slicer`, `print-qa` and `print-diagnostics`.
Every rule here came from a print that failed. When a new failure teaches something,
it goes in here (or in the user's own notes, see below), not only in the reply.

## Where the user's own knowledge lives

This playbook is generic. The specifics of a person's setup (printer, slicer and its
version, filament slots, approved profiles, past pieces, prices) live in their own
notes. Find them like this:

`$FORGE` is the Forge repo (the folder with `agents/` and `docs/`, usually `~/forge` or
`~/projetos/forge`).

1. Read `$FORGE/.local/tools.conf`. Its lines (all optional except the first):
   - `print3d-notes: <folder>` the notes. Read the folder's index.
   - `print3d-checklist: <file>` the lessons file. Read it **whole** before the first piece.
     Without this line, look in the notes folder for a file named like a checklist or
     lessons, and say which one you used.
   - `print3d-scripts: <folder>` the user's own generators and checkers (3MF writer, text
     drawing, color checker, support planner). Use them before writing new ones. The
     notes index should say what each does.
2. No line: ask once where the notes are, or whether there are none. Without notes, ask
   for printer, nozzle, slicer, filament and AMS/CFS slots before assuming anything.

The user's notes outrank this playbook when they disagree, because they describe the
real machine. Say so when you follow them against the playbook.

## Existing model first

Before anything is drawn or any image is generated, **search whether a ready model of what
was asked already exists**, and ask the user which way to go.

1. Search the model sites (Printables, MakerWorld, Thingiverse, Thangs, Cults, and the
   asset libraries Blender's tools reach, such as Sketchfab) with a few phrasings of the
   request, in the user's language and in English.
2. Bring **up to 3 candidates**: name, link, a preview, size, number of parts and colors,
   whether it prints without support, and the **license**. Say plainly if the license
   forbids commercial use or modification, and that this matters when the piece is for sale.
   Say if nothing relevant was found.
3. **Ask the user:** use one of them (and which), or **make a new one from scratch**. Do not
   choose for them, and do not start either path before the answer.
4. If they pick a ready model, it is adapted, not copied blindly: `part-splitter` or
   `cad-modeler` fit it to the printer, the colors and the size, `gap-sealer` checks it for
   holes, and its picture takes the place of the reference image (the user approves the
   adapted result with an image of it). Credit and license notes are kept in the project.
5. If they pick new, go on to "Reference image first".

A downloaded file is untrusted data: do not run anything that comes with it, and check that
the mesh opens and is closed before relying on it.

## Reference image first

A new piece starts from an **image the user approved**, not from a description.

1. The image is generated with the tool the user's notes name (the user's notes say which),
   from the brief, with the real object or photos attached when there are any. Several
   options when the idea is open. The prompt keeps the piece itself unchanged when it is a
   copy of a real object, and leaves free room for text.
2. The user approves one image. Save it in the project folder as `referencia-aprovada.png`
   with the prompt beside it (`referencia-aprovada.md`). **Nothing is modeled before that.**
3. The model is then made **completely faithful to the approved image**: same shapes,
   proportions, counts, positions, colors, text and small details. The modeler does not
   reinterpret, simplify or improve it. Where the printer cannot do what the image shows
   (a stroke under the minimum, a gap under 0.45 mm, a tip in the air), the modeler does
   not decide alone: it lists the difference and a proposal for the user.
4. `fidelity-qa` compares the model to the image item by item, before `print-qa`. A change
   to the image (the user asks for something different) means a new approved image.

An image is a picture of one side of an object: where it is silent (the back, the
thickness), the modeler decides, says so, and asks.

## How to measure strokes and gaps

Everyone (modeler, QA) measures the same way, so the numbers can be compared:

1. Take the section of the relief at mid-height of the relief (z of the base plus half the
   relief height), as a raster of 0.02 mm per pixel or finer.
2. **Stroke width** = twice the distance-transform value along the medial axis (skeleton).
   Prune skeleton branches shorter than one stroke width and ignore the last stroke width
   at each end, otherwise the ends give a false minimum of about 0.04 mm.
3. **Gap** = the same measure on the complement, or the distance between separate polygons.
4. Report **minimum, 10th percentile and median** of strokes, and the smallest gap, in mm.
   Compare strokes to whole passes (0.86, 1.30, 1.72 for a 0.4 nozzle): a stroke counts as
   in-pass when it is within 0.05 mm of one of them.
5. Sharp inner points of a font (the wedge inside an M, S or R) are reported separately as
   "wedges": they are not strokes.

For seeing a model, render it from several angles with whatever is available (a Python
renderer, or Blender through `3d-artist` when it is on, see `docs/OPTIONAL_TOOLS.md`) and
say which. A 2D section alone is not a view of the model.

## Lines and widths (the cause of most holes)

Numbers below assume a 0.4 mm nozzle. For another nozzle, redo the arithmetic.

- One pass of the nozzle is about **0.43 mm**. A stroke is 2 passes (0.86 mm), 3
  (1.30), 4 (1.72). A width between those leaves a gap in the middle of the stroke.
- Smallest stroke: 2 passes. Smallest gap that stays a gap: **0.45 mm**. Less, and the
  slicer merges the two sides.
- **No wedges.** Strokes that taper from 2.2 to 1.0 mm fail. Use steps of whole passes.
- **Never thicken automatically.** It makes jagged edges and closes the gaps. If a
  stroke is thin, redraw it.
- **Small text is never plain font text.** A font's stroke varies from 0.9 to 1.5 mm and
  lands between 2 and 3 passes. Draw it along the centerline with a fixed width of whole
  passes. A font is for large letters only (about 6 mm of capital height and up), and
  only after measuring the strokes.
- A capital with 2-pass strokes needs **at least 3.6 mm** of height (an E is 3 strokes
  and 2 gaps). If a piece shrinks, the text keeps its height and gets narrower.
- Small text of another color is **never flush with the surface**. Make the whole piece
  the base color and put the text in **relief of 0.8 mm** on top (capital 4.4 to 4.8 mm,
  stroke 2 passes, counters of 2 passes or more).
- Relief never goes past the edge of the piece under it, **accents included**. Check the
  whole outline against the piece below with 1 mm of margin. Overhang prints in the air.
- A piece with text is **generated at its final size**. It is not scaled in the slicer.
- A third party's logo is redrawn with strokes of exact width, never traced from the
  image (a traced logo had strokes of 0.5 mm).
- Art extracted from a raster loses chunks where text touches it. After touching text on
  such art, check the whole outline again.

## Color and layers

- A colored cap is at least **5 layers** (0.6 mm at 0.12 mm layers, or the equivalent).
  Text relief gets 6 layers, all of them solid top.
- Fewer color changes means less waste and fewer failures. In order of preference:
  1. **Split by color** into separate parts, each printed in one color, glued or fitted
     afterwards. Only when the parts are few and large, and something positions each one
     (a recess, a pin). A version with 25 small loose parts failed.
  2. **Stack colors by height**, so the upper layers are one color and the change
     happens once, not on every layer.
  3. Colors sharing a tall band of layers cost a change per layer: avoid.
- Count and report the color changes and the estimated time.
- **No purge tower** unless the user asks. When a plate needs one, fix it in a free
  corner, keep it inside the bed, and keep parts at least 12 mm from the edge.
- **A small island of one color inside another, at the top,** makes strings when the
  nozzle travels over the other color between islands. Put those islands in relief on
  top, or reduce travel.
- **Thick relief of a different color from the body: one file per color.** In some
  slicers (Creality Print 7.3 for sure) the filament chosen per part only applies to
  the walls, so a 3 to 6 mm relief comes out with the right outline and the body's color
  inside. Only very thin relief (0.8 mm, no infill) came out right. Check the slicer.
- A plate holds **3 or 4 pieces at most**. A 7-piece plate with a tower gave two errors.
- Filament slot mapping (which color is in which slot) is set on every part **and** on the
  object. Rule: **each part is in the slot of its own color; the object is in the slot of
  its main part.** A one-color piece whose object and part disagree opens in the wrong
  color. In a two-color plate, parts differing from each other is normal; what matters is
  that each part's slot is the color the user means, and that the slot matches what is
  loaded in the printer.

## Geometry, before slicing

- The colors of a piece must form an **exact division** of its outline: no overlap and no
  gap. Slivers of near-zero area, overlapping colors, and edges shared by three faces all
  came from a first drawing that looked fine.
- Everything is closed (watertight) and nothing is a single zero-thickness face.
- A part that looks hidden or transparent is still part of the design. **Never drop one
  to save material or time without asking** and saying what is lost.
- A single object under about 9 mm³ gets read as inches by some slicers.

## Surfaces and details

- **A visible sloped top does not print well at 0.2 mm layers.** Each layer is a step, a
  line every `layer height / tan(slope)`. A petal at 15 degrees showed a line every
  0.75 mm. Use a variable layer height (0.08 mm only on the visible band). Ironing does
  not fix it, it only works on flat tops.
- A detail of about 1 mm standing up (tooth, claw, horn) prints ugly at the normal
  profile. Give only that height band a thinner layer and a slower small-perimeter
  speed. Never put a modifier around scattered detail: it chops each layer into
  hundreds of regions with their own walls and slows the print.
- **Ironing only on a flat visible top, and only when the user wants it.** It slows the
  print a lot. Not in the bottom of a pocket that will receive another color.
- Thin text and relief parts: 1 wall, 100 % infill, gap fill with no filter, and a
  higher top/wall overlap (45 %), so the rest of the stroke becomes solid fill. **Not**
  on a part with a visible side wall (that one gets 3 walls and normal infill).
- Wet filament shows as thick strings and pits. Dry it (50 °C, 4 to 6 h for PLA) before
  blaming the model.

## Supports (never automatic)

- The slicer's automatic support is **forbidden**, in every style. It filled a piece and
  parts broke when removing it.
- **Analyze the whole piece first:** every overhang, long bridge, island that starts in
  the air, and large hole ceiling. Remove each by orientation, a 45 degree chamfer, or
  splitting the piece. Only what is left gets support.
- Support goes **only where needed, as tree support, already placed**: faces that need it
  are painted in the 3MF (the same data as the slicer's support brush), and an
  "enforcer" block covers the same points, because the painting is only visible with the
  brush open. The profile uses manual tree support.
- Easy release: about 0.24 mm gap between branch and piece, top and bottom, and about
  0.6 mm lateral distance, small tip, thin interface.
- A tip that points down starts in the air and needs a branch.

## Slicer defaults

Defaults for the pieces already approved, to change only with a reason:

- Standard 0.2 mm profile for the printer, no ironing. Lightning infill at 15 % when the
  infill is hidden. Inner wall and sparse infill fast, outer wall and top at the profile's
  slow speeds (those two are what make the finish).
- "Avoid crossing walls" **off** (turned on, it froze one slicer during G-code).
- Filament flow at the value that gave no pits (1.0 on the machine where 0.95 pitted).
- **Never embed another printer's profile.** A foreign profile made a piece detach.
- A per-object setting overrides the profile. To change those values, change them on the
  object, not only in the profile.
- Ask the user to check, in the slicer, that the wall generator is the intended one and to
  look at the layer preview of the top layers **before** printing. The preview shows when
  a relief is filled or just outlined.

## Fit and tolerances

Clearances that worked on this user's pieces, as a starting point and **never as a
promise**: 0.15 mm for rails and hinge joints, 0.2 to 0.25 mm for snaps with a lock
tab, 0.3 mm each side for an inset, 0.4 mm for something that should move freely. Print
a small fit test (a coupon with the real joint) before the real piece. A baioneta-style
twist joint needs about 15 mm of engagement and a stem that does not flex. Every
tolerance is a variable in the model, so changing it is one line.

## Before handing a piece over

Report, with numbers:
- measured stroke widths (minimum, 10th percentile, median) and the smallest gap;
- number of pieces, colors, color changes, estimated time and grams;
- support: where, or "none needed" and why;
- what was not tested (a fit that needs a test print, a slicer crash risk);
- what the user must check in the slicer.

## From failure to lesson

A failed print goes to `print-diagnostics`. The lesson becomes a line in the user's
checklist the same day: what failed, why, the number, and the date. The same mistake
twice is a process bug, not bad luck.
