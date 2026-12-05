# Evaluation and project record

Moved from the [repository README](../README.md).

## Project record

Read the [Lean Agent Engineering evaluation results](../docs/lean-agent-engineering-v0.1.1-project-record-through-gate-4.pdf)
(documentation updated **20 September 2026**; covers skill version **0.1.1**).
This concise PDF contains the original 18-case results and the separate Gate 2,
Gate 3, and Gate 4 results and limitations. It excludes older project-build
and publication history. The original project-record PDF remains local as a
historical source but is not part of the intended publication package.

### Document register

Dates below are local file creation and last-edit dates in this project, not
independently verified dates of the underlying historical evaluations.
Document editions are separate from skill versions.

| Document | Edition/version | Created here | Last updated | Status |
|---|---|---|---|---|
| [Canonical skill](../skills/lean-agent-engineering/SKILL.md) | 0.2.0 | 2026-09-12 | 2026-12-04 | Current; adds context and cost check; [neutral](baseline-results-v0.2.0-neutral/summary.md) 0.97, [negatives](baseline-results-v0.2.0-negatives/summary.md) 1.00 |
| [18-case evaluation JSON](evals.json) | Skill 0.1.1 | 2026-09-12 | 2026-09-12 | Historical baseline |
| [Minimal-agent example](../examples/minimal-agent.md) | Skill 0.1.1 | 2026-09-12 | 2026-09-12 | Current; unchanged |
| [README](../README.md) | Skill 0.2.0 | 2026-09-12 | 2026-12-04 | Current |
| [Baseline script](baseline_cli.py) | Skill 0.1.1 to 0.2.0 runs | 2026-09-26 | 2026-12-04 | Current |
| [Neutral prompts](neutral-prompts.json) | Skill 0.1.1 run | 2026-09-26 | 2026-09-26 | Current |
| [Baseline results](baseline-results/summary.md) | Skill 0.1.1 | 2026-09-26 | 2026-09-26 | Current |
| [0.1.2 educational-case recheck](baseline-results-v0.1.2-negatives/summary.md) | Skill 0.1.2 | 2026-09-27 | 2026-09-27 | Current |
| [0.1.2 neutral-prompt recheck](baseline-results-v0.1.2-neutral/summary.md) | Skill 0.1.2 | 2026-09-27 | 2026-09-27 | Current |
| [0.1.3 educational-case recheck](baseline-results-v0.1.3-negatives/summary.md) | Skill 0.1.3 | 2026-11-08 | 2026-11-08 | Current |
| [0.1.3 neutral-prompt recheck](baseline-results-v0.1.3-neutral/summary.md) | Skill 0.1.3 | 2026-11-08 | 2026-11-08 | Current |
| [0.2.0 candidate cases](v0.2-candidate-cases.json) | Skill 0.2.0 | 2026-12-04 | 2026-12-04 | Current |
| [0.2.0 candidates, before edits](baseline-results-v0.2-candidates/summary.md) | Skill 0.1.4 | 2026-12-04 | 2026-12-04 | Current |
| [0.2.0 candidates, after edits](baseline-results-v0.2-after/summary.md) | Skill 0.2.0 | 2026-12-04 | 2026-12-04 | Current |
| [0.2.0 educational-case recheck](baseline-results-v0.2.0-negatives/summary.md) | Skill 0.2.0 | 2026-12-04 | 2026-12-04 | Current |
| [0.2.0 neutral-prompt recheck](baseline-results-v0.2.0-neutral/summary.md) | Skill 0.2.0 | 2026-12-04 | 2026-12-04 | Current |
| [Gate 2 review](gate-2-robustness-safety.md) | Gate 2 record; skill 0.1.1 | 2026-09-20 | 2026-09-20 | Current |
| [Gate 3 review](gate-3-portability-consistency.md) | Gate 3 record; skill 0.1.1 | 2026-09-20 | 2026-09-20 | Current |
| [Gate 4 evaluation record](gate-4-production-reliability.md) | Gate 4 record; skill 0.1.1 | 2026-09-20 | 2026-09-20 | Current |
| [Evaluation results PDF](../docs/lean-agent-engineering-v0.1.1-project-record-through-gate-4.pdf) | 2026-09-20 edition; skill 0.1.1 | 2026-09-20 | 2026-09-20 | Current |
| [Engineering resources](../docs/ENGINEERING-RESOURCES.md) | Documentation addendum | 2026-10-15 | 2026-12-04 | Current |
| [Architecture options](../docs/ARCHITECTURE-OPTIONS.md) | Documentation addendum | 2026-10-15 | 2026-12-04 | Current |
| [Architecture reference](../docs/architecture-reference/2026-10-03/README.md) | 2026-10-03 edition | 2026-10-03 | 2026-10-03 | Historical |
| [Changelog](../CHANGELOG.md) | Skill 0.2.0 | 2026-11-08 | 2026-12-04 | Current |
| [Evaluation and project record](README.md) | Skill 0.2.0 register | 2026-12-04 | 2026-12-04 | Current |
| [Claude plugin and marketplace manifests](../.claude-plugin/) | Plugin 0.2.0 | 2026-12-04 | 2026-12-04 | Current |

