---
name: elevate
description: Audit a codebase end-to-end and produce a top-5-per-dimension improvement plan across seven lenses (Performance, Functionality, Stability, Reliability, Security, Usability, Attractiveness/Sexiness), calibrated to web/macOS/iOS. Each item cites a specific file or flow with effort and impact tags; the report ends with one recommended first move. Use when the user asks to elevate the codebase, do a thorough review, build an improvement plan, audit the product, find what's lacking, list top fixes, make this app better, or invokes /elevate. Do NOT use for single-file code review, security-only audits, build-time optimization only, or presentation deck review.
---

# Elevate

Produce one focused improvement plan: 5 specific, well-grounded items per dimension across seven lenses. The output is a plan, not implementation. Each item names a specific file, function, or flow; states what to do, why it matters, effort, and impact; and the whole report ends with one recommended first move.

## When to use

Use this skill for whole-product audits where the goal is a prioritized, multi-axis improvement plan — not a single-aspect review. Output is calibrated to the project's platform (web, macOS, iOS, or a mix detected from the repo).

Do not use for:

- Single-file code review or refactor — use a dedicated single-file review skill.
- Security-only audits — use a dedicated security-review skill.
- Build-time optimization only — use a dedicated build-optimization skill.
- Presentation deck review — use a dedicated deck-review skill.

## Core workflow

1. **Detect the platform.** Read the project root for `package.json`, `*.xcodeproj`, `Package.swift`, `Info.plist`, framework configs, and lockfiles. Classify as web, macOS, iOS, or mixed and record the reasoning. Detection cues: `references/dimensions.md` (Platform cues section). If the user has already named a peer the product should feel like ("Linear", "Things 3", "Raycast"), record it as the **Attractiveness anchor**.

2. **Survey the codebase.** Read entry points, top-level configs, key feature directories, dependency manifests, and recent commit history. Open enough files to ground later recommendations in real names and paths — not generic advice. Aim for breadth here, not depth in any single file. If the codebase is too large to survey end-to-end in one pass, prioritize entry points + most-recently-modified files + manifests, and explicitly flag the unscanned areas in the report's Coverage line.

3. **Analyze each dimension.** Walk the seven dimensions in order. For each, identify the top 5 highest-leverage improvements grounded in observed code. Use the per-dimension lenses in `references/dimensions.md`.

4. **Deduplicate and synthesize.** A single issue often touches multiple dimensions (e.g., a fragile auth flow is both Stability and Security). Assign each issue to its primary lens once. Then produce the final report per `references/output-format.md`, ending with **one recommended first move** — the single highest-leverage item to ship first, picked from the 35.

End-to-end shape: `examples/sample-report.md`.

## Dimensions

| Lens | One-line definition |
|---|---|
| Performance | Speed, smoothness, resource cost — does it feel fast under realistic load? |
| Functionality | Feature completeness — does it do what users came to do? |
| Stability | Doesn't crash or break under **normal** conditions (no force-unwraps, error boundaries, sane defaults). |
| Reliability | Behaves correctly under **adverse** conditions (retries, offline, idempotency, recovery, data integrity). |
| Security | Attack surface, secrets handling, auth/authz, dependency CVEs, platform security posture. |
| Usability | Easy and pleasant to operate — accessibility, navigation, discoverability, error recovery, native conventions. |
| Attractiveness / Sexiness | Visual polish, motion, materials, micro-interactions, app icon, onboarding delight — does it feel premium? |

The Stability/Reliability split is deliberate — keep them distinct so the report doesn't double-count the same issue. If an issue fits both, prefer **Reliability** when the trigger is environmental (network, offline, concurrency, hardware) and **Stability** when the trigger is internal (logic bugs, force-unwraps, missing error boundaries). Detail in `references/dimensions.md`.

## Output contract

- Exactly 5 items per dimension. Not 4, not 6.
- Each item must cite at least one specific file, function, flow, or component (e.g., `src/auth/SignIn.tsx:42`, `Sources/AuthClient/AuthClient.swift`, "the onboarding flow"). No generic advice.
- Each item is tagged `effort: S | M | L` and `impact: S | M | L` — see `references/output-format.md`.
- Each item includes: title, location, what to do (specific), why it matters, effort, impact.
- Final required section: **First move** — one item picked from the 35, with a one-paragraph justification of why it ships first.
- Final optional section: **Deferred** — items considered but cut from the top 35, one line each with the reason.

Full report shape, tagging conventions, and length guidance: `references/output-format.md`.

## Non-negotiable constraints

- This skill produces a plan, not code changes. Do not edit project files unless the user explicitly asks for follow-up implementation.
- Recommendations must be grounded in observed code. If a dimension has fewer than 5 real findings, say so explicitly and tag the gap-fillers `speculative` rather than padding with generic advice.
- The seven dimensions are fixed. Do not add, remove, merge, or rename them — even if the codebase makes one feel thin.
- The First move must be one specific item, not a category or a vague directive.
- Do not iterate, refine, or self-critique past one pass. Produce the report once.

## Stopping conditions

- One survey pass, one analysis pass, one synthesis pass. Do not loop.
- If the platform cannot be confidently classified after reading the manifests, ask the user once before proceeding.
- If the user supplied an Attractiveness anchor that conflicts with the detected platform (e.g., "feel like Things 3" for a web app), note the mismatch in the report and adapt the anchor's principles rather than copying surface details.

## Troubleshooting

| Situation | What to do |
|---|---|
| Codebase too large to survey end-to-end | Prioritize entry points + most-recently-modified files + manifests. Flag unscanned areas in the report's `Coverage:` line. |
| Platform unclear after reading manifests | Ask the user once. Do not guess. |
| User-supplied Attractiveness anchor conflicts with detected platform | Note the mismatch in the report; adapt the anchor's principles, don't copy its surface details. |
| Fewer than 5 grounded findings in a dimension | Say so explicitly. Tag gap-fillers `speculative`. Do not pad with generic advice. |
| Same issue fits two dimensions | Apply the Stability/Reliability tie-breaker (Stability = internal trigger; Reliability = environmental). Assign once, dedupe before responding. |
| User-supplied anchor is unfamiliar (obscure peer product) | Ask the user once for 2-3 traits they want to borrow (motion vocabulary, density, materials). Do not invent traits from the name alone. |

## Before responding, confirm:

- Exactly 7 dimension sections, in the canonical order (Performance, Functionality, Stability, Reliability, Security, Usability, Attractiveness/Sexiness).
- Exactly 5 items in each dimension. Not 4, not 6.
- Every item cites at least one file path, `file:line`, or named flow — no items grounded only in generic advice.
- Every item has both an effort tag (`S | M | L`) and an impact tag (`S | M | L`); not every item is `M/M`.
- A First move section exists, names one specific item from the 35 by title, and includes a one-paragraph justification.
- No issue appears under two dimensions — duplicates have been resolved to a single primary lens (using the Stability/Reliability tie-breaker rule when both apply).
- Speculative gap-fillers (if any) are explicitly tagged `speculative`, not silently padded with generic advice.

If any check fails, fix the report before responding. Do not ship a partial or off-contract plan.

## Output destination

Print the full report inline. If the user asks to save it, write to `elevate-plan-{YYYYMMDD}.md` in the project root unless they specify another path. Do not silently create files.
