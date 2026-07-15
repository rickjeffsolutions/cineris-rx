# CinerisRx Changelog

All notable changes to CinerisRx will be documented in this file.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) — loosely because honestly I keep forgetting to update this until Priya yells at me.

---

## [2.4.1] - 2026-07-15

### Fixed
- Sensor bridge was dropping packets intermittently when BLE reconnect happened mid-read — finally tracked this down after three weeks. Turns out the buffer wasn't flushing before the re-handshake. (#GH-1184, also related to CR-2291 which we closed prematurely in March, sorry)
- Fixed a race condition in `SensorBridgeManager.reconnect()` where two threads could both think they owned the write lock. Classic. Why did this not show up in unit tests. WHY.
- Corrected timestamp offset calculation for non-UTC locales — was off by one DST transition in certain EU regions. Tobias found this, credit to him
- `RxSessionValidator` was returning 200 on malformed payloads if the device_id field was present but null. That's... not great. Fixed.
- Removed a stale fallback path in `bridge_init()` that was calling a deprecated internal endpoint (`/v1/sensor/legacy_handshake`) — that endpoint was decommissioned in 2.2.0 and nobody noticed because it silently 404'd and fell through to the next handler anyway
- Minor: progress indicator in the submission UI was stuck at 97% even after completion. Not a real bug but users kept messaging us about it — je sais, je sais

### Improved
- Sensor bridge reconnection is now significantly faster on cold start (~340ms → ~90ms on the Andromeda Gen 2 hardware, untested on Gen 1 but should be similar)
- Regulatory submission module: added retry logic with exponential backoff for HL7 FHIR bundle submissions. The FDA gateway times out way more often than it should and we were just erroring out on the first failure. Three retries with jitter now, configurable via `submission.retry_max` in config
- Improved error messages from `CertificateChainValidator` — they were saying "chain validation error" with no details which was completely useless when debugging with the compliance team
- Submission audit trail now includes device firmware version alongside the session metadata — this was blocking the 510(k) prep, see JIRA-8827
- Better handling when sensor reports `TEMP_RANGE_EXCEEDED` — we were logging it as a generic warning, now it propagates correctly and gets flagged in the session summary

### Regulatory / Compliance
- Updated IFU reference strings to point to v2.4 document set (was still pointing to v2.2 — caught during pre-submission review with the regulatory consultant on July 8th, embarrassing)
- eSTAR template fields now auto-populated from device config at submission time — Fatima asked for this literally four months ago, finally done
- Added validation check to reject submissions where `indication_code` is outside the cleared indications list. This was a manual check before. Now it errors at the application layer before anything touches the submission queue
- Locked the SNOMED CT version used in coding to 2025-03edition to ensure consistency across submission batches — do not change this without talking to me first

### Changed
- `SensorBridgeConfig.poll_interval_ms` default changed from 500ms to 250ms — the old default was causing missed readings on the faster sensor variants. If you have configs that relied on 500ms explicitly you'll want to check those
- Session log format v3 is now the default (was opt-in since 2.3.0). v2 format still supported for reading but writing v2 is now deprecated and will be removed in 2.6.x probably

### Known Issues
- Gen 1 hardware sometimes drops the first BLE packet after a bridge restart — not new, still investigating. Workaround: initial read retry is enabled by default. See #GH-1201 for tracking
- Submission retry logic doesn't yet handle partial batch acknowledgements from the FHIR gateway correctly — if a batch partially succeeds we currently mark the whole thing as failed and retry everything. This is safe but inefficient. Will fix in 2.4.2 or 2.5.0 depending on how bad it gets in prod

---

## [2.4.0] - 2026-05-22

### Added
- eSTAR regulatory submission module (finally — only been on the roadmap since Q3 last year)
- Support for Andromeda Gen 2 sensor hardware
- Session archive export in HL7 FHIR R4 format
- Dark mode (yes really, Marco opened a ticket about this in January and somehow it got prioritized)

### Fixed
- Memory leak in `BLESessionHandler` on long-running sessions (>6h). Was bad. Very bad actually.
- Several crashes on startup related to missing config keys after upgrade from 2.3.x — added migration helper
- `dose_calculation_engine` was using float32 internally which caused precision loss at certain weight thresholds. Switched to float64. This was discovered during QA for the pediatric indication work — could have been really bad

### Changed
- Minimum supported Android API level raised to 31
- Config file schema bumped to v4, see migration guide

---

## [2.3.2] - 2026-02-11

### Fixed
- Hotfix: submission status was not updating in the UI after successful FDA gateway acknowledgement — backend was updating but the polling endpoint had a caching bug
- Fixed crash when device locale is set to Arabic (RTL layout was breaking a hardcoded coordinate in the session view, oops)

---

## [2.3.1] - 2026-01-28

### Fixed
- BLE scan was not resuming after phone call interruption on iOS 17.x
- Corrected units display for EU region (was showing mg/dL in some cases where mmol/L was expected)
- Tobias: the thing with the date picker on Samsung — fixed, it was a Compose version conflict

---

## [2.3.0] - 2025-11-14

### Added
- Multi-session comparison view
- Preliminary regulatory submission workflow (beta, internal only)
- Sensor bridge v2 protocol support — backwards compatible with v1

### Fixed
- Dozens of things, see git log honestly this release was chaos

---

<!-- 
  note to self: versions before 2.3.0 weren't properly tracked here
  there's a partial log in the old confluence space but half of it is wrong
  — don't bother, just go from 2.3.0 forward
  also remind myself to ask Dmitri about the pre-2.2 sensor protocol docs
  we might need them for the legacy device support ticket (#GH-998, open since sept 2024)
-->

---

*Maintained (irregularly) by whoever broke the build most recently.*