# Gas Blasters '82 — Standing Codex / Agent Instructions

**Target:** Stock Atari 800XL (64 KB), native NMOS 6502 code in Atari XEX format. Python is permitted for offline builds, tooling and tests; it does not run on the Atari.

## Read before implementing

- [README.md](README.md) — current playable baselines, release tags, and build/launch commands.
- [Repository workflow](docs/REPOSITORY_WORKFLOW.md) — design authority, concise prompts, branch/tag conventions, acceptance and closeout.
- [Whole-game design](docs/GAME_DESIGN.md), [Stage 1 design](docs/STAGE1_DESIGN.md), and [Stage 2 design](docs/STAGE2_DESIGN.md) — authoritative approved gameplay requirements and acceptance criteria. Read the section named in the current assignment; older version sections are historical unless expressly designated.
- [Technical design](docs/TECHNICAL_DESIGN.md), [art inventory](docs/ART_ASSETS.md), [Stage 1 regression checklist](docs/STAGE1_REGRESSION_CHECKLIST.md), [deferred work](docs/STAGE1_DEFERRED_WORK.md), and [TODO](docs/TODO.md) — relevant implementation constraints, tests, and open work.

## Design authority and prompts

- **One source of truth:** Approved functional behavior, numeric tuning, scope exclusions and acceptance criteria live in the appropriate design document, not in this file or the implementation prompt.
- **Minimal prompts:** Identify the milestone, existing branch, authoritative design section, execution boundaries and completion report. Do not routinely add separate Codex prompt Markdown files.
- **Ambiguities:** Report missing or contradictory functional requirements for user approval. Make technical implementation decisions within approved scope; do not invent gameplay requirements or change accepted designs silently.
- **Historical material:** Archived specs and handoffs are references, not instructions to reimplement past milestones.

## Standing engineering rules

- **Platform and memory:** Use valid Atari 6502 instructions and inspect real XEX load segments, zero-page/RAM allocations, OS/CIO, ANTIC/DLI, GTIA PMG, POKEY, screens/fonts, buffers and interrupt/cycle budgets before modifying them.
- **Preserve accepted baselines:** Never overwrite historical XEXs, source, test outputs, manifests or published release tags. Preserve approved behavior unless the current design explicitly changes it; follow the relevant stage design and regression checklist for exact details.
- **Version and branch:** Use the current authorized feature/fix branch; inspect live branches/tags before creating one. Produce reproducible, separately versioned implementation artifacts. Do not merge, tag, delete branches or change accepted release refs without user authorization.
- **Test honestly:** Run the relevant native CPU tests, validation suites, historical regressions, integrity/memory/cycle checks and emulator checks where available. Distinguish build/CPU tests from actual Atari800 visual/audio testing and physical hardware. Report **NOT RUN** whenever appropriate.
- **Deliver clearly:** Report the branch and commit, exact XEX path, reproducible build/test commands and results, test coverage gaps, known limitations and a focused user Atari800 playtest checklist. Update the authoritative documents only when their requirements or implementation evidence actually change.

## Current accepted checkpoints

- **Stage 1:** Standalone gameplay prototype accepted at immutable tag `stage1-v0.5`. Read [Stage 1 design](docs/STAGE1_DESIGN.md) for exact behavior and [deferred work](docs/STAGE1_DEFERRED_WORK.md) for outstanding polish.
- **Stage 2:** Standalone off-road driving prototype accepted at immutable tag `stage2-v0.4` (commit `4760ef4a65e9f9f2c68220023061febfb84bcd46`). See [Stage 2 §28–29](docs/STAGE2_DESIGN.md) for approved mechanics and user acceptance, and [v0.4 acceptance record](assets/stage2_v04/acceptance.json) for machine-readable release status. This does **not** mean Stage 1 and Stage 2 have been integrated into a complete game.
- **Next milestone:** Not yet approved. Scope and branch must be explicitly established in the design workflow before coding.

## Validation evidence vs. acceptance

Versioned `manifest.json` and `validation.json` files are **historical build-time records**; do not retroactively change an earlier test result or `accepted: false` snapshot after user playtesting. Record subsequent player acceptance separately in an `acceptance.json` file, with the source, date, release commit, executable checksum and unverified test modes. See [repository workflow](docs/REPOSITORY_WORKFLOW.md).
