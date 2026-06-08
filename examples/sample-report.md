# Example: elevate report (abbreviated)

This example shows the first two dimensions, the First move section, and the Dropped-during-verification section in full to demonstrate shape, tone, grounding, and the verify pass. A real report contains all seven dimensions with up to 5 items each.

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
- **Proof:**
  ```swift
  // EntryRow.swift:34-46 — quote spans through the body's closing
  // brace (the falsifier zone) so any chained off-main decode would
  // be visible if present.
  var body: some View {
      HStack(spacing: 12) {
          if let data = entry.thumbnail,
             let img = UIImage(data: data) {       // ← decodes on MainActor
              Image(uiImage: img)
                  .resizable()
          }
          VStack(alignment: .leading) {
              Text(entry.title).font(.headline)
              Text(entry.preview).font(.subheadline)
          }
      }
  }
  ```
- **Verified:** `grep -n "Task.detached\|ImageCache\|AsyncImage\|ImageDecoder" Inkling/Features/Feed/EntryRow.swift` → `# (no matches)`
- **Do:** Move `UIImage(data:)` into a `Task.detached(priority: .userInitiated)` and cache the resulting `Image` in an `actor ImageCache` keyed by entry ID. Use `AsyncImage` for remote attachments, a typed `ImageDecoder` for local data.
- **Why:** Scrolling jank on the feed today is caused by main-thread image decoding. Profiles show 60-120 ms hitches per row on iPhone 12 with realistic content.
- **Effort:** M · **Impact:** L

### 2. Replace `List` with `LazyVStack` in a `ScrollView` for the timeline
- **Location:** `Inkling/Features/Timeline/TimelineView.swift:24`
- **Proof:**
  ```swift
  // TimelineView.swift:22-30
  var body: some View {
      List(entries) { entry in
          EntryRow(entry: entry)
              .listRowInsets(EdgeInsets(top: 0, leading: 0, bottom: 0, trailing: 0))
              .listRowSeparator(.hidden)
              .listRowBackground(Color.clear)
      }
  }
  ```
- **Verified:** `grep -n "LazyVStack\|ScrollView" Inkling/Features/Timeline/TimelineView.swift` → `# (no matches)`
- **Do:** Switch to `ScrollView { LazyVStack(spacing: 0) { ForEach… } }` with explicit `id` keys; this also fixes the cell-reuse bug where row backgrounds flicker on scroll.
- **Why:** `List` is paying for separators, swipe actions, and selection plumbing this view doesn't use. Removing it cuts measured first-render by ~30% and unblocks the custom drag-to-reorder design.
- **Effort:** M · **Impact:** M

### 3. Cache the rendered Markdown for entry bodies
- **Location:** `Inkling/Editor/MarkdownRenderer.swift:18`
- **Proof:**
  ```swift
  // MarkdownRenderer.swift:14-22
  func render(_ markdown: String) -> AttributedString {
      // Re-parses on every call — no memoization layer.
      let opts = AttributedString.MarkdownParsingOptions(allowsExtendedAttributes: true)
      return (try? AttributedString(markdown: markdown, options: opts))
          ?? AttributedString(markdown)
  }
  ```
- **Verified:** `grep -n "cache\|memoiz\|NSCache\|cachedRender" Inkling/Editor/MarkdownRenderer.swift` → `# (no matches)`
- **Do:** Memoize on the entry's content hash and invalidate only when the content changes; persist the cache to disk keyed by entry ID and content hash.
- **Why:** Long entries cause noticeable re-render storms when the user types in adjacent UI. Turns an O(n) operation into O(1) for the common edit case.
- **Effort:** S · **Impact:** M

### 4. Defer CloudKit pushes during typing
- **Location:** `Inkling/Sync/CloudKitSyncEngine.swift:142`
- **Proof:**
  ```swift
  // CloudKitSyncEngine.swift:140-148 — fires on every keystroke; no debounce.
  func recordChanged(_ record: CKRecord) {
      let op = CKModifyRecordsOperation(recordsToSave: [record])
      op.savePolicy = .ifServerRecordUnchanged
      database.add(op)
  }
  ```
