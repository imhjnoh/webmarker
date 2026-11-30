# WebMarker Library Format — v1

This document is the long-term contract for WebMarker data. It is written so that
anyone can read, convert, or rebuild a WebMarker library **without the app**.
The local library, the Google Drive `WebMarker/` folder, and the `.zip` export all
use exactly this layout.

## Principles

- **Files are the source of truth.** Any database the app keeps is a cache that
  can be rebuilt by scanning these files.
- **Open, boring formats only:** UTF-8 JSON, Markdown, HTML, PDF, PNG/JPEG.
- **Forward compatible:** readers MUST preserve JSON keys they do not understand
  when rewriting a file.
- **Identity is the `id` inside the JSON, never the folder name.** Folder names
  exist for humans and are not renamed when titles change.

## Layout

```
WebMarker/
  manifest.json
  README.md
  index.html                      # static viewer, regenerated; safe to delete
  collections/
    <collectionId>.json
  items/
    <YYYY-MM-DD>_<slug>_<idSuffix>/
      item.json
      note.md                     # optional
      note.conflict-<device>-<timestamp>.md   # optional, sync conflicts
      favicon.<ext>               # optional
      cover.<ext>                 # optional
      snapshots/
        <YYYY-MM-DDTHH-MM-SSZ>/
          capture.json
          page.html               # self-contained HTML (resources inlined)
          page.pdf
          page.png                # full-page screenshot
          article.md              # extracted readable text
```

- Paths use `/`. All names are valid on Windows, macOS, Linux and Google Drive.
- `<slug>` is derived from the title at creation time (Unicode letters/digits,
  max 40 characters, may be empty — then the folder is `<date>_<idSuffix>`).
- `<idSuffix>` is the last 8 characters of the item id, lower-cased.
- Snapshot folder names are the UTC capture time with `:` replaced by `-`.
- Snapshots are discovered by listing `snapshots/`; they are not listed in
  `item.json` (so concurrent captures on two devices never overwrite each other).

## Identifiers and clocks

- **IDs** are [ULIDs](https://github.com/ulid/spec): 26 characters, Crockford
  base32, sortable by creation time.
- **`updatedAt`** is a Hybrid Logical Clock string:
  `2026-12-01T10:00:00.000Z-0000-<nodeId>` — an ISO-8601 UTC timestamp with
  millisecond precision, a 4-digit hex counter, and the device id.
  Plain string comparison gives the correct ordering. When two copies of the
  same JSON file disagree, the one with the greater `updatedAt` wins.

## manifest.json

```json
{
  "format": "webmarker-library",
  "formatVersion": 1,
  "libraryId": "01JF0Z6S1J7Y8X9W0V1U2T3S4R",
  "createdAt": "2026-12-01T10:00:00.000Z",
  "generator": "WebMarker 0.1.0"
}
```

A reader MUST refuse to write to a library whose `formatVersion` is greater than
the version it supports (reading is still allowed, best effort).

## item.json

```json
{
  "id": "01JF0Z6S1J7Y8X9W0V1U2T3S4R",
  "url": "https://example.com/article?id=1",
  "title": "Example article",
  "createdAt": "2026-12-01T10:00:00.000Z",
  "updatedAt": "2026-12-01T10:00:00.000Z-0000-mac-1a2b",
  "deviceId": "mac-1a2b",
  "deleted": false,
  "readState": "unread",
  "favorite": false,
  "tags": ["rust", "reading"],
  "collectionIds": [],
  "files": { "favicon": "favicon.png", "cover": "cover.jpg" },
  "metadata": {
    "fetchedAt": "2026-12-01T10:00:01.000Z",
    "finalUrl": "https://example.com/article?id=1",
    "canonicalUrl": "https://example.com/article",
    "httpStatus": 200,
    "contentType": "text/html; charset=utf-8",
    "title": "Example article",
    "description": "…",
    "siteName": "Example",
    "author": "Jane Doe",
    "publishedAt": "2026-11-30T08:00:00Z",
    "language": "en",
    "faviconUrl": "https://example.com/favicon.ico",
    "imageUrl": "https://example.com/og.jpg",
    "type": "article",
    "keywords": ["rust"],
    "openGraph": { "og:title": "…" },
    "twitter": { "twitter:card": "summary" },
    "jsonLd": []
  }
}
```

| Field | Type | Notes |
|---|---|---|
| `id` | string | ULID, required |
| `url` | string | URL as saved by the user (tracking parameters removed), required |
| `title` | string | User-visible title (editable) |
| `createdAt` | string | ISO-8601 UTC |
| `updatedAt` | string | HLC, see above |
| `deviceId` | string | Device that wrote this version |
| `deleted` | bool | Tombstone. Deleted items keep `item.json` so other devices learn about the deletion; other files may be removed |
| `readState` | `unread` \| `read` \| `archived` | |
| `favorite` | bool | |
| `tags` | string[] | Free-form, case-preserving |
| `collectionIds` | string[] | References `collections/<id>.json` |
| `files` | object | Optional file names inside the item folder |
| `metadata` | object | Snapshot of the page metadata **at save time**. All keys optional |

## note.md

Plain Markdown, the user's memo for the item. No front matter.
When sync detects that two devices edited the note concurrently, both versions
are kept: the winner stays in `note.md`, the other is written to
`note.conflict-<deviceId>-<YYYY-MM-DDTHH-MM-SSZ>.md` until the user resolves it.

## collections/&lt;id&gt;.json

```json
{
  "id": "01JF…",
  "name": "Reading list",
  "color": "#58CC02",
  "parentId": null,
  "sortOrder": 0,
  "createdAt": "2026-12-01T10:00:00.000Z",
  "updatedAt": "2026-12-01T10:00:00.000Z-0000-mac-1a2b",
  "deleted": false
}
```

## snapshots/&lt;time&gt;/capture.json

```json
{
  "capturedAt": "2026-12-01T10:00:00.000Z",
  "url": "https://example.com/article?id=1",
  "finalUrl": "https://example.com/article?id=1",
  "title": "Example article",
  "viewport": { "width": 1280, "height": 800 },
  "userAgent": "…",
  "platform": "macos",
  "generator": "WebMarker 0.1.0",
  "files": {
    "html":    { "status": "ok", "file": "page.html", "bytes": 482113 },
    "pdf":     { "status": "ok", "file": "page.pdf", "bytes": 912004 },
    "image":   { "status": "failed", "error": "page too tall" },
    "article": { "status": "skipped" }
  }
}
```

`status` is one of `ok`, `failed`, `skipped`.

## index.html

A self-contained static viewer (no network access, no external files) that lists
all non-deleted items with search and tag filters, and links to their snapshots.
It is regenerated by the app and by the `webmarker viewer <dir>` command. It is a
convenience only — deleting it loses no data.

## Versioning

Additive changes (new optional keys) do not bump `formatVersion`. Any change that
an older reader would misinterpret bumps it, and this document gains a migration
section.
