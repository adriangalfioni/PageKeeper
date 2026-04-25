---
name: pk-spec
description: Fast lookup of PageKeeper Milestone #1 spec — UI states, copy strings, icon names, behaviors, screens. Use whenever the task references the M1 PDF, a screen (Library / Splash / Favorites / Finished / Search / Selection / Wide), an action (favorite/finished/share/delete/import), or a literal copy string. Cheaper than re-reading the PDF.
allowed-tools: Read, Grep, Glob
---

# pk-spec — PageKeeper M1 spec lookup

## When to use

Trigger when the user (or a sibling agent) asks anything that the M1 spec defines: screen behavior, exact copy strings, icon names, dialog content, empty states, ordering rules, wide-screen rules, import flow steps. Use **before** writing any UI / data / nav code so behavior matches spec.

## Source of truth

- Cleaned markdown mirror: `claude/docs/feature/Milestone-1.md` — grep this first.
- Original PDF: `claude/docs/feature/Milestone-1.pdf` — fall back only if the markdown looks stale or you need a figure.
- If both disagree, the PDF wins. Re-extract via `pdftotext -layout claude/docs/feature/Milestone-1.pdf -` to the cleaned MD.

## How to answer a spec question

1. `Grep` the markdown for the keyword(s) — e.g. screen name, icon, copy string fragment.
2. `Read` the matching section (use `-A 30` or section headings to grab full context — spec sections are short).
3. Quote the spec **verbatim** for copy strings, dialog titles, icon names. Do not paraphrase user-visible text.
4. If the spec is silent on something, say so explicitly. Do not invent.

## Quick index — section map

| Topic | Section in `Milestone-1.md` |
|-------|----------------------------|
| Splash | `## 1. Splash Screen` |
| Library top bar (default) | `### Top Bar (default)` under §2 |
| Empty library | `### Content Area — Empty State` under §2 |
| Import flow steps | `### Import Book Button — Behavior` under §2 |
| Stored book fields | `### Book Data Handling` under §2 |
| Book list ordering | `### Content Area` under §3 |
| Book item layout | `### Book Item Structure` under §3 |
| Per-item actions (fav/fin/share/del) | `### Per-item Actions` under §3 |
| Search | `## 4. Search Mode` |
| No results copy | `### No Results State` under §4 |
| Multi-select | `## 5. Selection Mode (Multi-Select)` |
| Multi-select delete dialog | `### Delete Confirmation Dialog (multi)` under §5 |
| Nav menu | `## 6. Navigation Menu` |
| Favorites/Finished screens + empty states | `## 7. Favorites & Finished Screens` |
| Wide layout (≥840dp) | `## 8. Wide Screen Layout (≥ 840dp)` |

## Hard contracts (cite verbatim — do not change)

These are the strings + icons that show up in code. Treat as constants.

**Empty Library**
- Title: `Your library is empty`
- Supporting: `Import your first book to start building your library`
- Button: `Import Book`

**Duplicate import message**: `This book is already in your library.`

**Unsupported format**: a dialog appears informing the user "the format is not supported"; tapping `OK` returns to Library state. (Spec quotes only the rejection behavior; phrase the dialog body so it conveys this.)

**Per-item delete dialog**
- Title: `Delete "Book Title"?` (substitute actual title)
- Message: `This action will remove the book from your library.`
- Buttons: `Cancel`, `Delete`

**Multi-select delete dialog**
- Title: `Delete X books?` (X = selected count)
- Message: `This action will remove the selected books from your library.`
- Buttons: `Cancel`, `Delete`

**Search**
- Placeholder: `Search books`
- No results: `No results found`
- Filter: title AND author, case-insensitive

**Selection mode top-bar center**: `1 selected`, `3 selected` (literal "X selected").

**Favorites empty state**
- Icon: `star`
- Title: `Your favorites is empty`
- Description: `Books you add to Favorites will appear here.`

**Finished empty state**
- Icon: `flag`
- Title: `Your finished is empty`
- Description: `Books you mark as Finished will appear here.`

**Icons** (Material first; fallback to Figma export):
- favorite → `star` (outline / filled)
- finished → `flag` (outline / filled)
- share → `share`
- delete → `trash`
- nav drawer → burger
- import → book-import icon
- search → `search`

## Invariants the spec enforces

- Newly imported book → top of every list (Library, Favorites, Finished, search results).
- Book may appear in BOTH Favorites and Finished simultaneously.
- Auto-exit selection mode when last item deselected.
- Actions identical across Library / Favorites / Finished — share component.
- Search is case-insensitive. Filter title + author only.
- ≥ 840dp width → nav rail (collapsed/expanded), centered rounded container, **2-column** grid for list AND search results.
- During import processing → loading overlay, **disable user interaction**.
- Delete (single + multi) deletes stored file from internal storage too.
- Import requires SAF picker; verify `.fb2` extension; copy to internal storage; dedupe by UUID/file-hash.
- M1 must NOT implement full FB2 parsing or reading — only metadata (cover, title, author).

## What to refuse

If asked to implement reading/chapter-nav/bookmarks/progress — out of scope. Tell the caller "future milestone, not M1."
