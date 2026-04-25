# Page Keeper — Milestone #1 Requirements

> Source: `Milestone-1.pdf` (9 pages). This is a hand-cleaned mirror of the PDF for fast grep / skill lookup. If you suspect drift, re-extract via `pdftotext -layout`.

Figma mockups: https://www.figma.com/design/ZGI2g0vvUn6YTteSTMid3C/Page-Keeper?node-id=0-1

## Goal

Establish core structure of Page Keeper. After M1, the app must:

- Launch with a Splash Screen.
- Open the main Library screen.
- Allow users to import books from local storage.
- Display imported books in the library.
- Provide basic navigation between main sections.

> Future milestones: reading interface, reading progress, chapter nav, bookmarks. Not in scope here.

## Icons

Material Design icons preferred. If no suitable Material icon, use the custom icons in the Figma mockups (export via right-hand panel).

---

## 1. Splash Screen

- Background: solid color, no gradients.
- Center: circular decorative element with an open-book icon (app logo) inside.
- Shown while the app restores previously saved book metadata.

## 2. Library Screen

Default screen after Splash. Shows the user's personal book collection.

### Top Bar (default)

- Left: burger menu icon.
- Center: title `Library`.
- Right: search icon.

### Content Area — Empty State

Shown when no books imported yet. Centered content:

- Circular decorative element with an open-book icon.
- Title: `Your library is empty`
- Supporting text: `Import your first book to start building your library`
- Primary action button: book-import icon + text `Import Book`.

### Import Book Button — Behavior

Required format: **FB2**. EPUB, TXT, PDF etc. are **optional**.

On tap:

1. Open Android system file picker (Storage Access Framework).
2. If picker dismissed without selection → no action, stay on current screen.
3. User selects a file.
4. If file already imported (matched by unique id / hash) → show message: `This book is already in your library.`
5. After selection, show **loading overlay** while processing. Disable user interaction during processing.
6. App copies the selected file into the app's internal storage. Stored file used in future milestones for full parsing/reading.
7. Verify file has `.fb2` extension. If not FB2 → show dialog telling user format unsupported. Tapping `OK` returns to Library screen state.

### Book Data Handling (M1 scope only)

Full book parsing and reading **must not be implemented** in M1. Only basic metadata required for Library screen:

- Book cover
- Book title
- Author name

Per-book stored data also includes:

- Unique identifier (UUID or file-based hash) — used to prevent duplicate imports.
- Date added — used so newly imported books appear at top of list.

## 3. Library Screen — Books Added State

Shown once at least one book has been imported.

### Content Area

- Vertical scrollable list.
- Each item = one imported book.
- Newly imported books appear **at the top** of the list.
- List updates automatically when new books are imported.

### Book Item Structure

Each item contains:

- Book cover image (placeholder cover if extraction failed).
- Book title.
- Author name.
- Action icons row (favorite, finished, share, delete).

### Per-item Actions

**Favorite** — icon: `star`

- Tap → adds to Favorites.
- Tap again → removes from Favorites.
- When favorite, icon switches outline → filled.

**Mark as Finished** — icon: `flag`

- Tap → marks as Finished. Appears in Finished category.
- When finished, icon switches outline → filled.

**Share** — icon: `share`

- Tap → opens Android system share dialog.
- The selected book file is shared via the system share sheet.

**Delete** — icon: `trash`

- Tap → opens confirmation dialog:
  - Title: `Delete "Book Title"?`
  - Message: `This action will remove the book from your library.`
  - Buttons:
    - `Cancel` — closes dialog.
    - `Delete` — removes book from list AND deletes stored file from app's internal storage.

## 4. Search Mode

Activated by tapping search icon in Top Bar.

### Top Bar (search)

- Left: back-arrow icon (exits search mode → returns to default Library Top Bar).
- Center: search text field. Placeholder: `Search books`.
- Right: clear (X) icon — appears only when text entered.

### Search Results

