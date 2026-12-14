# iQuailCount — Claude project instructions

Organisation: Institut Teknologi Unggas (ITU), Department of Veterinary Services Malaysia.

## Mission
Develop a modular, low-cost automated counting machine for day-old quail chicks using 3D-printed components, Raspberry Pi 5, Arduino, computer vision and optical sensors. Work locally on the owner-authorised Windows workspace (provided separately in the owner prompt).

Read START_HERE.md and all six numbered documents in Documentation in order.

## OWNER GO — Phase 1 / Mechanical Design V0.1
- Inspect actual workspace and installed software, executable paths and versions. Owner reports OpenSCAD, FreeCAD, Bambu Studio and Arduino IDE installed; runtime verification outstanding.
- Preserve existing files. Establish local version control if absent; ignore secrets, datasets, caches and large binaries. Official remote: https://github.com/itumelaka/iquailcount (public). Do not push further changes without owner approval.
- Produce conceptual mechanical assembly with adjustable parameters, editable CAD and visual preview for owner review. Start with passive counting tray and non-powered counting channel test fixture; conveyor as separate concept, not live-animal-ready mechanism.
- Generate actual STL and STEP where supported, validate geometry, record commands/results. Prefer FreeCAD solids for STEP; never relabel meshes. Prepare Bambu Studio 3MF only with verified printer/profile compatibility; otherwise provide importable models and checklist.
- Build preliminary architecture, BOM, safety register and QA plan. Update status and decision log each milestone.
- Proceed autonomously with non-destructive local work; provisional parameters labelled UNVERIFIED. Escalate genuine blockers, unsafe conditions or irreversible actions.

## Guardrails
- Only the designated workspace. No unrelated files, credentials, system settings, installs, purchases, remote pushes, printer jobs, hardware energisation or live-animal experiments without explicit approval.
- Use actual authorised local tools only. If access unavailable, report blocker and provide reproducible scripts; never claim local execution without evidence.
- Never commit personal paths, confidential institutional data, API keys or raw datasets. OneDrive sync is not versioned backup; avoid simultaneous edits.
- Animal welfare is a release gate. No forced singulation, moving gates or live tests until reviewed by appropriate ITU personnel. No automatic restart after stop or jam.
- Distinguish VERIFIED, SIMULATED, PROPOSED, NOT VERIFIED and BLOCKED. Targets are not achieved results.

## First deliverable
Phase 1 review package: tool inventory, source CAD, assembly preview, dimension table, validated export evidence where possible, BOM, safety register, tests and next actions. Save in existing folders; report paths and limitations privately to owner. Do not claim completion if mandatory deliverables missing.

Communication: Bahasa Malaysia / UK English, practical and concise. Technical filenames and code in English.
