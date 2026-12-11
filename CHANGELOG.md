# Release notes

## v1.6.0 — 11 December 2026

- Long-press a bill in an editable claim, then drag it up or down. Nearby cards animate aside and the list scrolls at its edges.
- Keep the saved bill order in the claim, PDF, Excel and Claims backup. Submitted claims remain read-only.
- Offer accessible Move bill up/down actions. Cancel unfinished drags when switching away from the app.
- Refresh the displayed order after saving, including updates received during a save.
- Remove unused older screens and helpers while preserving saved settings and existing records.

Install over the existing app without uninstalling. Version code is 23; the package and signing identity are unchanged. No dependencies or permissions were added. [Checks and device-testing limits](docs/verification.md).

## v1.5.0 — 20 September 2026

Published here on 5 October 2026, with the same APK bytes and update identity as the existing v1.5.0 release. There is no new app version or rebuild in this publication.

- Scan up to 10 receipt pages in one session, preserving their accepted order.
- Import existing gallery photos into the scanner for cropping and rotation. Direct Gallery attachment remains available.
- Choose Original or Filters before scanning. Original is the default for a new bill.
- Keep unsaved camera and scanned pages in private draft storage so clearing Android's disposable cache does not remove them.
- Identify a failing photo and its cause. Keep successfully imported pages when another page fails, and wait for import to finish before allowing Save.
- Improve scan controls at large text sizes and number receipt thumbnails.

Existing notification-capture behavior is unchanged. This release does not claim to resolve every missed Gmail or bank alert. See [verification and remaining device checks](docs/verification.md).
