# Changelog

All notable changes to this project are listed here. Versions follow
[Semantic Versioning](https://semver.org/), and the version lives in
`.claude-plugin/plugin.json`.

## 2026-12-14

### Added

- Added `client/design-critique-reviewer` to the reviewer kit: a Facta-Dev
  customization of the ei2
  [`specialist-design`](https://facta.dev/products/ei2) design-methodology
  audit mode (MIT), re-anchored to this pack's state-hoisting, screen-state,
  Compose accessibility and device-tier contracts; provenance recorded in
  `.claude/agents/client/CREDITS.md`.

### Changed

- The cross-repo playbook registry (`.claude/rules/playbooks.md`) and the
  README now read **twenty-one implementations** of the 1:n series
  ([`ai-coding-playbook`](https://github.com/Facta-Dev/ai-coding-playbook) as
  the 1): [`beautiful-devops-cli`](https://github.com/Facta-Dev/beautiful-devops-cli),
  [`beautiful-devops-mobile`](https://github.com/Facta-Dev/beautiful-devops-mobile)
  and [`beautiful-devops-extension`](https://github.com/Facta-Dev/beautiful-devops-extension)
  joined as companions, and the Siblings section links the full twenty-one.
  This is the 2026-12-14 sibling-registry sweep across the series.
- Established the changelog convention: every change to this repository ships
  a dated entry here in the same change; `README.md` carries the synthesis and
  link.

## [Unreleased]

## [0.1.2] - 2026-12-14

Released with this date's content: see the details below.


- Added an Open Code Review (`ocr`) pre-pass to the `review` skill: `ocr delegate preview|rule` selects the reviewable files and seeds the rule set, and a native `ocr review --model <tier>` pass can fold its line-level findings into the verdict.
- Added [`beautiful-devops`](https://github.com/Facta-Dev/beautiful-devops) as the fifteenth implementation; the series now reads fifteen implementations in the README and routing rule. The kit count stays thirteen.

- Added [`beautiful-mcp`](https://github.com/Facta-Dev/beautiful-mcp) as the fourteenth implementation; the series now reads fourteen implementations in the README and routing rule. The kit count stays thirteen.

- Documented the pre-code design contract ([`PLAYBOOK_BLUEPRINT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_BLUEPRINT.md)) in the routing rule and README; corrected the series count to thirteen.

### Added

- **Three skills for native Android.** `android-best-practices` steers new
  code toward a sacred main thread, Gradle modules that enforce the
  domain/data/ui/app layers, UDF with `UiState`/`UiEvent`/effects, Navigation
  3 and validated deep links, Room/DataStore and the WorkManager outbox, FCM,
  Keystore secrets, baseline/startup profiles and the low-end performance
  budget. `android-review` reviews a screen, ViewModel, module graph,
  Room/WorkManager path, deep link, FCM handler or diff and ranks architecture
  and main-thread contracts first. `android-port` ports a React Native, web,
  Java/XML Views or legacy screen to Kotlin + Compose.
- **A drop-in detekt and ktlint config.** `lints/detekt.yml` pins the
  coroutine, complexity, bug, naming, style and exception rules with zero
  issues; `lints/.editorconfig` is the ktlint formatting contract.
- **A Kotlin example and proof gates.** `examples/minimal/` is a Kotlin/JVM
  UDF ViewModel with JUnit tests; `scripts/check-build.sh` runs Gradle test +
  detekt when Gradle is installed. `scripts/check-lints.sh` runs detekt on the
  clean control and the violation harness, with a visible SKIP when the tool
  is absent.
- **A validator and a test suite.** `scripts/check-skill.py` checks
  frontmatter, links, eval cases and the plugin manifests; the offline
  `scripts/check-examples.py` balances every Kotlin block; `tests/` covers the
  validator, wording, lints config and gates.
- **A worked review.** `examples/review-inventory.md` shows the report shape
  and the architecture-first ranking on a small Compose inventory screen.

[Unreleased]: https://github.com/Facta-Dev/beautiful-android/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/Facta-Dev/beautiful-android/compare/v0.1.1...v0.1.2
