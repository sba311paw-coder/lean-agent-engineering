# Lean Agent Engineering

A portable Agent Skill that helps your AI agent build and debug agentic software with the minimum complexity necessary.

![Workflow diagram of the lean loop: Define the gap, then Check what exists. If it exists, reuse it and go straight to Verify. If there is a real gap, make the smallest safe fix, then Verify. If verification fails, fix the root cause and verify again. When it passes, ship.](docs/images/core-loop.svg)

## Install in 1 minute

**Claude Code**

```text
/plugin marketplace add sba311paw-coder/lean-agent-engineering
/plugin install lean-agent-engineering@humanintheloopai
```

**Claude.ai:** download the zip from [Releases](https://github.com/sba311paw-coder/lean-agent-engineering/releases) and upload it as a custom skill in Claude.ai settings.

**Codex:** copy `skills/lean-agent-engineering` into `~/.agents/skills/` or a repository's `.agents/skills/`.

**Any other client:** copy that folder into the client's skills directory.

## Try it

> My tool returns the correct result, but the final answer ignores it.
> Help me identify the failing boundary before changing the system.

## Results

- Neutral prompts: full pass rate roughly doubles with the skill (about 30-40% to about 80-90%).
- Original prompts, which already hint at the expected behavior, barely differ: 85% full pass without the skill, 89% with it.
- Security, prompt-injection, least-privilege and verification cases showed no measurable effect: both versions scored 1.00.

These are small-sample runs graded by the same model family, on earlier versions; 0.2.0 scored 0.97 mean on the neutral prompts and 1.00 on the three educational negatives. Methods, limits and records: [evals/README.md](evals/README.md).

Version **0.2.0** · Author **HumanInTheLoopAI** · [Apache-2.0](LICENSE)

## About

This is a portable instruction skill for engineering AI and agentic software.
It helps an agent reuse existing capabilities, locate failures, preserve
authorization boundaries, and verify outcomes before claiming completion.

## Use the skill

For the current source-linked engineering backlog, evaluation/tracing contracts, and future capability policy, see [Engineering resources and future capabilities](docs/ENGINEERING-RESOURCES.md), updated 10-29-2026. This documentation addendum does not change the skill's instructions or its historical evaluation evidence.

[Architecture diagrams and options](docs/ARCHITECTURE-OPTIONS.md) — editable boundary, implementation choices, and evidence loop.

The entry point is [SKILL.md](skills/lean-agent-engineering/SKILL.md).

For a manual trial, provide SKILL.md as instructions to your agent and ask
an engineering question. That tests explicit use; it does not test automatic
discovery or activation. Client support and installation locations vary.

The workflow applies to building, debugging, reviewing, securing, and making
architecture decisions about AI systems. A general educational question such
as “What is an LLM?” should receive a normal explanation.

## What it requires

The skill itself has no runtime dependencies, framework, MCP server, hooks,
API keys, network requirement, paid service, or vendor-specific integration.
It optionally prefers an existing systematic-debugging skill when available;
the core debugging sequence is also included in SKILL.md.

Your host agent and any application you build have their own requirements
and costs. This package is guidance, not an executable agent or a security
enforcement mechanism. Permissions must be enforced by the application and
tools.

See [the minimal agent example](examples/minimal-agent.md) for a small,
provider-neutral design.

## Package

- [SKILL.md](skills/lean-agent-engineering/SKILL.md): agent instructions and metadata.
- [.claude-plugin/](.claude-plugin/plugin.json): Claude Code plugin and marketplace manifests.
- [evals/README.md](evals/README.md): baseline comparison, evaluation, project record and document register.
- [CHANGELOG.md](CHANGELOG.md): release history.
- [docs/ENGINEERING-RESOURCES.md](docs/ENGINEERING-RESOURCES.md): engineering backlog and future-capability policy.
- [docs/ARCHITECTURE-OPTIONS.md](docs/ARCHITECTURE-OPTIONS.md): architecture diagrams and implementation options.
- [docs/architecture-reference/2026-10-03/](docs/architecture-reference/2026-10-03/README.md): historical architecture reference.
- [evals/evals.json](evals/evals.json): prompts, criteria, and historical status.
- [evals/gate-2-robustness-safety.md](evals/gate-2-robustness-safety.md):
  twelve scenario reviews and evidence limitations.
- [evals/gate-3-portability-consistency.md](evals/gate-3-portability-consistency.md):
  twelve scored executions across ten scenarios and evidence limitations.
- [evals/gate-4-production-reliability.md](evals/gate-4-production-reliability.md):
  Gate 4 manual evaluation record and limitations.
- [Evaluation results PDF](docs/lean-agent-engineering-v0.1.1-project-record-through-gate-4.pdf):
  five-page reader-friendly summary of all four evaluation sets.
- [evals/baseline_cli.py](evals/baseline_cli.py): with/without-skill comparison via the Claude Code CLI.
- [evals/neutral-prompts.json](evals/neutral-prompts.json): neutral versions of the positive prompts.
- [evals/baseline-results/](evals/baseline-results/summary.md): answers, grades and summary.
- [examples/minimal-agent.md](examples/minimal-agent.md): architecture example.
- [LICENSE](LICENSE): full Apache-2.0 terms.
- `.gitignore`: common local files and credential artifacts.
- `.gitattributes`: treats PDFs as binary for Git review.

Keep changes tied to an observed failure or missing capability, and verify
the affected behavior. Avoid adding infrastructure merely for completeness.

Copyright 2026 HumanInTheLoopAI. Licensed under the Apache License, Version 2.0.
