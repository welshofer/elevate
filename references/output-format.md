# Output Format Reference

Report shape, tagging conventions, length guidance, and what good looks like.

## Report shape

```markdown
# Elevate Plan: <project name>

> Platform: <web | macOS | iOS | mixed>
> Surveyed: <YYYY-MM-DD>
> Coverage: <full | partial — name any unscanned areas>
> Attractiveness anchor: <peer product, e.g., "Linear" — or "inferred: <peer>" if not user-supplied>

## Performance

### 1. <Title>
- **Location:** <path/to/file.ext:LN | flow name>
- **Proof:**
  ```
  <quoted 1-5 lines from the cited location — the actual code, preserving indentation,
   and for "X is missing" claims wide enough to include the closing `}` where X would
   appear if present (the falsifier zone — see SKILL.md grounding rule 4)>
  ```
- **Verified:** `<the literal grep / search command you ran>` → <verbatim stdout, or `# (no matches)`>
- **Do:** <specific action — 2-4 sentences naming files, functions, or APIs>
- **Why:** <impact on user/system — 1-2 sentences>
- **Effort:** S | M | L · **Impact:** S | M | L

### 2. ...
(Repeat for all 5 items)

## Functionality
(5 items)

## Stability
(5 items)

## Reliability
(5 items)

## Security
(5 items)

## Usability
(5 items)

## Attractiveness / Sexiness
(5 items)

---

## First move

**<Item title>** (from <dimension>)

<One paragraph — why this is the single highest-leverage item to ship first, what it unblocks, why it beats the others. Be specific; do not hedge.>

## Dropped during verification

- <candidate title> — <reason: "already in place: <grep result>", "mislocated: cited line is a comment", "cited code does something else: <one-line>", etc.>
- <candidate title> — <reason>
- (If zero candidates were dropped, write: "No candidates dropped — every item passed the three grounding checks on first read. This is unusual; double-check the verification was actually performed.")

## Deferred (optional)

- <one-line item> — <why deferred>
- <one-line item> — <why deferred>
```

## Tagging conventions

**Effort:**
- `S` — under a day for one engineer
- `M` — 1-5 days
- `L` — more than a week, or requires coordination across people/teams

**Impact:**
- `S` — local polish or papering over a small irritation
- `M` — meaningful improvement that users or developers will notice
- `L` — moves the product into a different perception class (faster, safer, more credible, more loved)

Both axes are estimates — be honest, not flattering. Resist the urge to tag everything `M/M`.

## Length per item

3-6 sentences total across **Do** and **Why**. Long enough to be specific, short enough that the reader can scan all 35 in one sitting.

## File-citation format

- Use `path/to/file.ext:LN` when a single line is the right anchor.
- Use `path/to/file.ext` when the whole file matters.
- Name a flow ("the sign-in flow", "onboarding") only when no single file is load-bearing.
- Never cite a directory alone — go one level deeper.

## What good looks like

- A reader should be able to go straight to the cited file, find the `Proof:` excerpt verbatim, and start work.
- A skeptical reader should agree the item belongs in the **top 5** of its dimension — not just "true and worth doing some day."
- The First move should feel like an obvious choice in retrospect: high impact, reasonable effort, unblocks other items, and resolves the most-painful symptom users currently experience.
- The Deferred section is a quality signal — if it's empty, the model probably padded the top 35 with weak items.
- A `Proof:` field that paraphrases rather than quotes the cited code is a red flag — the author probably didn't read the file.
- A `Dropped during verification` section with 3-8 entries reads as rigorous. Zero entries reads as "verify pass skipped" — calibration on real codebases shows ~30-40% of un-verified candidates fail grounding checks, so zero drops on a non-trivial codebase is almost always wrong.

## Common output failure modes

| Symptom | Fix |
|---|---|
| Generic advice ("improve performance," "add tests") | Replace with file-and-function-grounded items. If the codebase doesn't support 5 grounded items in a dimension, state the count honestly — do not pad with speculation. |
| All items tagged `M/M` | Recalibrate. A real top-5 has a mix; if everything is `M/M`, the prioritization wasn't done. |
| First move is a category, not an item | Pick one of the 35 by name. "Improve onboarding" is a category; "Replace the empty-state on `Inbox.tsx:118` with a single-screen tutorial" is an item. |
| Same issue appears under two dimensions | Deduplicate. Pick the primary lens once. |
| Sexiness items are all "make it nicer" | Use the anchor pattern in `dimensions.md` — frame each item as closing the gap to a specific peer. |
| Item proposes a fix that's already in place | Grep the cited file for the proposed pattern BEFORE writing the item. If the guard/method/flag/actor matching the proposed fix already exists, drop the finding. Most "missing feature" claims on polished codebases are wrong. |
| Cited line doesn't contain the claimed code | Re-read the file at the cited line. The `Proof:` excerpt must appear verbatim within ±5 lines of the citation. If you can't quote it, the citation is mislocated — re-find or drop. |
| `Proof:` field is a paraphrase, not a quote | Re-open the file. Copy 1-5 contiguous lines that demonstrate the issue. A paraphrased proof is unverifiable and almost always wrong. |
| `Verified:` field paraphrases grep output ("grep found only line N") | Run the grep again and paste the actual stdout. Paraphrased grep results were the dominant failure mode — they hide real matches that would have killed the finding. If a match exists outside the cited lines, the finding is "already done." |
| Proof quote ends just before the falsifier line | "View Y has no .accessibilityLabel" with a proof quote that stops 2 lines before the closing brace will miss `.accessibilityLabel(…)` chained on the outer container. Widen the quote to include the closing `}` of Y so the proof can actually be falsified. |
| Speculative items dominate a dimension | The `speculative` tag is for items with a real code anchor whose interpretation is uncertain — not for pure inference. Drop the item if you can't anchor it. |
