# Verify v1.6.0

Built on 11 December 2026 from committed private source. Both repositories distribute the same APK bytes. The public tag identifies download documentation, not the Android source tree.

| Item | Expected value |
| --- | --- |
| File | `personal-tracker-v1.6.0.apk` |
| Size | 22,906,482 bytes |
| SHA-256 | `63dd4f50abe9c1ae1f063771b85d1e3069d6638bfffeff86a928f2cfd6a1ac3e` |
| Version | 1.6.0, version code 23 |
| Package | `com.everyday.expense.debug` |
| Launcher name | Expense Tracker |
| Minimum Android | 8.0 / API 26 |
| Target Android API | 36 |
| APK debugging | Disabled |
| Signing certificate SHA-256 | `ecbf1f5b7ffc487131abc723bcb23fee47ad51a9140646fa9e9cf2839570c71a` |
| Embedded private source revision | `2b8232b7c5d30101b9584467275bf632ebc58e96` |

## Compare your download

Windows PowerShell: `Get-FileHash -Algorithm SHA256 .\personal-tracker-v1.6.0.apk`

macOS: `shasum -a 256 personal-tracker-v1.6.0.apk`

Linux: `sha256sum personal-tracker-v1.6.0.apk`

Compare the result with the hash above and the release's `.apk.sha256` file. Use this official page rather than a checksum from an unknown mirror. Android also checks signing identity when updating your installation.

## Completed checks and limits

130 JVM tests in 29 suites passed; no failures, errors or skips. Perf lint: zero errors, 68 warnings. App and instrumented-test compilation passed. APK assembly, signature, package/version, non-debuggable status, embedded source, 16 KB ZIP alignment and four 64-bit native-library checks passed.

Code review covered long-press handling, cancellation, concurrent saves, read-only claims, transactional order writes and preserved PDF/Excel ordering. The release review corrected stale displayed order after a source update during a save. Remaining lint warnings concern dependency/tooling notices and existing code; this is not a complete security audit.

No emulator, connected-phone test or GitHub CI run was performed. Instrumented tests were compiled, not executed. Actual drag fluidity, app switching, device-specific behaviour, scanning and notification delivery still need phone testing. These checks do not guarantee absence of all crashes or missed notifications. No dependencies, permissions or database schemas were changed.

## Distribution

The release includes the APK, checksum, verification text and third-party notice ZIP. Keep applicable notices with copies you distribute. Install over the existing app without uninstalling. This is a GitHub distribution, not a Play Store release.

Uploaded assets are checked against the verified local files before publication. The completed download-verification record is in [publication.md](publication.md).