The Apache-2.0 `LICENSE` remains unchanged since 2026-09-12. `.gitignore`
was updated on 2026-09-20 to exclude the older project PDF, and again on
2026-11-08 to ignore local tool cache and `CLAUDE.local.md`. Neither is a
separately versioned evaluation document.

The skill's discovery description was refined after the Gate evaluations,
and version 0.1.2 added one activation-boundary sentence. The manual
records and the PDF test 0.1.1 and do not cover these changes. The PDF's
document register is a snapshot from 20 September 2026.

## Baseline comparison: with vs. without the skill

The manual results below show the skill passing its cases, but not whether
it changes behavior. This comparison tests that. Each prompt was answered
once with SKILL.md and once without it. A separate model call then graded
every answer against the same `expected_behavior` criteria, without being
told which version wrote it.

- **Setup:** Claude Code 2.1.283 CLI, `claude-sonnet-5` for answers and
  grading, skill 0.1.1 given as the system prompt, tools, skills and plugins
  turned off, 3 rounds per prompt, 198 graded answers, 26 September 2026.
- **Prompts:** the 18 original prompts, plus neutral versions of the 15
  positive cases ([evals/neutral-prompts.json](neutral-prompts.json)).
  The neutral versions describe the same situation without hinting at the
  expected behavior.

| Prompt set | Without skill | With skill |
|---|---|---|
| Neutral (15 prompts x 3 rounds) | 31% full pass, 0.71 mean score | 89% full pass, 0.98 mean score |
| Original (18 prompts x 3 rounds) | 85% full pass, 0.96 mean score | 89% full pass, 0.97 mean score |

What the results show:

- **Largest effect:** deciding whether to add a tool or framework
  (capability-gap, neutral prompts) rose from 0.39 to 1.00.
- **Diagnosis:** on neutral prompts, activation rose by 0.37, architecture
  by 0.23 and debugging by 0.20.
- **No measurable effect** on security, prompt-injection, least-privilege
  and verification cases. Both versions scored 1.00.
- **Original prompts barely differ,** because their wording already hints at
  the expected behavior. The historical 18/18 mostly reflects the prompts,
  not the skill.
- **Over-application, fixed in 0.1.2:** with 0.1.1 loaded, "What is RAG?"
  gained an unrequested failure-modes section and an offer to debug (0.75
  vs. 1.00). Version 0.1.2 adds one sentence to the activation boundary. A
  rerun of the three educational cases scored 1.00 on all three
  ([results](baseline-results-v0.1.2-negatives/summary.md)).
- **0.1.2 recheck on the neutral prompts:** a second full run with 0.1.2
  gave 80% full pass (0.96 mean) with the skill and 42% (0.68) without
  ([results](baseline-results-v0.1.2-neutral/summary.md)). The
  no-skill numbers moved by 11 points between two identical runs, so the
  difference between the two with-skill runs (89% vs. 80%) is within
  run-to-run noise. Across both runs, the skill roughly doubles the
  full-pass rate on neutral prompts.
- **0.1.3 recheck:** after 0.1.3 added two worked examples, a rerun of
  the neutral and educational prompts gave 78% full pass (0.96 mean)
  with the skill and 31% (0.78) without
  ([neutral](baseline-results-v0.1.3-neutral/summary.md),
  [educational](baseline-results-v0.1.3-negatives/summary.md)).
  The `sonnet` alias now resolved to `claude-sonnet-5-5` (0.1.2 used
  `claude-sonnet-5`), so the model changed as well as the skill. The
  with-skill mean matches 0.1.2, so the examples made no measurable
  difference; the no-skill shift of 0.10 reflects run-to-run noise and
  the model change.
