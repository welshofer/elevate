# Example: elevate report (macOS, abbreviated)

This example shows two dimensions and the First move section in full to demonstrate shape, tone, and grounding for a macOS app. A real report contains all seven dimensions with 5 items each (35 total).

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
- **Location:** `Tide/App/TideApp.swift:18` and `Tide/Views/PreferencesView.swift`
- **Do:** A custom `WindowGroup("Preferences")` opens via a hand-rolled command. Replace with the native `Settings { PreferencesView() }` scene so ⌘, opens it from anywhere in the app, single-window behavior is automatic, and state restoration works.
- **Why:** Today ⌘, opens nothing if the app's main window isn't focused. `Settings` is the macOS-native way; rolling a custom window fights every system convention and confuses keyboard-driven users.
- **Effort:** S · **Impact:** M

### 2. Add a Help menu with at least one anchor item
- **Location:** `Tide/App/TideApp.swift` (commands)
- **Do:** No Help menu exists; the system inserts an empty one. Add `CommandGroup(replacing: .help) { Button("Tide Help") { NSWorkspace.shared.open(helpURL) } }` linking to a single docs URL — even a stub is better than the empty default.
- **Why:** Discoverability and App Review friction. Apps without a Help menu read as half-finished to power users on macOS, and the empty system-inserted Help menu is a small but constant signal of unfinished work.
- **Effort:** S · **Impact:** S

### 3. Make the menu-bar icon a template image
- **Location:** `Tide/MenuBar/MenuBarController.swift:22`
- **Do:** The status item icon is a tinted SF Symbol that's invisible against light wallpaper. Set `button.image?.isTemplate = true` (or use `Image(systemName:)` rendered with `.template` rendering mode) so AppKit handles light/dark/transparent menu-bar variants automatically.
- **Why:** Currently invisible on roughly 30% of users' desktops — the most-reported issue in the beta forum. Single-line fix.
- **Effort:** S · **Impact:** L

### 4. Replace the keyboard polling loop with a proper hotkey API
- **Location:** `Tide/Services/HotkeyService.swift:14`
- **Do:** A `Timer.scheduledTimer(withTimeInterval: 0.05, …)` polls keyboard state every 50 ms. Replace with `NSEvent.addLocalMonitorForEvents(matching: .keyDown)` for in-app and `RegisterEventHotKey` (Carbon, wrapped) for global hotkeys. Remove the polling loop entirely.
- **Why:** Battery drain on laptops plus missed keystrokes when the app is busy. The proper API is also more reliable and won't show up in `powermetrics` audits.
- **Effort:** M · **Impact:** M

### 5. Localize the timer label format
- **Location:** `Tide/Views/TimerLabelView.swift:22`
- **Do:** `String(format: "%02d:%02d", min, sec)` is hardcoded English-style. Use `Duration.seconds(total).formatted(.time(pattern: .minuteSecond))` so users with locale-aware separators see the right format.
- **Why:** International users see jarring formatting today. Cheap to fix and lets the app land in non-US Mac App Store fronts cleanly when distribution moves there.
- **Effort:** S · **Impact:** S

## Attractiveness / Sexiness

*(Anchor: Cron — calm, considered motion; type-led hierarchy; native materials.)*

### 1. Adopt Liquid Glass on the menu-bar dropdown panel
- **Location:** `Tide/MenuBar/MenuBarPanel.swift`
- **Do:** The dropdown uses an opaque `Color(.windowBackgroundColor)` fill on macOS 26+. Wrap the root in `.glassEffect()` with a `GlassEffectContainer` for the timer pill so it picks up system depth and translucency. Keep a non-glass fallback for macOS 14-15.
- **Why:** This is the single visual change that closes the most distance to Cron. The opaque panel reads as "an old AppKit utility" today; Liquid Glass reads as "made for macOS Sequoia onward" — exactly the perception class the team is reaching for.
- **Effort:** M · **Impact:** L

### 2. Replace linear timer-ring animation with eased motion
- **Location:** `Tide/Views/TimerRingView.swift:34`
- **Do:** The circular progress arc animates with default `.linear` easing, combined with 1-second ticks, so it feels mechanical. Drive the animation off `phase` (continuous) rather than ticking each second, and use `withAnimation(.smooth(duration: 0.6, extraBounce: 0.05)) { … }`.
- **Why:** Cron's defining quality is that motion feels considered. Linear ticks are the immediate giveaway that the app is hand-rolled rather than designed.
- **Effort:** S · **Impact:** M

### 3. Commission a distinctive app icon
- **Location:** `Tide/Assets.xcassets/AppIcon.appiconset`
- **Do:** Current icon is a generic blue clock. Design a single mark (e.g., a tide-and-moon glyph) using the new macOS 26 layered icon format with a flat 2D fallback for older systems.
- **Why:** A distinctive icon is the single highest-leverage Sexiness investment for a menu-bar app — it's the only mark users see in the bar all day. Tagged `speculative` because the design direction is the user's call, not the model's.
- **Effort:** L · **Impact:** L · `speculative`

### 4. Polish the empty-state in the focus-history view
- **Location:** `Tide/Views/HistoryView.swift:56`
- **Do:** When the user has no completed sessions, the view is a blank pane. Add a single quiet illustration (large SF Symbol works), a one-sentence caption ("Your focus history will live here."), and a primary button to start the first session.
- **Why:** First-run users land on this view and bounce because it reads as broken. Cron's empty states are quiet but confident; this should be too.
- **Effort:** S · **Impact:** M

### 5. Tune type hierarchy in the dropdown panel
- **Location:** `Tide/MenuBar/MenuBarPanel.swift` and `Tide/Theme/Typography.swift`
- **Do:** The panel uses three font sizes (13, 13, 13) for the timer label, the session name, and the controls — flattening hierarchy. Adopt a 24/15/12 scale, use `.system(size: 24, weight: .medium, design: .rounded)` for the timer numeral, and SF Pro Text for the rest.
- **Why:** Visual hierarchy is the single change that makes a panel feel "designed" rather than "thrown together." Free win — purely a typography update with no layout change.
- **Effort:** S · **Impact:** M

## (Performance, Functionality, Stability, Reliability, Security — each 5 items in a real report.)

---

## First move

**Make the menu-bar icon a template image** (Usability)

This isn't the most visually impressive item — Liquid Glass adoption (Attractiveness #1) is the obvious "look, we shipped polish" winner. But the menu-bar-icon visibility issue is the only item that's actively breaking the product for ~30% of users today, has no workaround for those users, and is a single-line fix. Ship it before the team does anything else: users get a working app this afternoon, and the team gets a clean baseline to ship the Liquid Glass adoption against without it being clouded by "but it's still invisible on my desktop." A menu-bar app that's invisible on your menu bar is not a Sexiness problem — it's a Usability emergency, and that's the right framing for sequencing.

## Deferred

- "Move from polled timer to a single Combine pipeline" — would reduce code complexity but no user-visible effect; revisit when adding session export.
- "Add Shortcuts and App Intents" — a real Usability gap, but design needs to settle the action vocabulary first.
- "Notarize for Mac App Store distribution" — a packaging question, not a codebase improvement; out of scope for an elevate audit.
