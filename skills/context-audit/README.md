# context-audit

**Agent instructions that earn their context window.** The agent turns prose rules into lints, types and tests, deletes what the code already says, and runs a blinded ablation to prove the rest helps.

## The problem

AGENTS.md files, skills and cursor rules grow with every correction. Some lines restate the code, some contradict it, and some are rules a linter could enforce. Nobody knows which lines change the agent's output, so nothing gets deleted.

## What you get

- **A claim-by-claim inventory** in `audit/inventory.csv`: each claim tagged as restates, stale, enforceable, judgment or untested, with evidence.
- **Rules moved into checks.** Linter config first, then types, tests and custom scripts. Each new check is shown failing on a seeded violation before its prose is deleted.
- **A pre-registered ablation.** Real tasks from your git history with hidden tests, three conditions (original, pruned, minimal), three replicates each, and a prune rule committed before any run.
- **Blind grading.** Hidden tests plus a separate judge model that sees only diffs and build output.
- **A report** in `audit/report.md`: the scorecard, text never opened, where extra text helped or hurt, and what was deleted and why.

## How to use it

Run it in the repo you want to audit:

```text
/context-audit
```

The full eval needs subagents or a way to run fresh, isolated agent sessions.

## Install

See the [Quickstart](../../README.md#quickstart) in the main README.