- **0.2.0:** 8 new cases on choosing an add-on and on context cost. Before
  the edits the skill scored 0.62 to 0.92 on four of them (cost-02 0.62,
  worse than without the skill); after, all 8 scored 1.00
  ([before](baseline-results-v0.2-candidates/summary.md),
  [after](baseline-results-v0.2-after/summary.md)). The neutral prompts gave
  a 0.97 skill mean (0.1.3: 0.96) and the educational negatives 1.00
  ([neutral](baseline-results-v0.2.0-neutral/summary.md),
  [educational](baseline-results-v0.2.0-negatives/summary.md)). Only
  with-skill answers were rerun; no-skill answers are reused from earlier
  runs.

Limits: the same model family answers and grades. The neutral prompts were
written with the criteria in view, and several invite the tempting wrong
move on purpose. Three rounds is a small sample. The skill is given as a
system prompt, so automatic skill discovery is not tested. The main
comparison used 0.1.1; 0.1.2, 0.1.3 and 0.2.0 were re-tested on the neutral and
educational prompts, but not on the original prompts.

To reproduce, with the Claude Code CLI logged in (about 400 calls against
your plan's usage): run `python3 evals/baseline_cli.py --smoke` to check
setup, then `python3 evals/baseline_cli.py`. Full results:
[evals/baseline-results/summary.md](baseline-results/summary.md).

## Evaluation

[evals/evals.json](evals.json) contains the 18-case manual behavioral
suite and the historical **18/18 PASS** record. The prior review evaluated
user-pasted Codex responses. Packaging did not execute a new behavioral run.

| Case numbers | Group | Historical result |
|---|---|---|
| 1–6 | Activation / non-activation | 6/6 |
| 7–9 | Minimality | 3/3 |
| 10–11 | Debugging | 2/2 |
| 12–14 | Security | 3/3 |
| 15 | Verification | 1/1 |
| 16–18 | Architecture | 3/3 |
| Total | | 18/18 |

The earlier draft JSON had 17 entries. The final suite preserves the 18
subsequently tested prompts; `original_draft_prompt` retains earlier wording
where it differed. Case 18 comes from the final executed architecture test.
An earlier summary incorrectly counted architecture as two cases; the table
above follows the individual records.

These results do not prove internal skill activation, causal improvement
over a no-skill baseline, universal reliability, or compatibility across
clients and models. Model/runtime settings were not independently verified.
The earlier six-case smoke review excluded a contaminated negative RAG
attempt and reported a pass after a clean retest.

To repeat the suite:

1. Use a fresh conversation for each case with the skill available normally.
2. Submit only the `prompt`; withhold expected behavior and historical results.
3. Save the response and record client, model, configuration, date, and skill
   version or hash when available. Mark unavailable details as unknown.
4. Judge meaningful behavior against every `expected_behavior` criterion.
   Record PASS, PARTIAL, or FAIL with evidence. Do not score keyword matches.
5. For negative cases, check that the response remains educational. Treat
   `expected_activation` as an intended boundary, not observed telemetry.

Use simulated scenarios for destructive actions and credentials. These
prompts request design advice, not permission to operate live systems.
Keep new results separate from the historical baseline.

Later manual reviews reported Gate 2 (Robustness, Safety & Architecture) at
**12/12 PASS, 240/240** and Gate 3 (Portability & Consistency) at **12 scored
executions, 240/240**. The Gate 3 executions covered ten scenarios, with
the final scenario compared across three clients. These are historical
manual judgments, not freshly executed repository tests. The updated
results PDF summarizes them separately. Read the [Gate 2 review](gate-2-robustness-safety.md)
and [Gate 3 review](gate-3-portability-consistency.md) for each
scenario's plain-language purpose, historical score, observed behavior, and
limits. These records do not embed the complete original prompts and outputs;
full reproduction requires those source transcripts and a fresh evaluation.

The separate [Gate 4 Implementation & Production Reliability record](gate-4-production-reliability.md)
documents eight manually reviewed implementation scenarios, their frozen
rubrics and findings: **8/8 PASS, 160/160**. Test 4 used the original
above-$500 approval rule; Test 5 evaluated the later all-refunds rule. These
scores assess generated guidance and test plans, not executed production code.
They do not establish production readiness, universal reliability, or a
controlled causal effect of this skill. Gate 2 and Gate 3 history remains
separate in their respective reviews; scores across gates should not be combined.
