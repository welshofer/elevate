# Example: elevate report (macOS, abbreviated)

This example shows two dimensions, the First move section, and the Dropped-during-verification section in full to demonstrate shape, tone, grounding, and the verify pass for a macOS app. A real report contains all seven dimensions with up to 5 items each.

The "project" here is a fictional menu-bar focus timer called **Tide** — Swift 5.10, SwiftUI with an AppKit menu-bar host, deployment target macOS 14, distributed via direct download (Sparkle for updates).

The dimensions covered here (Usability, Attractiveness/Sexiness) are different from both the iOS example (Performance, Functionality) and the web example (Reliability, Security) so a reader sees the platform-specific lenses across all three platforms.

---

# Elevate Plan: Tide

> Platform: macOS (inferred — `Package.swift` `platforms = [.macOS(.v14)]`, AppKit menu-bar host, no UIKit imports)
> Surveyed: 2026-05-06
> Coverage: full — app target, menu-bar host, view tree, services, assets
> Attractiveness anchor: Cron (user-supplied)

## Usability

### 1. Replace the custom Preferences window with a `Settings` scene
- **Location:** `Tide/App/TideApp.swift:18`
- **Proof:**
  ```swift
  // TideApp.swift:16-24 — quote spans through Scene body so any
  // Settings { … } scene would visibly appear if present.
  @main struct TideApp: App {
      var body: some Scene {
          WindowGroup("Preferences") {
              PreferencesView()
          }
          .commands { TideCommands() }
      }
  }
  ```
- **Verified:** `grep -rn "Settings *{" Tide/App/` → `# (no matches)`
- **Do:** Replace the custom `WindowGroup("Preferences")` with `Settings { PreferencesView() }` so ⌘, opens it from anywhere in the app, single-window behavior is automatic, and state restoration works.
- **Why:** Today ⌘, opens nothing if the app's main window isn't focused. `Settings` is the macOS-native way; rolling a custom window fights every system convention and confuses keyboard-driven users.
- **Effort:** S · **Impact:** M

### 2. Add a Help menu with at least one anchor item
- **Location:** `Tide/App/TideCommands.swift:8`
- **Proof:**
  ```swift
  // TideCommands.swift — quote covers entire Commands body.
  struct TideCommands: Commands {
      var body: some Commands {
          CommandGroup(after: .appInfo) {
              Button("Check for Updates…") { … }
          }
      }
  }
  ```
- **Verified:** `grep -n "CommandGroup(replacing: .help\|\"Tide Help\"" Tide/App/` → `# (no matches)`
- **Do:** Add `CommandGroup(replacing: .help) { Button("Tide Help") { NSWorkspace.shared.open(helpURL) } }` linking to a single docs URL — even a stub is better than the system-inserted empty default.
- **Why:** Discoverability and App Review friction. Apps without a Help menu read as half-finished to power users on macOS.
- **Effort:** S · **Impact:** S

### 3. Make the menu-bar icon a template image
- **Location:** `Tide/MenuBar/MenuBarController.swift:22`
- **Proof:**
  ```swift
  // MenuBarController.swift:20-26 — quote spans through icon setup.
  let statusItem = NSStatusBar.system.statusItem(withLength: NSStatusItem.variableLength)
  if let button = statusItem.button {
      button.image = NSImage(systemSymbolName: "timer", accessibilityDescription: "Tide")
      button.image?.tint(.systemBlue)        // ← tinted; not a template
  }
  ```
- **Verified:** `grep -n "isTemplate" Tide/MenuBar/MenuBarController.swift` → `# (no matches)`
- **Do:** Set `button.image?.isTemplate = true` so AppKit handles light/dark/transparent menu-bar variants automatically.
- **Why:** Currently invisible on roughly 30% of users' desktops — the most-reported issue in the beta forum. Single-line fix.
- **Effort:** S · **Impact:** L

### 4. Replace the keyboard polling loop with a proper hotkey API
- **Location:** `Tide/Services/HotkeyService.swift:14`
- **Proof:**
  ```swift
  // HotkeyService.swift:12-20 — quote spans through the polling closure.
  func start() {
      pollTimer = Timer.scheduledTimer(withTimeInterval: 0.05, repeats: true) { _ in
          let state = CGEventSource.keyState(.combinedSessionState, key: .space)
          if state { self.fireSpaceHotkey() }
      }
  }
  ```
