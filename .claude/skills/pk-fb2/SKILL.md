---
name: pk-fb2
description: FB2 (FictionBook 2) file format reference and parsing strategy for PageKeeper. Use whenever the task touches `.fb2` files — validation, metadata extraction (title/author/cover), parser implementation, edge cases, or charset issues. M1 only needs metadata, NOT full content parsing.
allowed-tools: Read, Grep, Glob
---

# pk-fb2 — FB2 metadata extraction

## Scope (M1)

Extract from each `.fb2`:

- **Title** (string)
- **Author** (string — joined first + middle + last name)
- **Cover image bytes** (PNG/JPEG, may be absent — fall back to placeholder)

Anything else (full body, sections, chapters, footnotes) is out of scope for M1. Do **not** parse it.

## FB2 file shape

FB2 = a single XML document with root element `<FictionBook>`. Plain UTF-8 by default; some files declare `windows-1251` or other encodings in the XML prolog. Always honor the declared encoding — do **not** assume UTF-8.

Relevant subtree:

```xml
<FictionBook xmlns="http://www.gribuser.ru/xml/fictionbook/2.0"
             xmlns:l="http://www.w3.org/1999/xlink">
  <description>
    <title-info>
      <author>
        <first-name>Mark</first-name>
        <middle-name>Twain</middle-name>      <!-- optional -->
        <last-name>Clemens</last-name>
      </author>
      <book-title>The Adventures of Tom Sawyer</book-title>
      <coverpage>
        <image l:href="#cover.jpg"/>          <!-- ref into <binary> -->
      </coverpage>
      <!-- many other fields we ignore -->
    </title-info>
  </description>
  <body> ... </body>
  <binary id="cover.jpg" content-type="image/jpeg">BASE64...</binary>
</FictionBook>
```

## Extraction algorithm

1. Open file as `InputStream`. Detect declared encoding via XML prolog — `XmlPullParser` handles this if you pass `null` as the encoding arg.
2. Use **XmlPullParser** (Android built-in, no deps). Stream — do NOT load whole file as String.
3. Walk to `<description>/<title-info>`. Inside it:
   - On `<book-title>`: capture next-text → `title`.
   - On `<author>`: descend, capture `<first-name>`, `<middle-name>`, `<last-name>`. Join with single space, skip empties.
   - On `<coverpage>/<image>`: read `l:href` (or `xlink:href`, namespace-prefix may vary). Strip leading `#`. Save as `coverHref`.
4. Once `<title-info>` ends, you have all metadata you need. **Stop walking** unless you still need the cover binary.
5. If `coverHref` non-null, continue scanning until you hit `<binary id="{coverHref}">`. Capture text body, base64-decode → `coverBytes`. Capture `content-type` attr to know extension.
6. Close the stream as soon as cover is grabbed (don't read body).

> Hot path: title-info always appears before `<body>`. The single `<binary>` for cover is usually right after `</body>` at end of file. So worst case = one full scan. If that gets slow on big files (most FB2 < 5 MB), consider a 2-pass: first parse only `<title-info>`, then a second pass searches for `<binary id=…>` using a lighter scan.

## Edge cases — handle explicitly

| Case | Behavior |
|------|----------|
| File has no `<coverpage>` | `coverBytes = null` → UI shows placeholder. Not an error. |
| `<image href>` instead of `l:href` | Accept both. The xlink prefix isn't always `l`. |
| `<binary>` referenced by cover not present | `coverBytes = null`. Log warn. Not an error. |
| Empty `<book-title>` | Treat as parse error → reject file with "Cannot read book metadata" message (spec is silent; pick a sensible message and surface). |
| Author with only `<nickname>` (no real name) | Spec says "Author name". Use nickname as fallback. Never crash. |
| Multiple `<author>` tags | Join with `, ` (e.g. "A. Strugatsky, B. Strugatsky"). |
| Encoding `windows-1251` (common for Russian FB2) | XmlPullParser handles via `setInput(stream, null)`. Don't force UTF-8. |
| File extension is `.fb2` but content is not XML / not FictionBook | Show the unsupported-format dialog (per spec §Import Book). |
| `.fb2.zip` (compressed FB2) | Out of scope. Spec says `.fb2` only. Reject as unsupported. |
| Huge cover binary (>5MB) | Decode to bytes, then downsample via `BitmapFactory.Options.inSampleSize` before storing. Don't keep raw base64 in memory longer than needed. |

## Validation order in import flow

1. File extension check (`.fb2`) — cheap, fail fast → unsupported dialog.
2. Compute file hash (SHA-256 of bytes) for dedupe — before parsing → if exists, show duplicate message.
3. Copy file to internal storage at known path (e.g. `${filesDir}/books/${uuid}.fb2`).
4. Parse metadata.
5. Insert Room row with `{uuid, hash, title, author, coverPath, addedAt, isFavorite=false, isFinished=false, filePath}`.
6. Persist cover to internal storage (e.g. `${filesDir}/covers/${uuid}.jpg`) — store path in DB. Don't store raw bytes in DB.

## Suggested API surface (Kotlin)

```kotlin
data class Fb2Metadata(
    val title: String,
    val author: String,
    val coverBytes: ByteArray?,
    val coverContentType: String?, // "image/jpeg" | "image/png" | null
)

interface Fb2Parser {
    /** Throws Fb2ParseException on malformed/non-FB2 XML or empty title. */
    suspend fun parse(input: InputStream): Fb2Metadata
}

class Fb2ParseException(msg: String, cause: Throwable? = null) : Exception(msg, cause)
```

Run on `Dispatchers.IO`. Parser must NOT touch UI/Compose.

## Tests to write

- Happy path: minimal valid FB2 with title + single-author + JPEG cover → returns expected `Fb2Metadata`.
- Missing coverpage → `coverBytes == null`.
- Multiple authors → joined with `, `.
- Russian FB2 windows-1251 → title decoded correctly (use a small fixture).
- Malformed XML → throws `Fb2ParseException`.
- Empty `<book-title>` → throws.
- Non-FB2 XML (root is not `FictionBook`) → throws.
- Large file streaming (assert no `OutOfMemoryError` with 20 MB fixture).

Fixtures live under `app/src/test/resources/fb2/`.

## Don'ts

- Don't pull a third-party FB2 parser. The full FB2 readers (e.g. fb2reader libs) include reader UI we don't need. Roll our own.
- Don't load the file into a `ByteArray` then `String` — stream it.
- Don't parse `<body>` in M1 even out of curiosity.
- Don't store cover bytes in Room — store a file path.