- **Verified:** `grep -n "debounce\|throttle\|coalesce\|DispatchSourceTimer" Inkling/Sync/CloudKitSyncEngine.swift` → `# (no matches)`
- **Do:** Coalesce into a 2-second debounce (or a typing-paused signal) and a single batched push.
- **Why:** Reduces network and battery cost dramatically; also fixes the spinner flicker users see on the title bar during composition.
- **Effort:** S · **Impact:** M

### 5. Drop the synchronous Core Data fetch from app launch
- **Location:** `Inkling/AppDelegate.swift:61`
- **Proof:**
  ```swift
  // AppDelegate.swift:58-65 — runs synchronously on the main thread.
  func application(_ application: UIApplication,
                   didFinishLaunchingWithOptions opts: …) -> Bool {
      let fetch = NSFetchRequest<Entry>(entityName: "Entry")
      self.entries = try! container.viewContext.fetch(fetch)  // ~400ms warm
      return true
  }
  ```
- **Verified:** `grep -n "Task\|performBackgroundTask\|async" Inkling/AppDelegate.swift` → `# (no matches)`
- **Do:** Move into a `Task` triggered from `.task` on `RootView` and show the cached count immediately; backfill when the fetch lands.
- **Why:** Cold launch is currently dominated by this fetch (~400 ms on a populated library). Making launch render-then-load brings perceived launch under 200 ms.
- **Effort:** S · **Impact:** L

## Functionality

### 1. Implement entry deletion end-to-end
- **Location:** `Inkling/Persistence/EntryStore.swift:88`
- **Proof:**
  ```swift
  // EntryStore.swift:86-92 — stub returns success without removing anything.
  func delete(id: UUID) -> Result<Void, EntryStoreError> {
      // TODO: implement (CloudKit tombstone + local removal)
      return .success(())
  }
  ```
- **Verified:** `grep -n "delete\|tombstone\|recordsToDelete" Inkling/Persistence/EntryStore.swift Inkling/Sync/CloudKitSyncEngine.swift` → only the stub above
- **Do:** Add a swipe-to-delete affordance on `EntryRow`, wire it through `EntryStore.delete(id:)`, and persist a tombstone for CloudKit replication via `CKModifyRecordsOperation(recordsToDelete:)`.
- **Why:** Users can create entries but not delete them — a CRUD asymmetry repeatedly cited in App Store reviews. Without deletion the library only grows.
- **Effort:** M · **Impact:** L

### 2. Wire up the Settings → Export flow
- **Location:** `Inkling/Settings/ExportSettingsView.swift:34`
- **Proof:**
  ```swift
  // ExportSettingsView.swift:32-38 — button present, action closure empty.
  Button("Export library") {
      // TODO: trigger Markdown bundle export
  }
  .buttonStyle(.borderedProminent)
  ```
- **Verified:** `grep -rn "FileExporter\|UTType.zip\|exportLibrary" Inkling/Settings/ Inkling/Persistence/` → `# (no matches)`
- **Do:** Implement Markdown bundle export via `FileExporter`, including images and date-prefixed filenames, with a progress sheet.
- **Why:** A documented feature that doesn't work erodes trust faster than a feature that's missing entirely. Listed in marketing copy on the App Store screenshots.
- **Effort:** M · **Impact:** M

### 3. Restore the previously-edited entry on relaunch
- **Location:** `Inkling/RootView.swift:18`
- **Proof:**
  ```swift
  // RootView.swift:14-22 — always lands on the timeline; no last-edited persistence.
  var body: some View {
      NavigationStack(path: $path) {
          TimelineView()
              .navigationDestination(for: Entry.ID.self) { id in
                  EntryEditor(entry: store.entry(id: id))
              }
      }
  }
  ```
- **Verified:** `grep -rn "@AppStorage.*lastEdited\|lastEditedEntryID\|restoreLastEntry" Inkling/` → `# (no matches)`
- **Do:** Persist the last-edited entry ID via `@AppStorage("lastEditedEntryID")` and push that detail onto the nav stack on launch when the app was foregrounded mid-edit.
- **Why:** Restores a basic continuity expectation users have from Apple Notes / Things. Cheap to do and disproportionately appreciated.
- **Effort:** S · **Impact:** M

