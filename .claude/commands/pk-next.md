---
description: Suggest the next M1 task to work on, based on git diff vs master and the agreed build-out order.
allowed-tools: Bash, Read, Grep, Glob
---

Steps:

1. Run `git diff --name-only master...HEAD` and `git status --short` to see what's already changed.
2. Read `claude/docs/feature/Milestone-1.md` (or just rely on cached knowledge from `pk-spec` skill).
3. Walk the agreed build-out order and pick the first step whose deliverables are not yet present:
   1. Theme + Splash + empty Library skeleton + Nav 3 wiring
   2. Room + Book entity + repo + ViewModel observe
   3. SAF picker + FB2 validator + loading overlay + duplicate dialog
   4. FB2 parser (metadata + cover) + ImportBook usecase
   5. Library populated state + book item + favorite/finished/share/delete (single-item actions)
   6. Search mode (filter title+author, case-insensitive)
   7. Multi-select mode (long-press, batch actions)
   8. Favorites + Finished screens (reuse list components)
   9. Wide-screen layout (rail + 2-col grid)
4. Detect "present" loosely:
   - Step 1 done if `ui/splash/`, `ui/library/`, `ui/nav/AppNavGraph.kt` exist.
   - Step 2 done if `data/db/AppDatabase.kt` + `BookEntity` + `BookDao` + `BookRepository` exist.
   - Step 3 done if there's an `ImportBookUseCase` or equivalent + a `LoadingOverlay` composable referenced from Library.
   - Step 4 done if `data/fb2/Fb2Parser.kt` exists and a unit test in `app/src/test/.../data/fb2/` exists.
   - Step 5 done if `BookActionsRow` composable + `ToggleFavorite`/`ToggleFinished`/`ShareBook`/`DeleteBooks` use cases exist.
   - Step 6 done if `LibraryUiState` has a `Search` mode and a `SearchBooks` use case exists.
   - Step 7 done if `LibraryUiState` has a `Selection` mode + multi-delete dialog rendered.
   - Step 8 done if `ui/favorites/FavoritesScreen.kt` and `ui/finished/FinishedScreen.kt` exist with their own VMs.
   - Step 9 done if `pk-responsive` patterns are visible in code (NavRail, LazyVerticalGrid, centered container at expanded width).

Output:

- One-paragraph summary of what's already in place.
- Recommended next step number + title.
- 3-6 bullet substeps (concrete file-level actions).
- Pointer to which skills/agents/commands to invoke (e.g. `/pk-screen Library`, spawn `compose-screen-builder`, consult `pk-spec`).

If everything in 1–9 looks present, say so and suggest running `m1-spec-checker` across all features.
