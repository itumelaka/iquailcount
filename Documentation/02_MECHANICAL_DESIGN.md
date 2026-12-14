# Mechanical design V0.1 — concept and CAD brief

Status: PROPOSED / not validated. No fixed animal-contact dimensions are approved.

## Functional layout
Input holding tray -> controlled voluntary passage / optional conveyor concept -> illuminated overhead camera counting zone + optical A/B sensors -> level receiving tray. Operator has continuous visibility and immediate safe access. Keep all electronics isolated from wet cleaning and animal contact.

## Modules and deliverables
| ID | Module | Initial deliverable |
|---|---|---|
| M01 | Passive counting tray | Smooth removable liner, rounded walls, overhead imaging area |
| M02 | Modular channel | Openable, adjustable-width test fixture, no forced gate |
| M03 | Camera gantry | Adjustable height and angle; stable mounting |
| M04 | Sensor brackets | Adjustable height, alignment and shielding for dual beams |
| M05 | Conveyor concept | Guarded drive/rollers, supported belt, accessible emergency release; concept only |
| M06 | Receiving tray | Level transition, no uncontrolled drop, non-slip surface |
| M07 | Control enclosure | Ventilation, cable strain relief, separated power, accessible controls |

## Parameter schema (mm unless indicated)
Use a single documented parameter source where practical: chick body width/length/height range, channel width/height, tray length/width, wall height, floor transition, edge radius, camera height/FOV, sensor height/spacing, mount hole pattern, fastener clearances, print tolerance, belt width and roller geometry. Record measured distribution across relevant breeds and ages, instrument and date; do not derive dimensions from a photo alone. Any example numeric values must be flagged as dummy-fixture-only until reviewed. Keep parameter units explicit and check interferences.

## CAD workflow
- Preserve editable OpenSCAD/FreeCAD sources in CAD; version filenames or use Git.
- Prefer solid FreeCAD geometry for STEP; export STL for slicing. Include assembly preview, exploded view if feasible, dimension table, revision and part IDs.
- Validate solids, mesh watertightness, units, bounding boxes, fit and collisions. Save tool versions and logs. Check whether each part fits the verified printer build volume; split where needed.
- Bambu Studio: verify exact printer model, build plate, nozzle and filament before slicing; record orientation, supports, perimeters, infill and estimated material/time. 3MF project is not a guarantee of safe printing. No printing without approval.

## Animal-contact and mechanical safety
Smooth, cleanable, non-slip surfaces; removable replaceable liners; no exposed sharp edges, adhesive residues, gaps or trapping points; shield wiring and moving parts. Consider PETG for structure, not as automatic proof of suitability for contact or disinfection. Test cleaning compatibility and surface finish; avoid claiming raw layer lines are hygienic. No uncontrolled drop or forced crowding. A conveyor must have guarded pinch points and a safe stop/release arrangement; emergency stop must not rely solely on AI, Pi, software or network. Define safe electrical shutdown with a competent reviewer. Stop on obstruction, distress, mismatch or loss of control; no automatic restart. Passive prototype first; use dummy objects before any approved live test.
