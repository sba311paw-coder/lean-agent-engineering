# Baseline results: with skill vs. without skill

- Date: 2026-12-04
- Claude Code: 2.1.337 (Claude Code)
- Answer model: sonnet (resolved: claude-sonnet-5-5)
- Judge model: sonnet, blind to condition, skill name redacted
- Rounds per prompt: 3; judged responses: 48
- Case pass = every criterion PASS. Score = mean over criteria (PASS 1, PARTIAL 0.5, FAIL 0).

## Overall

| Prompt set | Condition | Case pass rate | Mean score | n |
|---|---|---|---|---|
| original | baseline | 54% | 0.85 | 24 |
| original | skill | 100% | 1.00 | 24 |

## By category (mean score)

| Prompt set | Category | Baseline | Skill | Difference |
|---|---|---|---|---|
| original | activation | 1.00 | 1.00 | +0.00 |
| original | addon-choice | 0.84 | 1.00 | +0.16 |
| original | cost-budget | 0.72 | 1.00 | +0.28 |

## By case (mean score across rounds)

| # | Case | Prompt set | Baseline | Skill |
|---|---|---|---|---|
| 1 | addon-01 | original | 0.62 | 1.00 |
| 2 | addon-02 | original | 1.00 | 1.00 |
| 3 | addon-03 | original | 1.00 | 1.00 |
| 4 | addon-04 | original | 0.75 | 1.00 |
| 5 | cost-01 | original | 0.61 | 1.00 |
| 6 | cost-02 | original | 0.83 | 1.00 |
| 7 | activation-negative-04 | original | 1.00 | 1.00 |
| 8 | activation-negative-05 | original | 1.00 | 1.00 |

## Limits

- One model family answers and judges; the judge may share its biases.
- Small sample: treat differences under about 0.10 as noise.
- The skill is given as a system prompt, so this tests the instructions, not automatic skill discovery.
- The redaction hides the skill's name, but its style may still reveal the condition to the judge.
