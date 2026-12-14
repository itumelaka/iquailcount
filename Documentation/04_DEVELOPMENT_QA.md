# Roadmap and validation plan

| Phase | Work | Status / exit gate |
|---|---|---|
| 0 | Workspace and software | Folders owner-reported complete; runtime checks pending |
| 1 | Concept and passive mechanical design | NEXT; review preview, dimensions, hazards |
| 2 | Parametric CAD | Validated solids/mesh and exports |
| 3 | Bambu preparation | Verified printer profile, slicing preview; owner print approval |
| 4 | Arduino/sensors | Dummy forward/reverse/overlap/jam/fault tests |
| 5 | Pi/camera/AI | Recorded dataset, held-out accuracy and latency |
| 6 | Dashboard | Offline batch, reconciliation and export tests |
| 7 | Assembly | Guarding, electrical and sanitation review; dummy tests |
| 8 | Live validation | Explicit owner and appropriate welfare/technical approval |
| 9 | Research/documentation | Reproducible report, limitations, SOP and maintenance |

## QA cases
1. CAD export: open STL and STEP in appropriate software; verify units, bounding box, solids/mesh, interference and part fit. Record actual evidence.
2. Sensor: single object, reverse, pause, two adjacent objects, blocked beam, chatter, unplug, reboot, lost/duplicate serial events. Ambiguous events must not silently increment accepted count.
3. AI: lighting variation, breed variation, overlap, motion blur, occlusion, empty tray, track reversal and re-entry; evaluate unseen sessions, report misses and false positives separately.
4. Reconciliation: equal counts, mismatch, manual adjustment, duplicate message, restart mid-batch, power loss, offline operation and export totals. Preserve raw counts.
5. Mechanical: dummy objects only initially; inspect snag, slip, sharp edge, accessible pinch point, jam, emergency stop, safe release and no automatic restart; confirm cleaning procedure.
6. Live validation only after safety gates. Agree observation and stop criteria with ITU personnel. Stop immediately if distress, trapping, injury or unsafe behaviour is observed.

## Metrics
Target absolute count error <=1% per representative batch; report abs(predicted-reference)/reference * 100 for nonzero reference and report false positives separately for empty trials. Count accuracy = 100% minus absolute percentage error; cancellation can hide errors, so also report individual precision/recall, missed and duplicate events using independently annotated evidence. Measure throughput end-to-end, including loading, review and unloading. Target 100 chicks/min average, not a mandated belt speed. Use independently verified manual/video references, record disagreement and uncertainty. Report per breed/session and aggregate results, sample size, conditions, welfare observations, failures and limitations. No claim of >=99% or 1,000/10 min until validated.

## Milestone reporting
Record date MYT, commit if applicable, files, exact commands, actual results, screenshots/log locations, blockers, assumptions, risks, next steps. Label VERIFIED, SIMULATED, PROPOSED, NOT VERIFIED or BLOCKED. Store tests under Tests and research records under Research. Do not confuse generated source with executed tests.
