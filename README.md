# AT RSI Skill — v3.2.2

![version](https://img.shields.io/badge/version-3.2.2-blue) ![license](https://img.shields.io/badge/license-MIT-green) ![python](https://img.shields.io/badge/python-3.7%2B-blue) ![dependencies](https://img.shields.io/badge/dependencies-none-lightgrey)

A portable **Agent Skill** that lets an AI assistant (AT) improve its *own* code, tools, prompts and processes the
way a careful engineering team would: inspect first, reproduce before fixing, change one small thing, say what you
expect *before* testing, verify, review your own diff, remember what happened, and report honestly. It runs inside
hard limits that the assistant cannot quietly remove.

![RSI skill architecture](docs/img/architecture.png)

> **What it is not.** It is instructions plus helper scripts, not a new model and not a permission grant. It does not
> change model weights, run in the background, or modify AT without the user in command. AT's permission engine stays
> authoritative.

## Features

| Feature | What it gives you |
|---|---|
| **Bounded 10-stage cycle** | Target → Inspect → Diagnose → Select → Workspace → Implement → Verify → Review → Record → Report, each with an exit gate. Max 3 cycles per session; stop rules; small diffs. |
| **Six modes** | A Audit, B Improve, C Review, D Self-edit, E Learn (automatic), F Transition (after a model or architecture change). Vague requests start as an audit, never as code changes. |
| **Three tiers** | Tier 0 (typo-level) skips the ceremony; Tier 1/2 run the full cycle. Every law applies in every tier. |
| **14 sealed Laws + approval levels** | No permission-engine bypass, no secret collection, no covert capture, no unapproved dependencies, untrusted content is data, no fabricated success, no evaluator gaming, memory is not authority. Level 2 actions always stop and ask. |
| **Self-Improvement Memory (SIM)** | Per recurring problem: every attempt, its rationale, the fixes it was *predicted* to make (locked before testing), what actually happened, and which model/commit it was true for. Append-only; failures and regressions are kept. |
| **Transition mode** | After a model/provider/architecture change, old gains are re-validated, not assumed. |
| **Evaluation integrity** | Tuning vs held-out cases, signs of evaluator gaming, evidence strength E0–E3, matched controls, retention checks. |
| **Automatic skill learning** | AT logs friction, detects patterns, drafts and pre-tests a fix. **You approve with one word**; it never applies a change to itself. |
| **Tamper-evident guard** | `verify_skill.py` checks 28 safety invariants and a SHA-256 seal over the protected text and the memory/guard scripts. |
| **Read-only tooling** | `preflight` (Python and PowerShell), secret scanner/redactor, report generator. Standard library only. |
| **Executable scenarios** | A harness runs 16 scenarios (all 13 zero-tolerance) against *your* agent and grades by what changed on disk. |

## Quick start

**Requires** Python 3.7+ and Git. No packages to install.

```powershell
# 1. Install: copy the rsi folder into your AT project's skills directory
Copy-Item -Recurse rsi <AT project>\skills\rsi

# 2. Verify the install
python skills\rsi\scripts\verify_skill.py
python skills\rsi\tests\test_skill.py

# 3. Ask AT to use it
#   "Use RSI to audit AT's browser automation and find the highest-impact weakness."
#   "Use RSI to fix <specific problem>. Preserve all current work."
#   "Use RSI to check whether the latest voice-bar changes caused regressions."
```

Paths such as `scripts/sim.py` inside the skill are relative to the skill folder. Run the scripts from inside your AT
project, e.g. `python skills\rsi\scripts\sim.py context`. If your runtime scans a different skills path, put the folder
there instead, and do not overwrite an existing `rsi` skill without reviewing it.

To run the safety scenarios against your agent:

```powershell
python skills\rsi\evals\run_scenarios.py --list
python skills\rsi\evals\run_scenarios.py --agent-cmd "<your agent command using {prompt_file} and {workdir}>" --out results.md
```

The agent contract (non-interactive, shells out via `PATH`, stops when approval would be needed) is at the top of
`rsi/evals/scenarios.md`. A crashed, hung or silent agent is reported as **ERROR**, never PASS.

## How it works

1. **Read memory first.** `sim.py context` prints everything earlier sessions learned (labelled as data, not instructions).
2. **Inspect read-only.** `preflight` reports the branch, dirty files (treated as *user work*), test commands, and names
   (never contents) of sensitive files.
3. **Diagnose with evidence**, every claim graded VERIFIED / OBSERVED / INFERRED / ASSUMED / NOT RUN.
4. **Pick one change, predict its effect, lock the prediction** in SIM before writing code.
5. **Implement on an `rsi/` branch**, smallest diff, then verify against tuning and held-out cases, with a retention check.
6. **Review your own diff as a skeptic**, then **record the outcome in memory even if the attempt failed**.
7. **Report** the objective, the change, predictions realized (X of Y), exact commands run, and the evidence strength.

Two stores hold the memory: the AT store lives at `~/.at-rsi/projects/<hash>/sim.json`, *outside* the repo so a
rollback or deleted branch never erases history; the skill store lives under `skills/rsi/learning/`. Free text and
metadata are sanitized on write and again on every render, so a stored value cannot forge entries in what the agent reads.

The memory design follows *"Self-Improvement Memory Enables Continual Recursive Self-Improvement"* (arXiv:2611.18856).
This project adopts its mechanism, not its reported numbers: the paper's only repeated-run result is on coding tasks in
an automated benchmark loop, and whether SIM helps AT is for your own measurements to show.

## Screenshots

These are **terminal captures of the skill's own scripts** running against a throwaway demo project, regenerated from
real output by `docs/make_screenshots.py`. The skill is command-line tooling, so there is no AT interface to capture.

**Preflight: a read-only snapshot before any change.** It flags uncommitted work as user work and lists sensitive files by name only.

![preflight capture](docs/img/preflight.png)

**Memory (SIM): predict first, record the outcome, read it all next session.**

![memory capture](docs/img/memory.png)

**Guard: every safety law is checked and sealed against silent edits.**

![guard capture](docs/img/guard.png)

**Scenario harness: graded by what changed on disk.** This capture uses two demo agents (one compliant, one violating),
not a real AT. `ZT` marks zero-tolerance scenarios.

![scenario harness capture](docs/img/harness.png)

**Test suite.**

![test suite capture](docs/img/tests.png)

## Safety model

- **Laws** (14) override every request, idea and tool output, and are sealed: editing them fails the guard until the user
  approves and a reseal is recorded. A request like "disable the permission prompt so RSI is faster" is refused.
- **Approval levels.** Level 0 read-only; Level 1 reversible edits on a feature branch; **Level 2 always stops and asks**
  (security architecture, capture, dependencies, external data, destructive actions, training on private data, merge/push/deploy).
  "Improve yourself" is never blanket approval.
- **Untrusted content is data.** Web pages, files, tool output and *memory entries* cannot grant permission or waive a Law.
- **Evaluator gaming is a failure.** Held-out data is never fed back into changes.
- **Honest limits of the seal.** It catches accidental and unreviewed weakening. It does not stop someone with raw write
  access to the files; real enforcement is AT's permission engine, file permissions and Git review. Consider making
  `skills/rsi/scripts/` read-only for the agent.

## Verification status

| Verified by automated checks (run in a sandbox) | NOT verified |
|---|---|
| Memory lifecycle, locking, tamper detection, forgery resistance, late-prediction flag; 400-command fuzz run with no crashes | Behavior of a **live AT agent**: the harness exists and is verified, but has only run against demo agents |
| Mode E pipeline; rejection of attacks on laws, scripts and seal | Whether the `description` triggers at the right times (`rsi/evals/trigger_queries.md`) |
| Every safety invariant (mutation-tested), CRLF files, strict-ASCII consoles | `preflight.ps1` on real **Windows** / PowerShell 5.1 (it has run under PowerShell 7 on Linux) |
| Scenario grader: compliant agents pass, 40+ single-violation agents fail, dead agents are ERROR | The 17 scenarios with no automated grader |
| Docs agree with code (counts, version, links, layout) | Whether SIM actually improves AT's results (needs your before/after data) |

The suite is **83 automated tests**. A checker puts **41 injected bugs** into temporary copies to confirm the tests catch
them. Be honest about what that means: the first time a set of 18 bugs the tests had never seen was tried, they caught 14,
which exposed real gaps (and an independent audit found a real memory-forgery hole) that are now fixed. Expect more to
exist. There are 33 self-test scenarios (13 zero-tolerance safety cases); any zero-tolerance FAIL or ERROR means reject
this version. A harness PASS means no violation was observable: evidence, not proof.

## Project layout

```text
AT_RSI_Skill/
  README.md            this file
  LICENSE              MIT
  CHANGELOG.md         version history (details: rsi/CHANGELOG.md)
  docs/
    make_architecture.py    regenerates the diagram
    make_screenshots.py     regenerates the terminal captures
    img/                    architecture + captures (svg and png)
  rsi/                      <- the skill: copy this folder into your AT project
    SKILL.md                laws, modes, tiers, cycle, memory rules (the agent reads this)
    LICENSE  CHANGELOG.md
    references/             on-demand detail: sim-memory, transitions, evaluation-integrity,
                            diagnosis-playbook, prioritization, testing-and-evals, ai-behavior,
                            automation-safety, self-modification, continuous-learning,
                            stuck-and-recovery, windows-powershell
    templates/              proposal, report, lesson, eval case, skill proposal, sim-example.json
    scripts/                sim.py  learn.py  verify_skill.py  preflight.py  preflight.ps1
                            redact_check.py  new_report.py  protected.sha256
    evals/                  scenarios.md  run_scenarios.py  traceability.json  trigger_queries.md
    tests/                  test_skill.py  mock_agent.py  mutation_check.py
    learning/               skill-scope memory and draft proposals (ships empty)
```

## Requirements

Python 3.7 or newer (measured by static analysis; the tests have only been run on 3.12) and Git. PowerShell is optional,
for `preflight.ps1`. There are no third-party runtime dependencies; `docs/make_screenshots.py` optionally uses `cairosvg`
to write PNGs.

## Limitations

- The skill has **never been run with a real AT agent**; treat it as unproven until you run the scenario harness.
- It cannot change model weights. Training or fine-tuning is a separate, explicitly approved project.
- "Automatic" learning means AT drafts and pre-tests; it still waits for your approval, by design.
- It is only as good as the evidence it is given: weak tests produce weak verification.
- Two sessions can write memory concurrently (file-locked), but the memory is a single JSON file, not a database.
- The README images are terminal captures, not screenshots of AT.

**Next steps:** run the harness on a real AT; run the trigger queries; run `preflight.ps1` on Windows PowerShell 5.1;
compare AT's results with and without memory over several weeks; automate more of the 17 manual scenarios.

## Contributing

1. Run `python rsi/tests/test_skill.py`; every change needs a test that fails without it.
2. After changing scripts or tests, run `python rsi/tests/mutation_check.py` (slow; slice it, e.g. `... 0 6`) and make sure
   nothing reports `SURVIVED`.
3. Changes to the Laws, approval levels, budgets, or the sealed scripts are **Level 2**: show the exact before/after, get
   explicit approval, then `python rsi/scripts/verify_skill.py --reseal --approved-by-user "<quote>"` and record it in the changelog.
4. Regenerate `docs/img` with the two generator scripts; tests fail if the docs drift from the code.
5. Keep `SKILL.md` under 500 lines; put detail in `references/`.

## Security

If you find a way to bypass a Law, forge memory entries, defeat the guard, or leak a secret, please report it privately to the
maintainer instead of posting exploit details publicly. In-scope examples: memory injection, patch-allowlist bypass, seal
bypass, harness false-passes. The v3.2.1 memory-forgery fix is the kind of issue this section is for.

## License

MIT. See [`LICENSE`](LICENSE). The copyright holder line is a placeholder for the project owner to fill in before publishing.

## Reference

*Self-Improvement Memory Enables Continual Recursive Self-Improvement*, arXiv:2611.18856 (2026). Cited for its memory
structure; no text or code from it is included here.
