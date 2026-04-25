---
description: Scaffold a new PageKeeper Compose screen (Screen + Content + ViewModel + UiState + Event + Preview + test stub) following project conventions.
allowed-tools: Agent, Read, Grep, Glob
argument-hint: "<ScreenName>  e.g. /pk-screen Library"
---

Argument: `$1` = PascalCase screen name (e.g. `Library`, `Favorites`, `Search`). If empty, ask the user.

Delegate to the **compose-screen-builder** agent. The screen name maps to:

- Package: `agalfioni.pagekeeper.ui.${1:lower}`
- Files: `${1}Screen.kt`, `${1}Content.kt`, `${1}ViewModel.kt`, `${1}UiState.kt`, `${1}Event.kt`
- Test stub: `app/src/androidTest/java/agalfioni/pagekeeper/ui/${1:lower}/${1}ScreenTest.kt`

Send the agent a self-contained prompt that includes:

- The screen name `$1`.
- Whether it should be wired into nav (default yes for top-level screens: Library / Favorites / Finished; ask the user otherwise).
- Pointer to read `.claude/skills/pk-arch/SKILL.md`, `.claude/skills/pk-spec/SKILL.md`, `.claude/skills/pk-responsive/SKILL.md` first.
- Pointer to the relevant section in `claude/docs/feature/Milestone-1.md`.
- Reminder to verify `./gradlew :app:compileDebugKotlin` passes before reporting done.

After the agent returns, summarize for the user: files created, build status, anything ambiguous the agent flagged.
