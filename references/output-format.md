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

<One paragraph — why this is the single highest-leverage item to ship first, what it unblocks, why it beats the other 34. Be specific; do not hedge.>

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

- A reader should be able to go straight to the cited file and start work.
- A skeptical reader should agree the item belongs in the **top 5** of its dimension — not just "true and worth doing some day."
- The First move should feel like an obvious choice in retrospect: high impact, reasonable effort, unblocks other items, and resolves the most-painful symptom users currently experience.
- The Deferred section is a quality signal — if it's empty, the model probably padded the top 35 with weak items.

## Common output failure modes

| Symptom | Fix |
|---|---|
| Generic advice ("improve performance," "add tests") | Replace with file-and-function-grounded items. If the codebase doesn't support 5 grounded items in a dimension, mark gap-fillers `speculative`. |
| All items tagged `M/M` | Recalibrate. A real top-5 has a mix; if everything is `M/M`, the prioritization wasn't done. |
| First move is a category, not an item | Pick one of the 35 by name. "Improve onboarding" is a category; "Replace the empty-state on `Inbox.tsx:118` with a single-screen tutorial" is an item. |
| Same issue appears under two dimensions | Deduplicate. Pick the primary lens once. |
| Sexiness items are all "make it nicer" | Use the anchor pattern in `dimensions.md` — frame each item as closing the gap to a specific peer. |
