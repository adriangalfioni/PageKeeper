---
name: pk-arch
description: PageKeeper architecture conventions — package structure, layer rules, Koin DI, ViewModel/StateFlow patterns, Nav 3, where new files go and what they're named. Use BEFORE creating any new file in `app/src/main/java/agalfioni/pagekeeper/` or before suggesting refactors.
allowed-tools: Read, Grep, Glob
---

# pk-arch — PageKeeper architecture rules

> Source: agreed M1 architecture decisions. CLAUDE.md gives high-level project facts; this skill gives the build rules.

## Stack

- **Kotlin**, JVM target 11.
- **Jetpack Compose** + **Material 3 Expressive**.
- **Room** for persistence.
- **Jetpack Navigation 3** (NOT Compose-Navigation 2.x). Per spec link.
- **Koin with annotations** (`koin-annotations` + KSP) for DI.
- **kotlinx.coroutines** + **StateFlow** for state.
- Min SDK 26, Compile/Target 36.
- **Single Gradle module** (`app/`) for M1. Multimodule deferred.

## Package layout (canonical)

```
agalfioni.pagekeeper/
  data/
    db/          Room: BookEntity, BookDao, AppDatabase, Converters
    fb2/         Fb2Parser + impl
    storage/     BookFileStorage — copy file to internal storage, save cover, delete
    repo/        BookRepositoryImpl
  domain/
    model/       Book (UI/domain model — separate from BookEntity)
    repo/        BookRepository (interface)
    usecase/     ImportBook, ObserveBooks, ObserveFavorites, ObserveFinished,
                 ToggleFavorite, ToggleFinished, ShareBook, DeleteBooks, SearchBooks
  ui/
    splash/      SplashScreen + SplashViewModel
    library/     LibraryScreen, LibraryViewModel, LibraryUiState, components/
    favorites/   FavoritesScreen, FavoritesViewModel, FavoritesUiState
    finished/    FinishedScreen, FinishedViewModel, FinishedUiState
    common/      BookItem, EmptyState, BookActionsRow, SelectionState,
                 BookListContainer (compact vs expanded layouts), TopBars
    nav/         AppNavGraph (Nav 3), Routes, NavDrawerContent, NavRailContent
    theme/       (existing) PageKeeperTheme, Color, Type
  di/            AppModule (Koin), DataModule, DomainModule, UiModule
  PageKeeperApp.kt (Application — initializes Koin)
  MainActivity.kt
```

## Layer rules

