---
name: context-audit
description: >
  Audit a repo's agent-facing prose (AGENTS.md, CLAUDE.md, skills, cursor
  rules, architecture and spec docs), replace what a machine can check with
  lints, types and tests, and prove what remains with a blinded ablation eval.
  Use when the user wants to prune or slim agent instructions, asks whether
  their AGENTS.md or skills actually help, wants to cut context bloat, or asks
  to turn prose rules into lints or tests. Run `/context-audit`.
---

# Context Audit

Goal: cut agent-facing prose in this repo (AGENTS.md, CLAUDE.md, skills, cursor
rules, architecture/spec docs) down to what earns its context window. Replace
what you can with code, types, lints and tests. Prove the rest with a blinded
ablation.

## 0. Snapshot

Tag the current commit `text-baseline`. Every comparison below uses this exact
text, before any pruning.

## 1. Inventory → write `audit/inventory.csv`

One row per claim, not per file. Columns: file, bytes, claim (≤1 line),
category, evidence, action.

| Category | Meaning | Evidence | Action |
| --- | --- | --- | --- |
| restates | Code or types already say this | path:line | Delete |
| stale | Contradicts the code | path:line | Delete, record as a finding |
| enforceable | A machine could check it | — | Convert, then delete |
| judgment | No check can catch it | — | Keep only if it fits in one line |
| untested | You can't tell what it governs | — | Flag, don't delete |

Also log which files any agent tooling loads automatically and which load only
on demand.

## 2. Enforce, then delete

For each enforceable claim, use the cheapest mechanism first: a rule in the
existing linter config, then compiler or type settings, then a test, then a
custom script.

Each new check must:

- pass on `text-baseline`
- fail on a deliberately seeded violation (show the failing output)
- run in CI

Delete the prose only after its check passes in CI. Skip a check that would
cost more than the mistake it prevents, and log the skip.

## 3. Pre-register → commit `audit/prereg.md` before any run

- **Tasks:** 2–3 real tasks taken from git history. Check out a fix's parent
  commit, give the agent the issue text, and hold out the original tests as
  hidden probes. Together the tasks must cover every domain the surviving text
  claims to govern. Text whose domain no task exercises stays "untested".
- **Rubric:** 0–10, with each point tied to a pass/fail check (hidden tests,
  build, lint, a specific behavior). No point may depend on taste alone.
- **Conditions**, each on its own commit that differs only in text:
  - A = text at `text-baseline`
  - B = pruned text from step 2
  - C = minimal root file only, no skills and no docs
- **Prune rule** (example): keep the larger set only if its median beats the
  smaller set's by ≥2 points and its worst run is no lower. Ties go to the
  smaller set.
- **Secondary metrics:** tokens, wall time, tool calls. Report them, but don't
  decide on them.

## 4. Run

3 replicates per condition per task. Each replicate gets a fresh clone, no
memory, the same model and settings, and no network beyond package registries.
Before launching every replicate, reruns included, strip the git history past
the task's base commit and keep the hidden tests outside the clone, so the
agent can't read the answer.

## 5. Leak audit

From each transcript, list every file the agent opened. Mark which text files
were loaded automatically, which were opened deliberately, and which were never
touched. Throw out a run that read the hidden tests or the future history, then
rerun it.

## 6. Grade blind

Hidden tests and probes run automatically. A judge model different from the
agent model sees only the task, the rubric and the diff plus build output.
Strip branch names, SHAs, commit messages and agent notes, and shuffle the
order.

## 7. Report → `audit/report.md`

- Scorecard: task × condition, all runs, median, min, tokens
- Text that was never opened in any run
- Every place where extra text helped or hurt, with transcript evidence
- Each deletion and the rule clause that justified it
- Limits: n=3 detects only large effects, so say so and don't claim
  significance

Delete whatever fails the pre-registered rule. Turn each recurring failure into
a test or lint. Don't answer it with new prose.
