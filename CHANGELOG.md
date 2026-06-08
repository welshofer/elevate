# Changelog

All notable changes to this project will be documented here. This project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html) loosely — the skill's behavioral contract is the primary "API."

## [Unreleased]

### Added
- Verification/grounding pass: candidates are gathered (7–10 per dimension), then verified against three grounding checks (quoted proof, anti-existence grep with verbatim output, citation-resolves) before entering the report. Rejected candidates are listed in a new required `Dropped during verification` section.
- Per-item **Proof** (quoted excerpt from the cited file) and **Verified** (the literal search command and its verbatim output) fields.
- `allowed-tools` frontmatter (`Read, Grep, Glob, Bash, Write`) — withholds `Edit`/`NotebookEdit` so the skill cannot modify project files.

### Changed
- The 5-item-per-dimension contract is now "up to 5" — a dimension states the count and reason when verification drops it below 5, rather than padding.
- `references/output-format.md`, all three `examples/`, and `README.md` updated to the verification model.

## [0.1.0] — 2026-05-24

Initial public release.

### Added
- `SKILL.md` — seven-dimension audit skill with a strict 5-item-per-dimension contract and a required First move.
- `references/dimensions.md` — per-dimension lenses (Performance, Functionality, Stability, Reliability, Security, Usability, Attractiveness/Sexiness) with platform cues for web, macOS, and iOS.
- `references/output-format.md` — report shape, tagging conventions (effort and impact as S/M/L), file-citation format, and common output failure modes.
- `examples/sample-report.md` — abbreviated iOS example (Performance, Functionality).
- `examples/sample-report-macos.md` — abbreviated macOS example (Usability, Attractiveness/Sexiness).
- `examples/sample-report-web.md` — abbreviated web example (Reliability, Security).
- `README.md`, `LICENSE` (MIT), `CONTRIBUTING.md`.
