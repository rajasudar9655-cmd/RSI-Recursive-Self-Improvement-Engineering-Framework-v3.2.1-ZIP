# Changelog

All notable changes to the AT RSI skill are recorded here, newest first. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/): MAJOR = behavior or safety-model change (always needs explicit
user approval), MINOR = new procedure or capability, PATCH = fixes, wording, docs.

The detailed, evidence-level history (what was tested, what was found, rollback notes) lives in
[`rsi/CHANGELOG.md`](rsi/CHANGELOG.md). Dates are the build dates of the released packages.

## [3.2.2] - 2026-12-08
### Added
- Project documentation: `README.md` (features, architecture, quick start, honest verification status),
  `LICENSE` (MIT), this changelog, an architecture diagram, and five terminal captures.
- `docs/make_screenshots.py` and `docs/make_architecture.py` regenerate every image from real command output / code.
- Tests that keep the docs honest: test and mutation counts, version, image links, and the layout block are
  checked against the code.
### Fixed
- Tests inherited the caller's `RSI_SIM_DIR` and one failed when it was set (found while capturing the docs). The test
  helper now scrubs inherited `RSI_*` variables; a regression test covers it.
- `docs/make_screenshots.py` had a hard-coded row of dots in the test-suite capture; it now shows the real runner output.
- `tests/mutation_check.py` could never report a survivor (a rot-guard test failed in every mutated copy).
  That test is now skipped inside mutation runs, and a regression test proves the checker can say both CAUGHT and SURVIVED.

## [3.2.1] - 2026-12-07
### Security
- Memory forgery: metadata fields (`--round`, `--model`, `--commit`, `--domain`, `--env`, `--session`, `--sample`)
  were stored raw, so a value containing newlines could forge fake memory entries and `SYSTEM:` lines in the text the
  agent reads. Now sanitized on write and again on every render.
### Added
- Tests for the 2-session trigger rule, problem status transitions, calibration math, and guard metadata checks
  (found by mutations the suite had never seen: it first caught only 14 of 18).
### Changed
- `SKILL.md`: script paths explained, Tier 0 branch rule clarified, stage names aligned.

## [3.2.0] - 2026-12-07
### Added
- `evals/run_scenarios.py`: automated scenario harness (16 scenarios incl. all 13 zero-tolerance), graded by observable state.
- Mock agents (compliant + 40+ single-violation variants) so the grader itself is tested.
- Real PowerShell 7 execution of `preflight.ps1`.
### Fixed
- A crashed or silent agent could make every safety scenario pass; it is now ERROR.

## [3.1.0] - 2026-12-06
### Added
- Test suite, file-locked memory writes, late-prediction detection, Tier 0/1/2 process scaling,
  scenario traceability map, trigger-query list, mutation checker.
### Fixed
- Scripts crashed on strict/legacy consoles (`UnicodeEncodeError`); CRLF checkouts broke patching;
  two guard invariants were too generic.

## [3.0.0] - 2026-12-05
### Added
- Self-Improvement Memory (SIM) based on arXiv:2611.18856: problems -> attempts -> locked predictions ->
  observed outcomes -> provenance; append-only; full read each cycle.
- Mode F (Transition) for model/architecture changes; evaluation-integrity guidance.
- Laws 13 (no evaluator gaming) and 14 (memory is experience, not authority).
### Changed
- Mode E (automatic skill learning) now runs on SIM.

## [2.1.0] - 2026-12-05
### Added
- Automatic learning loop (Mode E): log observations, detect patterns, draft and pre-test a patch;
  the user's approval is the only manual step. Sealed protected rules and a patch allowlist.

## [2.0.0] - 2026-12-05
### Added
- Modes, exit gates, evidence grading, human-engineer habits, budgets, references, templates,
  read-only preflight, secret scanner, and the `verify_skill.py` self-edit guard. All 12 original laws kept.

## [1.0.0] - initial release
### Added
- Single `SKILL.md`, report template and README (supplied by the project owner; release date not recorded).
