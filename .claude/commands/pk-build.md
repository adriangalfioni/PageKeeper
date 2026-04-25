---
description: Build PageKeeper debug APK and surface compile errors concisely.
allowed-tools: Bash
argument-hint: "[release|debug]  (default: debug)"
---

Run `./gradlew :app:assemble${1:-Debug}Kotlin` then `:app:assemble${1:-Debug}` for the requested variant. If `$1` not provided, default to `Debug`.

Steps:

1. From repo root, run:
   - `./gradlew :app:compile${1:-Debug}Kotlin --console=plain --warning-mode=summary` — quick fail on Kotlin errors.
   - If compile passes, run `./gradlew :app:assemble${1:-Debug} --console=plain --warning-mode=summary`.
2. If anything fails:
   - Print **only the first 30 lines of the error block** (the part with `e:` markers + the message). Skip stacktraces and gradle plumbing unless asked.
   - Cite file paths + line numbers as clickable markdown links.
   - Suggest the smallest fix that addresses the **root cause**, not a workaround.
3. If green, print one line: `✓ assemble${1:-Debug} OK — APK at app/build/outputs/apk/${1:-debug}/app-${1:-debug}.apk`.

Don't run `clean` unless the user explicitly says so — it wastes ~30s of incremental cache.