- List updates dynamically as the user types.
- Filter: by **title** AND **author name**.
- Matching books use the same Book Item layout as Library list.
- Search is **case-insensitive**.

### No Results State

If no matches:

- List area shows empty-state message.
- Text: `No results found`

## 5. Selection Mode (Multi-Select)

Activated by **long-press** on a book item.

### UI Changes

- Each book item shows a checkbox on the left.
- Selected items are visually highlighted.
- Multiple books selectable simultaneously.
- If all items become deselected → app **automatically** exits selection mode.

### Top Bar (selection)

- Left: back-arrow icon — exits selection mode.
- Center: number of selected items, e.g. `1 selected`, `3 selected`.
- Right action icons:
  - **Add to Favorites** — adds all selected to Favorites.
  - **Share** — opens Android system share dialog for selected books.
  - **Delete** — deletes all selected books.

### Delete Confirmation Dialog (multi)

- Title: `Delete X books?` (X = number of selected books).
- Message: `This action will remove the selected books from your library.`
- Buttons:
  - `Cancel` — closes dialog.
  - `Delete` — removes the selected books.

## 6. Navigation Menu

Provides access to main sections + primary import action. Opens when user taps the burger icon in the Top Bar.

Follows **Material 3 Expressive navigation** principles.

### Layout (mobile / compact)

- Slides in from the left, appears above main content.
- Closed by:
  - Swiping it back.
  - Tapping outside the menu area.
  - Selecting a menu item.

### Primary Action (top of menu)

- Icon: book-import icon.
- Text: `Import Book`.
- Tap → triggers the Import Book flow.

### Navigation Items

- **Library** — opens main Library screen, shows all imported books.
- **Favorites** — books marked as favorite.
- **Finished** — books marked as finished.

Currently active destination must be visually highlighted.

### Navigation Behavior

Selecting an item:

- Navigates to the corresponding screen.
- Closes the navigation menu.

## 7. Favorites & Finished Screens

Filtered lists of books by status.

### Shared Behavior

Both screens behave **identically** to the Library screen in layout + interactions:

- Same Book Item layout.
- All actions (favorite, finished, share, delete) work the same.
- List updates automatically when a book's state changes.

A book can be **both** favorite and finished — in that case it appears in both lists.

### Favorites Empty State

- Icon: `star`
- Title: `Your favorites is empty`
- Description: `Books you add to Favorites will appear here.`

### Finished Empty State

- Icon: `flag`
- Title: `Your finished is empty`
- Description: `Books you mark as Finished will appear here.`

## 8. Wide Screen Layout (≥ 840dp)

Layout adapts: two-pane structure with persistent nav area and expanded content space.

### Navigation Rail

- Permanently visible on the left.
- Does **not** slide over content; remains visible across screens.
- Two states:
  - **Collapsed** — compact, icons + labels. Import Book shown as icon.
  - **Expanded** — wider, increased spacing. Import Book shown as labeled button (icon + text).

### Book List Layout

- Main content inside a **centered container with rounded corners**, visually separated from background.
- Book list uses **two-column grid** (instead of single column).
- Book items keep same structure as Book Item section.
- Ordering rules unchanged: newly imported at the top.

### Search Field (wide)

- Aligned to top-left of content container.
- Default state: does NOT stretch full screen width; fixed width aligned with content.
- Search-mode active: expands to fill full width of the content container.
- Entered query + clear (X) icon behave per Search Mode.
- Search results: same behavior as mobile, but rendered as **two columns**.

---

## Useful Links

- Start building with Material 3 Expressive
- Guide to app architecture
- Create a Splash Screen
- UX With Material3
- Full Guide to Material3 Theming
- Save data in a local database using Room
- The Full Jetpack Compose Responsive UI Crash Course
- Stateful vs. Stateless Composables
- State Hoisting in Compose
- Managing State in Jetpack Compose (Codelab)
- Storage Access Framework
- Access documents and other files
- Access app-specific files
- Send simple data to other apps
