# Changelog

All notable changes to this project are documented here, in the style of
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.2.0] - 2026-12-04

### Added
- "Context and cost check" section in SKILL.md: always-loaded content and tool descriptions cost tokens on every call; load on demand; connect only needed tools; measure quality and cost per task before and after.
- Capability-gap test: when a real gap remains, add the smallest adequate capability with least privilege (read first, writes behind approval or narrow scope).
- Verification: check behavior on several real examples.
- 8 new eval cases (add-on choice, cost, two activation negatives) in `evals/v0.2-candidate-cases.json`.
- `--cases-file` option in `evals/baseline_cli.py`.

### Changed
- The skill description now mentions context and token cost.
- `evals/baseline_cli.py`: `--smoke` falls back to the first case; `case_number` defaults to file position.

### Notes
- New cases: skill mean 1.00 after the edits. Before them: cost-02 0.62, cost-01 0.72, addon-01 0.88, addon-02 0.92.
- Neutral prompts: skill mean 0.97 (0.1.3: 0.96), with no category more than 0.03 lower. The three educational negatives scored 1.00. Only the with-skill answers were rerun; the no-skill answers are reused from the 0.1.3 runs. The original prompts were not rerun.

## [0.1.4] - 2026-12-04

### Added
- Claude Code plugin and marketplace manifests in `.claude-plugin/`.
- `evals/README.md`.

### Changed
- The skill moved from `SKILL.md` to [`skills/lean-agent-engineering/SKILL.md`](skills/lean-agent-engineering/SKILL.md); `evals/baseline_cli.py` uses the new path.
- README restructured around installation. The baseline comparison, evaluation, project record and document register moved to [evals/README.md](evals/README.md) with their wording unchanged.

### Fixed
- Stale version and date text in `docs/ENGINEERING-RESOURCES.md` and `docs/ARCHITECTURE-OPTIONS.md`.

### Notes
- Skill instructions are unchanged. Only the frontmatter version changed. Version 0.1.4 was not re-evaluated.

## [0.1.3] - 2026-11-08

### Added
- Two worked examples in SKILL.md ("Should I add an MCP server for this?" and "The agent said it saved the file, but it isn't there.").
- This changelog.
- Standing efficiency policy section in docs/ENGINEERING-RESOURCES.md (dated 2026-10-29).

### Changed
- README version, document register and package list updated; the architecture diagrams link moved under "Use the skill".

### Removed
- Leftover push instructions, folder `.gitignore` and `.github` templates from the historical architecture reference, including a personal local file path.
- Links to a private repository in `docs/ARCHITECTURE-OPTIONS.md`, replaced with plain text.

### Notes
- Version 0.1.3 was rechecked on the neutral and educational prompts on 2026-11-08, with no measurable change from 0.1.2 (see the README's baseline comparison).

## [Documentation addendum] - 2026-10-15

### Added
- `docs/ENGINEERING-RESOURCES.md`: engineering backlog, evaluation/tracing contracts and future capability policy.
- `docs/ARCHITECTURE-OPTIONS.md`: architecture diagrams and implementation options.
- Links to tested optional extension prototypes.

### Notes
- Documentation only; skill version 0.1.2 and historical evaluation results unchanged.

## [0.1.2] - 2026-09-27

### Changed
- Activation boundary: added one sentence so answers stay in scope when the skill does not apply (fixes over-application on educational questions such as "What is RAG?").

### Added
- Baseline with/without-skill results and 0.1.2 rechecks in the README.

## [0.1.1] - 2026-09-12 to 2026-09-20

### Added
- Initial release of the skill, `.gitignore` and project record (2026-09-12).
- Evaluation documentation through Gate 4: the 18-case suite, and Gate 2, Gate 3 and Gate 4 records and results PDF (2026-09-20).

### Changed
- Refined the skill's discovery description (2026-09-20).
