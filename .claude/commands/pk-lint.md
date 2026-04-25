---
description: Run Android Lint (and ktlint/detekt if configured) on PageKeeper, summarize findings.
allowed-tools: Bash, Read, Grep
---

Steps:

1. Run `./gradlew :app:lintDebug --console=plain --warning-mode=summary`.
2. Check `app/build/reports/lint-results-debug.html` exists; parse the matching `.xml` (`lint-results-debug.xml`) for `<issue>` entries.
3. If `build.gradle.kts` (root or app) configures ktlint or detekt (grep for `ktlint`, `detekt`), run those too: `./gradlew ktlintCheck` / `./gradlew detekt`.

Report:

- Group by severity: `Fatal`, `Error`, `Warning`, `Information`.
- For each issue: `category | message | file:line` as clickable markdown.
- **Do not list `Information`-severity** unless there are zero higher findings.
- Cap at 30 issues total in the report; if more, append `(+N more — see app/build/reports/lint-results-debug.html)`.
- If there are zero `Error`/`Fatal` and the `build.gradle.kts` does not have `lintOptions { abortOnError = true }`, suggest adding it after M1 stabilizes.

Don't auto-fix. The user reviews findings first.