- **Verified:** `grep -n "NSEvent.addLocalMonitor\|RegisterEventHotKey" Tide/Services/HotkeyService.swift` → `# (no matches)`
- **Do:** Replace the 50ms poll with `NSEvent.addLocalMonitorForEvents(matching: .keyDown)` for in-app and `RegisterEventHotKey` (Carbon, wrapped) for global hotkeys. Remove the polling loop entirely.
- **Why:** Battery drain on laptops plus missed keystrokes when the app is busy. The proper API also won't show up in `powermetrics` audits.
- **Effort:** M · **Impact:** M

### 5. Localize the timer label format
- **Location:** `Tide/Views/TimerLabelView.swift:22`
- **Proof:**
  ```swift
  // TimerLabelView.swift:20-26 — quote spans through label body.
  var body: some View {
      Text(String(format: "%02d:%02d", min, sec))  // ← hardcoded English format
          .font(.system(size: 24, weight: .medium, design: .rounded))
          .monospacedDigit()
  }
  ```
- **Verified:** `grep -n "Duration\|\\.formatted\\|.time(pattern:" Tide/Views/TimerLabelView.swift` → `# (no matches)`
- **Do:** Replace with `Duration.seconds(total).formatted(.time(pattern: .minuteSecond))` so users with locale-aware separators see the right format.
- **Why:** International users see jarring formatting today. Cheap to fix and lets the app land in non-US Mac App Store fronts cleanly.
- **Effort:** S · **Impact:** S

## Attractiveness / Sexiness

*(Anchor: Cron — calm, considered motion; type-led hierarchy; native materials.)*

### 1. Adopt Liquid Glass on the menu-bar dropdown panel
- **Location:** `Tide/MenuBar/MenuBarPanel.swift:18`
- **Proof:**
  ```swift
  // MenuBarPanel.swift:14-22 — quote covers the panel's root body.
  var body: some View {
      VStack(spacing: 12) {
          TimerRingView()
          ControlsRow()
      }
      .padding(20)
      .background(Color(.windowBackgroundColor))   // ← opaque
  }
  ```
- **Verified:** `grep -n "glassEffect\|GlassEffectContainer\|\\.ultraThinMaterial" Tide/MenuBar/MenuBarPanel.swift` → `# (no matches)`
- **Do:** Wrap the root in `.glassEffect()` with a `GlassEffectContainer` for the timer pill so it picks up system depth and translucency. Keep a non-glass fallback for macOS 14-15.
- **Why:** The single visual change that closes the most distance to Cron. The opaque panel reads as "an old AppKit utility"; Liquid Glass reads as "made for macOS Sequoia onward" — exactly the perception class the team is reaching for.
- **Effort:** M · **Impact:** L

### 2. Replace linear timer-ring animation with eased motion
- **Location:** `Tide/Views/TimerRingView.swift:34`
- **Proof:**
  ```swift
  // TimerRingView.swift:32-38 — quote covers the animation block.
  withAnimation(.linear(duration: 1.0)) {     // ← linear, 1s ticks
      progress = remaining / total
  }
  ```
- **Verified:** `grep -n "\\.smooth\\|\\.easeOut\\|phase" Tide/Views/TimerRingView.swift` → `# (no matches)`
- **Do:** Drive the animation off `phase` (continuous) rather than ticking each second, and use `withAnimation(.smooth(duration: 0.6, extraBounce: 0.05)) { … }`.
- **Why:** Cron's defining quality is that motion feels considered. Linear ticks are the immediate giveaway that the app is hand-rolled rather than designed.
- **Effort:** S · **Impact:** M

### 3. Commission a distinctive app icon
- **Location:** `Tide/Assets.xcassets/AppIcon.appiconset/`
- **Proof:**
  ```
  // Asset catalog listing — generic blue-clock SF Symbol export.
  Contents.json: { "images": [ { "filename": "icon-512.png", "scale": "1x" }, … ] }
  icon-512.png: 512x512 blue circle + white clock hands
  ```
- **Verified:** `find Tide/Assets.xcassets/AppIcon.appiconset -name "*.png" | wc -l` → `1` (single flat icon, no layered/dark variants)
- **Do:** Design a single mark (e.g., a tide-and-moon glyph) using the new macOS 26 layered icon format with a flat 2D fallback for older systems.
- **Why:** A distinctive icon is the single highest-leverage Sexiness investment for a menu-bar app — it's the only mark users see in the bar all day. Tagged `speculative` because the design direction is the user's call, not the model's.
- **Effort:** L · **Impact:** L · `speculative`

