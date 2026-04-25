---
description: Run PageKeeper unit tests (and optionally Compose UI tests if a device/emulator is available).
allowed-tools: Bash
argument-hint: "[unit|ui|all]  (default: unit)"
---

Scope = `${1:-unit}`.

Behavior by scope:

- **unit** (default): `./gradlew :app:testDebugUnitTest --console=plain` — fast JVM tests.
- **ui**: `./gradlew :app:connectedDebugAndroidTest --console=plain`. Before running, check `adb devices` — if no device/emulator, abort and print the message: `No device/emulator. Start one then re-run /pk-test ui`.
- **all**: run unit first, then ui only if unit passes and a device is connected.

After the run:

1. If green → print one-line summary: `✓ <scope> tests passed — N tests in M.MMs`.
2. If red → print:
   - Number of failed tests.
   - For each failure, **only**: test class + method, the assertion message, and the file:line of the assertion. Skip framework stacktrace.
   - Group by file. Cite as clickable markdown links.
3. Don't auto-fix failures; let the user decide. But if a failure is clearly a stale snapshot or fixture issue, say so.

Note: tests must NOT use `runBlocking` (use `runTest` from `kotlinx-coroutines-test`) and must NOT hit network. Flag any test that does.