| Layer | May depend on | May NOT depend on |
|-------|---------------|-------------------|
| `ui/` | `domain/` (use cases + models), Compose, Koin compose | `data/` directly, Room/Android `Cursor`, `Context.contentResolver` (use storage layer) |
| `domain/` | nothing project-specific (only Kotlin stdlib + coroutines + repo iface) | Compose, Android framework, Room |
| `data/` | `domain/` (to implement repo), Android framework, Room | `ui/` |
| `di/` | all layers (it's the wiring) | nothing constrains it |

If a `ui/` file imports `androidx.room.*` → wrong layer. Reject.

## ViewModel pattern

- One ViewModel per screen. Constructor-inject use cases via Koin.
- Expose **single** `StateFlow<XxxUiState>` per screen. Sealed class for state when there are >2 visual modes.
- Side effects (share, navigate, toast) → `Channel<XxxEvent>` exposed as `Flow`. Don't put events into UiState.
- All work suspends on `Dispatchers.IO` (or whatever the use case picks). VM's `viewModelScope` only — no `GlobalScope`.

```kotlin
sealed interface LibraryUiState {
    data object Loading : LibraryUiState
    data object Empty : LibraryUiState
    data class Content(
        val books: List<Book>,
        val mode: Mode,                    // Default | Search(query) | Selection(selectedIds)
        val isImporting: Boolean = false,
    ) : LibraryUiState
}

sealed interface LibraryEvent {
    data class ShareFiles(val files: List<File>) : LibraryEvent
    data object ImportSucceeded : LibraryEvent
    data class ImportFailed(val reason: ImportFailure) : LibraryEvent
}
```

## Compose conventions

- **Stateless composables** for everything that renders UI. State + events flow in via parameters.
- **Stateful screen wrapper** (`LibraryScreen`) calls `viewModel = koinViewModel()` and forwards state + lambdas to the stateless `LibraryContent(state, onEvent)`.
- Always provide `@Preview` for stateless content composables (multiple previews if multiple states).
- Use `M3 Expressive` components where the spec calls them out (`ModalNavigationDrawer`, `NavigationRail`, `WideNavigationRail` if available).
- Theme via existing `PageKeeperTheme`. Don't hardcode colors.
- Edge-to-edge stays enabled. Insets via `Modifier.windowInsetsPadding(...)` or Scaffold contentWindowInsets.
- For lists use `LazyColumn` (compact) / `LazyVerticalGrid` (expanded). Provide stable keys (`book.id`).

## Navigation (Nav 3)

- Routes live in `ui/nav/Routes.kt` as `data class` / `data object`.
- Top-level destinations: `Library`, `Favorites`, `Finished`. (Splash is a separate top-level that auto-navigates.)
- Deep links: defer past M1 unless asked.
- Drawer (compact) and Rail (expanded) consume the **same** routes list — single source of truth.

## DI (Koin annotations)

- Each layer has its own module class annotated `@Module @ComponentScan(...)`.
- Bindings via `@Single` / `@Factory` / `@KoinViewModel` on classes.
- ViewModels resolved with `koinViewModel()` in Compose.
- Initialize in `PageKeeperApp.onCreate()` with `startKoin { modules(AppModule().module) }`.

```kotlin
@Module @ComponentScan("agalfioni.pagekeeper")
class AppModule
```

## Data layer specifics

- `BookEntity` columns: `id` (UUID String, PK), `hash` (String, indexed unique), `title`, `author`, `coverPath` (String?), `filePath` (String), `addedAt` (Long epoch millis), `isFavorite` (Boolean), `isFinished` (Boolean).
- `BookDao` returns `Flow<List<BookEntity>>` for observe queries.
- `Converters` for any non-primitive (likely none in M1).
- DB name: `pagekeeper.db`. Version 1. No migrations yet.
- File paths: `${context.filesDir}/books/${id}.fb2` and `${context.filesDir}/covers/${id}.{jpg|png}`.

## Domain model vs entity

Keep them separate. `Book` (domain) ≠ `BookEntity` (Room row). Mapping in `BookRepositoryImpl`. This avoids leaking Room annotations into UI.

```kotlin
data class Book(
    val id: String,
    val title: String,
    val author: String,
    val coverPath: String?,    // file path, not URI; UI loads via Coil
    val addedAt: Long,
    val isFavorite: Boolean,
    val isFinished: Boolean,
)
```

## Threading

- Repository methods that read DB return `Flow` — collected on `Dispatchers.Main.immediate` (Compose) but emit on Room's executor.
- Suspending writes/parsing → `withContext(Dispatchers.IO)`.
- File copy + FB2 parse always IO.

## Testing layout

```
app/src/test/                  unit tests (JVM)
  data/db/         BookDaoTest (Robolectric or Room in-memory + JVM)
  data/fb2/        Fb2ParserTest (fixtures in resources/fb2/)
  domain/usecase/  ImportBookTest, ToggleFavoriteTest...
app/src/androidTest/           Compose UI tests
  ui/library/      LibraryScreenTest (createComposeRule + fake state)
  ui/common/       BookItemTest
```

Fakes/fixtures: `FakeBookRepository` lives in `app/src/test/java/agalfioni/pagekeeper/testing/`.

## Naming

- Use cases: imperative verb (`ImportBook`, `DeleteBooks`).
- Composables: PascalCase noun (`BookItem`, `LibraryScreen`).
- ViewModels: `<Screen>ViewModel`.
- UI state: `<Screen>UiState`.
- Events: `<Screen>Event`.
- DAOs: `<Entity>Dao`.

## Don'ts

- No `LiveData`. StateFlow only.
- No `runBlocking` outside tests.
- No business logic in composables.
- No singletons via `object` — use Koin.
- No `findViewById` / no XML layouts. Compose only.
- No spec-deviating copy strings (consult **pk-spec** skill).
- No FB2 third-party libs (consult **pk-fb2** skill).