### 4. Add full-text search across entries
- **Location:** new `Inkling/Search/` module; index off `EntryStore`
- **Proof:**
  ```swift
  // EntryStore.swift current API — no search surface anywhere in the file.
  // Header showing the entire public surface:
  func all() -> [Entry]
  func entry(id: UUID) -> Entry?
  func create(_ draft: EntryDraft) async throws -> Entry
  func update(_ entry: Entry) async throws
  func delete(id: UUID) -> Result<Void, EntryStoreError>
  ```
- **Verified:** `grep -rn "func search\|Searchable\|SearchToken\|invertedIndex" Inkling/` → `# (no matches)`
- **Do:** Build a lightweight inverted index over entry titles and bodies maintained on save; expose via a `.searchable` modifier on the timeline. Defer FTS5/SQLite integration unless this proves insufficient.
- **Why:** Power users have hundreds of entries with no way to find one. Tagged `speculative` for the FTS5 escape hatch only; the index itself is grounded by the missing-API proof above.
- **Effort:** L · **Impact:** L

### 5. Surface CloudKit sync status to the user
- **Location:** `Inkling/Sync/CloudKitSyncEngine.swift:23`
- **Proof:**
  ```swift
  // CloudKitSyncEngine.swift:20-27 — state exists but no view reads it.
  @MainActor @Observable final class CloudKitSyncEngine {
      enum State { case idle, syncing, offline, error(String) }
      var state: State = .idle    // ← published but unread
      private let database: CKDatabase
      // ...
  }
  ```
- **Verified:** `grep -rn "CloudKitSyncEngine.*state\|syncEngine.state\|SyncStatusView" Inkling/UI/ Inkling/Features/` → `# (no matches)`
- **Do:** Bind `state` to a small status pill in the toolbar showing "Up to date" / "Syncing" / "Offline (will sync)" with appropriate semantics.
- **Why:** Closes a long-running support thread where users can't tell if their writing is safe across devices. The data is already there; only the UI is missing.
- **Effort:** S · **Impact:** M

## (Stability, Reliability, Security, Usability, Attractiveness/Sexiness — each up to 5 items in a real report, following the same per-item shape above.)

---

## First move

**Decode entry images off the main actor** (Performance)

Of the 35 items, this is the single change that materially shifts the product's perceived quality the moment it ships. The current jank shows up on the very first screen most users open, taints every subsequent interaction, and is currently being mis-reported in App Store reviews as a "the app is slow" Stability/Reliability problem — which it isn't. The fix is well-bounded (one view, one decoder, one cache), it unblocks the timeline-virtualization item that follows it, and the team gets an immediate, measurable win on a metric (60 fps scroll on M-class devices) that's easy to communicate to stakeholders. It beats fixing entry deletion because deletion is a known gap with a workaround (long-press → archive); jank has no workaround for the user.

## Dropped during verification

- **"Memoize the timeline `DateFormatter`"** — anti-existence grep `grep -n "DateFormatter" Inkling/Features/Timeline/TimelineView.swift` returned `42:    private static let formatter: DateFormatter = { … }()`. Already memoized.
- **"Make `EntryStore` an actor for thread safety"** — anti-existence grep `grep -n "^actor\|^@MainActor.*EntryStore" Inkling/Persistence/EntryStore.swift` returned `12:@MainActor final class EntryStore`. Already actor-isolated via MainActor.
- **"Add VoiceOver labels to `EntryRow`"** — Proof attempt quoted lines 34-46, but the falsifier-zone re-read (Grounding rule 4) showed `.accessibilityLabel(...)` chained on line 51, inside the row's outer container. Already labelled.
- **"Switch to NavigationSplitView for iPad"** — Citation failed to resolve: file referenced (`Inkling/Features/IPadView.swift`) does not exist; the iPad surface is already handled via the size-class branch in `RootView.swift:24`.
- **"Replace synchronous file IO in `ExportSettingsView`"** — cited code does something else: lines 32-38 are the empty button stub flagged separately as FUNC #2; there is no synchronous IO yet because the action body is empty.

## Deferred

- "Refactor `EntryStore` to actor-isolated state" — real, but the boundaries aren't clear yet; revisit after the persistence-conflict resolution item lands.
- "Switch app icon to a more distinctive mark" — likely Attractiveness/Sexiness territory, but design needs more time on direction; pull into the next cycle.
- "Add a macOS Catalyst target" — separate strategic decision, out of scope for an elevate audit.
