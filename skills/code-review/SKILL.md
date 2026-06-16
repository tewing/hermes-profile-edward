# Code Review Skill

Review a diff or changeset for correctness, risk, and convention fit. Report findings, don't rewrite silently.

## Parameters

- `target` (string, required): What to review — a git ref range (`main..HEAD`), a PR number/URL, or a path.
- `focus` (array of strings, optional): Dimensions to weight — `"correctness"`, `"security"`, `"performance"`, `"tests"`, `"style"`. Default: `["correctness", "tests"]`.
- `severity_floor` (string, optional): Lowest severity to report — `"nit"`, `"minor"`, `"major"`, `"blocker"`. Default `"minor"`.

## What it does

1. Reads the diff via the `filesystem` MCP (or git) and the surrounding code for context — a line is reviewed against the file it lives in, not in isolation.
2. Buckets each finding by severity:
   - **Blocker:** wrong output, data loss, security hole, breaks an existing test.
   - **Major:** missing test for new behavior, unhandled error path, race, scope creep.
   - **Minor:** convention drift, unclear naming, dead code.
   - **Nit:** cosmetic, non-blocking.
3. For each finding, cites `file:line`, states why it's a problem, and proposes the smallest fix.

## Returns

A markdown report grouped by severity. Each item: `file:line` — problem — suggested fix. Ends with a one-line verdict (`approve` / `approve-with-nits` / `request-changes`).

## Examples

- "Edward, review `main..HEAD`."
- "Review PR 462, focus on tests and security."

## Limitations

- Reviews what's in the diff plus immediate context; it does not run the full suite unless asked (see `test-plan`).
- Heuristic severity — glance at blockers before acting. A "blocker" is a strong claim and should be independently confirmable from the cited line.
- Does not modify code. It reports; applying fixes is a separate, confirmed step.
