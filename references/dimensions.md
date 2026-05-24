# Dimensions Reference

Detailed lenses for each of the seven dimensions, plus platform-specific cues to ground recommendations in real signals.

## Table of contents

- [Platform cues](#platform-cues)
- [Performance](#performance)
- [Functionality](#functionality)
- [Stability](#stability)
- [Reliability](#reliability)
- [Security](#security)
- [Usability](#usability)
- [Attractiveness / Sexiness](#attractiveness--sexiness)

## Platform cues

| Signal | Likely platform |
|---|---|
| `package.json` with React / Next / Vue / Svelte / Solid / Angular / Remix | Web |
| `index.html` + `vite.config.*` / `next.config.*` / `webpack.config.*` / `astro.config.*` | Web |
| `*.xcodeproj` / `*.xcworkspace` with macOS deployment target, AppKit imports | macOS |
| `*.xcodeproj` / `*.xcworkspace` with iOS deployment target, UIKit / SwiftUI on iOS | iOS |
| `Package.swift` — read `platforms` array; trust this over filename heuristics | macOS / iOS |
| Multiple stacks (e.g., a web frontend + a Swift backend, or an Electron wrapper) | Mixed — pick the surface the user is asking about, or ask once |

Read manifests first; trust runtime imports over filename guesses. If the repo has both a web frontend and a native client, ask the user which surface to lift up before producing 35 items for the wrong one.

## Performance

**Definition:** Does it feel fast under realistic load?

| Platform | What to look for |
|---|---|
| Web | Bundle size, First Contentful Paint, hydration cost, image optimization, network waterfall, unnecessary re-renders, blocking scripts, font loading strategy, virtualization on long lists, code-splitting boundaries |
| macOS | Launch time, scrolling jank, memory footprint, SwiftUI body churn / `@Observable` over-invalidation, Instruments hot paths, blocking work on main, heavy view hierarchies, AppKit drawing inefficiencies |
| iOS | Cold launch, scrolling jank in `UICollectionView` / SwiftUI `List` / `LazyVStack`, memory pressure, image decoding on main thread, async-image strategy, cell-reuse correctness, animation frame drops |

Spot the top 5 by reading: build configs, the largest source files, list/feed views, image-loading code, top-level layout/render code, recently-added features.

## Functionality

**Definition:** Does the product do what users came to do?

Universal lens — look for:

- Features partially implemented (TODO, stub, "coming soon") that the rest of the product implies should exist.
- User flows that have a happy path but no recovery (sign-in works, sign-out doesn't; create works, delete is broken).
- CRUD asymmetries — create without delete, read without search, edit without undo.
- States the UI exposes but the backend can't represent (or vice versa).
- Settings/preferences referenced in UI strings but not actually wired through.
- Empty/error/loading states that fall back to a blank screen.

Spot the top 5 by reading: route/screen lists, action handlers, view-model state machines, in-code TODOs and FIXMEs, feature flags, settings schemas.

## Stability

**Definition:** Doesn't crash or break under **normal** conditions.

| Platform | What to look for |
|---|---|
| Web | Missing error boundaries, unhandled promise rejections, runtime type assertions on untrusted JSON, mixed `async`/callback patterns, console errors in normal flows, dependency version drift |
| macOS / iOS | Force-unwraps (`!`), `try!`, force-casts (`as!`), retain cycles, unchecked array indexing, threading violations on `@MainActor` state, missing nil-checks at API boundaries, Swift 6 concurrency warnings ignored |

If the project has a crash reporter, check it. The top 5 here should reflect actual crash signal where available, not just code smell.

Spot the top 5 by reading: API/network boundary code, view models, state restoration, error handlers, recent crash reports if available.

## Reliability

**Definition:** Behaves correctly under **adverse** conditions.

Universal lens:

- **Network**: timeout behavior, retry policy with backoff, idempotency keys, partial-failure handling, offline UX, request deduplication.
- **State**: conflict resolution on concurrent writes, data migration paths, cache invalidation, recoverable corruption, schema versioning.
- **Background work**: cancellation, task expiry (iOS `BGTaskScheduler`), service-worker lifecycle (web), sleep/wake transitions (macOS), low-power mode behavior.

Stability is "doesn't break"; Reliability is "recovers when something else breaks." Keep them distinct: when one issue fits both, prefer **Reliability** when the trigger is environmental and **Stability** when the trigger is internal.

Spot the top 5 by reading: network clients, retry helpers, persistence layers, sync code, background-task registrations, migration scripts.

## Security

**Definition:** Attack surface, secrets handling, auth/authz, dependency posture.

| Platform | What to look for |
|---|---|
| Web | XSS sinks, CSRF posture, secrets in client bundles, dependency CVEs (`npm audit` / `yarn audit`), CORS misconfig, auth-token storage (cookies vs localStorage), Content Security Policy, input validation on API boundaries |
| macOS | Hardened runtime entitlements, sandbox profile, code signing, ATS exceptions, keychain misuse, sensitive logs, privileged helper tools, XPC service surface |
| iOS | ATS exceptions, keychain access groups, URL-scheme handlers, App Transport Security, third-party SDK data flows, screenshot/biometric protections on sensitive views, App Privacy manifest accuracy |

Spot the top 5 by reading: auth code, network configuration, secret loaders, entitlements / `Info.plist`, dependency manifests with known-vulnerable versions, deep-link handlers.

## Usability

**Definition:** Easy and pleasant to operate.

| Platform | What to look for |
|---|---|
| Web | WCAG conformance (contrast, alt text, ARIA, focus management, keyboard nav), responsive breakpoints, loading/empty/error states, form validation feedback, undo/recovery, browser back-button correctness |
| macOS | Native conventions (menu bar, keyboard shortcuts, drag/drop, services), AppKit/SwiftUI idioms, Settings scene, Liquid Glass on macOS 26+, window management, Help menu, system appearance support |
| iOS | VoiceOver labels, Dynamic Type, dark mode, navigation patterns (push/sheet/modal correctness), gestures, haptics, App Intents, Shortcuts/Siri/Spotlight surfaces, widgets, Live Activities, share sheet |

Spot the top 5 by reading: top-level navigation, forms, lists, settings, accessibility identifiers, localization files, gesture handlers.

## Attractiveness / Sexiness

**Definition:** Does it feel premium? Does using it spark a small "ooh"?

This dimension is intentionally subjective but not vague. Concrete things to assess:

- **Visual system**: hierarchy, type scale, color tokens, spacing rhythm, density choices.
- **Motion**: durations, easing, purpose. Are transitions intentional or default?
- **Materials**: native blurs, shadows, depth, Liquid Glass on macOS / iOS 26+.
- **Micro-interactions**: hover/press states, loading shimmer, success affordances, drag previews.
- **App icon and marketing surface**: store listing, screenshots, marketing site quality.
- **Onboarding**: does the first run delight or drag?
- **Empty/zero states**: does an empty inbox/feed feel intentional or unfinished?

**Anchor pattern.** If the user (or the product team) has named a peer the product should feel like — Linear, Things 3, Cron, Notion, Arc, Raycast, Things, Bear, etc. — use it as the Attractiveness anchor and frame each item as "close the gap to the anchor in this specific way." If no anchor was supplied, infer one from the product's category and observed direction, name it explicitly in the report, and proceed. Without an anchor, this dimension drifts into "make it nicer," which is the failure mode to avoid.

Spot the top 5 by inspecting: rendered screens (rendered or described), design tokens, animation/transition code, app icon assets, onboarding flow, empty/error/loading states, marketing surface if accessible.
