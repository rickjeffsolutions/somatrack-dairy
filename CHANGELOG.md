# CHANGELOG

All notable changes to SomaTrack Dairy will be documented here.

---

## [2.4.1] - 2026-05-30

- Hotfixed a regression in the Wisconsin Grade A threshold comparator that was flagging clean readings as borderline violations — introduced sometime in 2.4.0, sorry about that (#1337)
- Bumped the somatic cell count ingestion buffer after a few users with high-frequency inline sensors reported dropped readings during peak milking windows
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Added support for California's updated CDFA lab submission format (effective March 2026) — the new XML schema they want is genuinely awful but it works now (#892)
- Goat and sheep dairy thresholds now tracked separately from bovine in the state comparison engine; this was long overdue and I kept kicking it down the road
- Redesigned the paperwork queue UI so pending submissions actually show which state's format they're destined for instead of just a timestamp
- Performance improvements

---

## [2.3.2] - 2026-01-08

- Fixed an edge case where dairies straddling two state reporting jurisdictions would get duplicate lab forms generated on overnight batch runs (#441)
- Improved sensor reconnect logic for flaky RS-485 connections — the retry backoff was too aggressive and was basically useless in practice
- Minor fixes

---

## [2.3.0] - 2025-08-19

- Rewrote the state threshold cross-reference layer from scratch; lookup times are meaningfully faster now and it's no longer embarrassing to look at the code
- Initial support for real-time SCC trend alerting — if a cow's rolling average is climbing toward the Grade A cutoff, the dashboard will flag it before it becomes a paperwork problem (#614)
- Added Texas and Montana lab submission templates; that covers 31 states total now
- Dropped the legacy CSV import path that like three people were using