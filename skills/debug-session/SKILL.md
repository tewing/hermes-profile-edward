# Debug Session Skill

Drive a bug from symptom to confirmed root cause to verified fix, recording each step.

## Parameters

- `symptom` (string, required): The observed failure — error message, wrong output, or "X should happen but Y does".
- `repro` (string, optional): Known reproduction steps or command. If absent, establishing a repro is step one.
- `scope` (string, optional): Where to look first — a path, service, or component. Narrows the initial search.

## What it does

1. **Reproduce.** Establishes a deterministic repro before changing anything. If the bug can't be reproduced, that finding is reported — intermittent bugs get flagged as such, not "fixed" by guesswork.
2. **Localize.** Bisects from the symptom toward the cause using logs, stack traces, diffs, and `git bisect` where applicable. Each narrowing step states the evidence that ruled a layer in or out.
3. **Hypothesize → confirm.** States a root-cause hypothesis explicitly, then confirms it (e.g. by reverting, instrumenting, or asserting) before fixing.
4. **Fix → verify.** Applies the smallest fix, then re-runs the repro to show it no longer fails. Pastes the before/after output.

## Returns

A markdown trace: `symptom → repro → evidence chain → root cause → fix (diff) → verification output`.

## Examples

- "Edward, the Slack gateway reports Running but never connects — debug it."
- "500 on POST /plan since the v2 deploy. Repro: `curl ...`. Find it."

## Limitations

- A fix is only reported as verified if the repro was actually re-run and passed. No repro → the fix is reported as "plausible, unverified".
- Won't apply destructive recovery steps (db restore, history rewrite) without explicit confirmation.
- Root cause is confirmed, not asserted — if confirmation wasn't possible, the report says "suspected" and explains the gap.
