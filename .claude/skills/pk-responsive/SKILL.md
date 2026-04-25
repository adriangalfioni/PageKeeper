---
name: pk-responsive
description: Responsive layout rules for PageKeeper — when to use compact (mobile) vs expanded (≥840dp) layout, WindowSizeClass usage, two-pane structure, nav drawer vs nav rail, list vs grid. Use whenever building or reviewing any screen-level Compose code.
allowed-tools: Read, Grep, Glob
---

# pk-responsive — PageKeeper responsive layout

## Breakpoints

PageKeeper has only **two** layout modes for M1:

| Mode | Width | Triggered by |
|------|-------|--------------|
| **Compact** | < 840dp | `WindowWidthSizeClass.Compact` and `Medium` |
| **Expanded** | ≥ 840dp | `WindowWidthSizeClass.Expanded` |

> Spec calls out 840dp explicitly. Don't introduce a separate "Medium" tier — Medium uses the Compact layout.

```kotlin
val sizeClass = currentWindowAdaptiveInfo().windowSizeClass
val isWide = sizeClass.windowWidthSizeClass == WindowWidthSizeClass.EXPANDED
```

(Use `androidx.compose.material3.adaptive` artifact.)

## What changes between modes

| Aspect | Compact | Expanded (≥840dp) |
|--------|---------|-------------------|
| Navigation | `ModalNavigationDrawer` (slides in over content from burger tap) | Permanent `NavigationRail` / `WideNavigationRail` on left |
| Drawer behavior | Tap burger to open; close on swipe / outside tap / item selection | Always visible; no burger needed |
| Rail states | n/a | Collapsed (icons + labels) AND Expanded (wider, Import Book as labeled button) |
| Import Book button | Inside drawer header at top | Inside rail; icon-only when collapsed, icon+text when expanded |
| Book list | `LazyColumn` (1 column) | `LazyVerticalGrid` (2 columns) inside centered rounded container |
| Search field width | Full width of Top Bar center area | Fixed width aligned with content container; expands to content-container full width when search active |
| Search results | 1 column | 2 columns |
| Empty states | Centered on screen | Centered inside content container |

## Nav drawer ↔ rail abstraction

The same routes/items power both. Build **one** `NavItems` list and feed it to whichever shell renders at the current width.

```kotlin
@Composable
fun AppShell(content: @Composable (PaddingValues) -> Unit) {
    val isWide = isWideScreen()
    if (isWide) {
        NavRailShell(content)
    } else {
        NavDrawerShell(content)
    }
}
```

Top-level `MainActivity` wraps the nav graph in `AppShell`. The Top Bar (`Library`/`Favorites`/`Finished` titles, search, selection) is rendered **inside** each screen, not in the shell, because selection mode replaces it.

> M3 has `NavigationSuiteScaffold` that picks drawer/rail/bar based on size class. Use it if M3 Expressive version supports it cleanly. Otherwise hand-roll the two shells.

## Centered rounded container (expanded)

Spec: "main content is displayed inside a centered container with rounded corners. This container visually separates the content from the background."

Implement as a Surface with `shape = RoundedCornerShape(24.dp)`, max-width capped (e.g. 1200.dp) and centered with `align(Alignment.Center)` + horizontal padding. Background of the activity is one tone, the container another.

## List → Grid switch

In a shared list composable:

```kotlin
@Composable
fun BookListContainer(
    books: List<Book>,
    selectedIds: Set<String>,
    onAction: (BookAction) -> Unit,
    modifier: Modifier = Modifier,
) {
    val isWide = isWideScreen()
    if (isWide) {
        LazyVerticalGrid(
            columns = GridCells.Fixed(2),
            contentPadding = PaddingValues(16.dp),
            verticalArrangement = Arrangement.spacedBy(12.dp),
            horizontalArrangement = Arrangement.spacedBy(12.dp),
            modifier = modifier,
        ) {
            items(books, key = { it.id }) { BookItem(it, selectedIds, onAction) }
        }
    } else {
        LazyColumn(
            contentPadding = PaddingValues(vertical = 8.dp),
            modifier = modifier,
        ) {
            items(books, key = { it.id }) { BookItem(it, selectedIds, onAction) }
        }
    }
}
```

`BookItem` itself is layout-agnostic — same composition in both modes.

## Search field placement

- Compact: search lives inside the screen's `TopAppBar` center slot. When activated, replaces title and burger with back-arrow + text field + clear icon.
- Expanded: search sits at top-left of the centered container, NOT inside the rail nor a global app bar. Default state: fixed width (e.g. `Modifier.widthIn(max = 360.dp)`). Active state: `Modifier.fillMaxWidth()` of the container.

Drive both off the same `LibraryUiState.Mode` — only the rendering changes.

## Selection mode top bar — both modes

Selection mode replaces the entire Top Bar with: back arrow, "X selected", and the three batch action icons. Same in compact and expanded. Don't try to fold these into the nav rail.

## Previewing both modes

Provide previews at two widths for any responsive screen:

```kotlin
@Preview(name = "Compact", widthDp = 412, heightDp = 892)
@Preview(name = "Expanded", widthDp = 1024, heightDp = 768)
@Composable
fun LibraryScreenPreview() { ... }
```

Use a fake state in previews — never inject real ViewModels.

## Don'ts

- Don't use `Configuration.screenWidthDp` directly — use WindowSizeClass.
- Don't render **both** drawer and rail simultaneously.
- Don't use 600dp/720dp breakpoints — only 840dp.
- Don't put the search bar inside the nav rail.
- Don't wrap the whole compact screen in a rounded container — that's expanded-only.
