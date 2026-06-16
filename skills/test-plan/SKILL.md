# Test Plan Skill

Design and (optionally) run the tests that prove a change works, including the cases most likely to break it.

## Parameters

- `target` (string, required): The change or feature to cover — a diff range, path, or behavior description.
- `levels` (array of strings, optional): Test levels to include — `"unit"`, `"integration"`, `"e2e"`. Default: inferred from the target.
- `run` (boolean, optional): If true, execute the tests and report results. Default `false` (plan only).

## What it does

1. Identifies the behavior under test and its boundaries — happy path, error paths, edge cases, and the specific failure modes the change introduces or touches.
2. Writes a test matrix: for each case, the input, the expected output, and the level it belongs at.
3. Calls out coverage gaps in the *existing* suite that the change exposes.
4. If `run=true`, executes the relevant tests via the `terminal` and reports the actual command and verbatim output — passes and failures.

## Returns

A markdown plan: a test matrix (case / input / expected / level), a list of gaps, and — if run — the execution output with a pass/fail tally.

## Examples

- "Edward, test plan for the new retry logic."
- "Write and run unit tests for the token parser."

## Limitations

- "Run" only reports results it actually produced. If the environment couldn't run a level (no integration harness, missing fixture), that case is reported as **not run**, with the reason — never as passing.
- Designs tests against stated behavior; if requirements are ambiguous, it surfaces the ambiguity rather than encoding a guess as an assertion.
- Does not chase 100% coverage for its own sake — it targets the cases that actually change risk.