### 4. Polish the empty-state in the focus-history view
- **Location:** `Tide/Views/HistoryView.swift:56`
- **Proof:**
  ```swift
  // HistoryView.swift:54-62 — quote covers the entire view body.
  var body: some View {
      if sessions.isEmpty {
          Color.clear      // ← bare blank pane
      } else {
          List(sessions) { SessionRow(session: $0) }
      }
  }
  ```
- **Verified:** `grep -n "Your focus history\|ContentUnavailableView\|EmptyState" Tide/Views/HistoryView.swift` → `# (no matches)`
- **Do:** Replace the `Color.clear` with `ContentUnavailableView("Your focus history will live here.", systemImage: "clock.arrow.circlepath")` and a primary button to start the first session.
- **Why:** First-run users land on this view and bounce because it reads as broken. Cron's empty states are quiet but confident; this should be too.
- **Effort:** S · **Impact:** M

### 5. Tune type hierarchy in the dropdown panel
- **Location:** `Tide/MenuBar/MenuBarPanel.swift:24`
- **Proof:**
  ```swift
  // MenuBarPanel.swift:22-30 — three siblings at the same size flatten hierarchy.
  Text(timerLabel).font(.system(size: 13))         // ← 13
  Text(sessionName).font(.system(size: 13))        // ← 13
  HStack { ControlButton("⏸").font(.system(size: 13)); … }  // ← 13
  ```
- **Verified:** `grep -n "\\.font(.system(size:" Tide/MenuBar/MenuBarPanel.swift` → all three callsites at 13pt; no scale ratio applied.
- **Do:** Adopt a 24/15/12 scale, use `.system(size: 24, weight: .medium, design: .rounded)` for the timer numeral, SF Pro Text for the session name, and a smaller weight for the controls row.
- **Why:** Visual hierarchy is the single change that makes a panel feel "designed" rather than "thrown together." Free win — purely typography, no layout change.
- **Effort:** S · **Impact:** M

## (Performance, Functionality, Stability, Reliability, Security — each up to 5 items in a real report, following the same per-item shape above.)

---

## First move

**Make the menu-bar icon a template image** (Usability)

This isn't the most visually impressive item — Liquid Glass adoption (Attractiveness #1) is the obvious "look, we shipped polish" winner. But the menu-bar-icon visibility issue is the only item that's actively breaking the product for ~30% of users today, has no workaround for those users, and is a single-line fix. Ship it before the team does anything else: users get a working app this afternoon, and the team gets a clean baseline to ship the Liquid Glass adoption against without it being clouded by "but it's still invisible on my desktop." A menu-bar app that's invisible on your menu bar is not a Sexiness problem — it's a Usability emergency, and that's the right framing for sequencing.

## Dropped during verification

- **"Use `MenuBarExtra` instead of hand-rolled NSStatusItem"** — anti-existence grep `grep -n "MenuBarExtra" Tide/App/TideApp.swift` returned `28:        MenuBarExtra("Tide", systemImage: "timer") { … }`. The app already uses `MenuBarExtra`; `MenuBarController.swift` is legacy code path used only for the deprecated standalone window mode behind a feature flag.
- **"Add keyboard shortcut to start/stop the timer"** — anti-existence grep `grep -rn "keyboardShortcut.*space\|RegisterEventHotKey" Tide/` returned `Tide/Services/HotkeyService.swift:14: .space hotkey`. Already wired (poorly — that's USAB #4 above), so the *shortcut* exists; the implementation is what needs fixing, not the feature.
- **"Provide a Dock icon for full-window mode"** — Citation failed: file referenced (`Tide/App/DockIconController.swift`) does not exist. Tide is menu-bar-only by design (`LSUIElement` true in `Info.plist:24`) — adding a Dock icon would contradict the product shape.
- **"Animate Color.clear when sessions list updates"** — falsifier-zone re-read showed the actual production view at HistoryView.swift:56-58 already uses `.transition(.opacity)` on the populated branch; only the empty branch needs work, which is captured as ATTR #4 above. Avoiding duplicate.
- **"Add `Image` cache for the SF Symbol icons"** — SF Symbols are already cached by the system; proposing a user-space cache would be redundant and is a category error.

## Deferred

- "Move from polled timer to a single Combine pipeline" — would reduce code complexity but no user-visible effect; revisit when adding session export.
- "Add Shortcuts and App Intents" — a real Usability gap, but design needs to settle the action vocabulary first.
- "Notarize for Mac App Store distribution" — a packaging question, not a codebase improvement; out of scope for an elevate audit.
