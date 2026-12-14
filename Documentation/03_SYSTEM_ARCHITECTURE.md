# System architecture — proposed

## Roles
- Raspberry Pi 5: camera acquisition, inference, tracking, reconciliation, local storage, dashboard. Candidate 8 GB; AI HAT+ optional after benchmark, not required for first prototype.
- Arduino: time-critical optical sensor sampling, direction/event logic, motor interface (later), status and watchdog. UNO R4 is a candidate, not an approved purchase.
- Camera Module 3 or suitable camera: overhead view, diffuse stable lighting, minimise shadows and motion blur. Verify actual lens/FOV and focus.
- Hardwired safety circuit: independent stop/interlock for powered mechanism, designed and reviewed before energising. Software monitors status but does not replace physical safety.

## Counting logic
AI tray: detect individuals from one captured frame or bounded capture session; avoid summing frame counts. Flag occlusion or low confidence. Continuous mode: use unique track IDs and crossing direction across a defined line; handle reversing, track fragmentation and duplicate suppression. Optical A then B suggests forward travel; B then A reverse; overlapping, incomplete, timeout or simultaneous beam events must be flagged ambiguous. Never blindly count each interrupt. Keep sensor and AI tallies separately; reconcile against validated events. Mismatch => REVIEW_REQUIRED; no silent averaging or auto-correction. Operator adjustments require reason and audit log.

## Proposed interfaces
USB serial Arduino to Pi; versioned line-delimited messages with device/session ID, sequence, monotonic time, event type and sensor states; include heartbeat and robust parse/duplicate handling. Confirm electrical voltage compatibility; do not connect incompatible logic levels directly. On disconnect, enter safe state and mark batch incomplete. Use durable event IDs and local transactional storage (SQLite candidate). Keep raw observations separate from accepted totals.

## Data and dashboard
Batch ID, breed, date/time (MYT display, UTC storage), operator, mode, AI count, optical count, confirmed count, discrepancy, status, adjustments, software/model version. Dashboard: live preview when available, batch controls, counts and alerts, offline operation, exports CSV/Excel/PDF. No dependency on internet for core counting. Protect access and minimise retained data. Dataset: record breed, age, lighting and capture session; split train/validation/test by session to avoid leakage. No raw institutional dataset uploads without approval.
