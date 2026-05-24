# Example: elevate report (abbreviated)

This example shows the first two dimensions and the First move section in full to demonstrate shape, tone, and grounding. A real report contains all seven dimensions with 5 items each (35 total).

The three example files deliberately spotlight different dimensions across platforms — read all three to see the full vocabulary in action:

- `sample-report.md` (this file, iOS) — Performance, Functionality
- `sample-report-macos.md` — Usability, Attractiveness/Sexiness
- `sample-report-web.md` — Reliability, Security

(Stability appears in summary lines across all three but is not shown in full in any single example. A real report always fills every dimension.)

The "project" here is a fictional iOS journaling app called **Inkling** with a SwiftUI codebase, Core Data persistence, and CloudKit sync.

---

# Elevate Plan: Inkling

> Platform: iOS (inferred — `Package.swift` `platforms = [.iOS(.v17)]`, SwiftUI views, no AppKit)
> Surveyed: 2026-05-06
> Coverage: full — entry points, all feature modules, models, sync layer, app-target settings
> Attractiveness anchor: Things 3 (user-supplied)

## Performance

### 1. Decode entry images off the main actor
- **Location:** `Inkling/Features/Feed/EntryRow.swift:38`
- **Do:** `EntryRow` calls `UIImage(data:)` synchronously inside `body`. Move decoding into a `Task.detached` and cache the resulting `Image` in an `actor ImageCache` keyed by entry ID. Use `AsyncImage` for remote attachments, a typed `ImageDecoder` for local data.
- **Why:** Scrolling jank on the feed today is caused by main-thread image decoding. Profiles show 60-120 ms hitches per row on iPhone 12 with realistic content.
- **Effort:** M · **Impact:** L

### 2. Replace `List` with `LazyVStack` in a `ScrollView` for the timeline
- **Location:** `Inkling/Features/Timeline/TimelineView.swift:24`
- **Do:** The timeline currently uses `List` with custom row insets fighting the system styling. Switch to `ScrollView { LazyVStack(spacing: 0) { ForEach… } }` with explicit `id` keys; this also fixes the cell-reuse bug where row backgrounds flicker on scroll.
- **Why:** `List` is paying for separators, swipe actions, and selection plumbing this view doesn't use. Removing it cuts measured first-render by ~30% and unblocks the custom drag-to-reorder design.
- **Effort:** M · **Impact:** M

### 3. Cache the rendered Markdown for entry bodies
- **Location:** `Inkling/Editor/MarkdownRenderer.swift`
- **Do:** `MarkdownRenderer.render(_:)` re-parses the entire entry on every body update. Memoize on the entry's content hash and invalidate only when the content changes; persist the cache to disk keyed by entry ID and content hash.
- **Why:** Long entries cause noticeable re-render storms when the user types in adjacent UI. The cache turns an O(n) operation into O(1) for the common edit case.
- **Effort:** S · **Impact:** M

### 4. Defer CloudKit pushes during typing
- **Location:** `Inkling/Sync/CloudKitSyncEngine.swift:142`
- **Do:** Today every keystroke triggers a `CKModifyRecordsOperation` queue. Coalesce into a 2-second debounce (or a typing-paused signal) and a single batched push.
- **Why:** Reduces network and battery cost dramatically; also fixes the spinner flicker users see on the title bar during composition.
- **Effort:** S · **Impact:** M

### 5. Drop the synchronous Core Data fetch from app launch
- **Location:** `Inkling/AppDelegate.swift:61`
- **Do:** `loadAllEntries()` runs synchronously on the main thread before the first frame. Move it into a `Task` triggered from `.task` on `RootView` and show the cached count immediately; backfill when the fetch lands.
- **Why:** Cold launch is currently dominated by this fetch (~400 ms on a populated library). Making launch render-then-load brings perceived launch under 200 ms.
- **Effort:** S · **Impact:** L

## Functionality

### 1. Implement entry deletion end-to-end
- **Location:** `Inkling/Features/Editor/EntryEditor.swift` and `Inkling/Persistence/EntryStore.swift:88`
- **Do:** Add a swipe-to-delete affordance on `EntryRow`, wire it through `EntryStore.delete(id:)` (currently a stub returning `.success(())` without removing the row), and persist a tombstone for CloudKit replication.
- **Why:** Users can create entries but not delete them — a CRUD asymmetry repeatedly cited in App Store reviews. Without deletion the library only grows.
- **Effort:** M · **Impact:** L

### 2. Wire up the Settings → Export flow
- **Location:** `Inkling/Settings/ExportSettingsView.swift`
- **Do:** The "Export library" button is present in the UI but its action closure is empty. Implement Markdown bundle export via `FileExporter`, including images and date-prefixed filenames, with a progress sheet.
- **Why:** A documented feature that doesn't work erodes trust faster than a feature that's missing entirely. Listed in marketing copy on the App Store screenshots.
- **Effort:** M · **Impact:** M

### 3. Restore the previously-edited entry on relaunch
- **Location:** `Inkling/AppDelegate.swift` and `Inkling/RootView.swift`
- **Do:** Persist the last-edited entry ID via `@AppStorage` and route to it on launch when the app was foregrounded mid-edit. Currently the user always lands back on the timeline, losing their context.
- **Why:** Restores a basic continuity expectation users have from Apple Notes / Things. Cheap to do and disproportionately appreciated.
- **Effort:** S · **Impact:** M

### 4. Add full-text search across entries
- **Location:** new `Inkling/Search/` module; index off `EntryStore`
- **Do:** Build a lightweight inverted index over entry titles and bodies maintained on save; expose via a `Searchable` modifier on the timeline. Defer FTS5/SQLite integration unless this proves insufficient.
- **Why:** Power users have hundreds of entries with no way to find one. Marked `speculative` until measured against actual library sizes; the index alone is a low-risk win.
- **Effort:** L · **Impact:** L

### 5. Surface CloudKit sync status to the user
- **Location:** `Inkling/Sync/CloudKitSyncEngine.swift` + new `Inkling/UI/SyncStatusView.swift`
- **Do:** Today the sync engine has a `state` property nothing reads. Bind it to a small status pill in the toolbar showing "Up to date" / "Syncing" / "Offline (will sync)" with appropriate semantics.
- **Why:** Closes a long-running support thread where users can't tell if their writing is safe across devices. The data is already there; only the UI is missing.
- **Effort:** S · **Impact:** M

## (Stability, Reliability, Security, Usability, Attractiveness/Sexiness — each 5 items in a real report.)

---

## First move

**Decode entry images off the main actor** (Performance)

Of the 35 items, this is the single change that materially shifts the product's perceived quality the moment it ships. The current jank shows up on the very first screen most users open, taints every subsequent interaction, and is currently being mis-reported in App Store reviews as a "the app is slow" Stability/Reliability problem — which it isn't. The fix is well-bounded (one view, one decoder, one cache), it unblocks the timeline-virtualization item that follows it, and the team gets an immediate, measurable win on a metric (60 fps scroll on M-class devices) that's easy to communicate to stakeholders. It beats fixing entry deletion because deletion is a known gap with a workaround (long-press → archive); jank has no workaround for the user.

## Deferred

- "Refactor `EntryStore` to actor-isolated state" — real, but the boundaries aren't clear yet; revisit after the persistence-conflict resolution item lands.
- "Switch app icon to a more distinctive mark" — likely Attractiveness/Sexiness territory, but design needs more time on direction; pull into the next cycle.
- "Add a macOS Catalyst target" — separate strategic decision, out of scope for an elevate audit.
