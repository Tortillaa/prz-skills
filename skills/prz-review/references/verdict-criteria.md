# Verdict criteria

Apply the rules top to bottom; the first that matches decides.

## NO GO

Any of these:

- An acceptance criterion (`AC-n`) is **Missing**, or **Partial** in its main
  behavior.
- A task (`T-n`) is **Missing**, or **Partial** in its main purpose, and the
  user has not agreed to drop that work.
- A check (tests, lint, type-check, build) **fails**, or cannot run, because of
  the changes.
- A **blocking** finding: data loss, security vulnerability, crash in a main
  path, broken public API or contract, a decision (`D-n`) violated without
  agreement.
- An `AC-n` or `T-n` is marked Met or Partial but has **no evidence**.

## GO with notes

No NO GO condition applies, and any of these:

- An `AC-n` or `T-n` is **Partial** only in a minor detail.
- The user agreed to drop all or part of a task.
- A check fails, but it fails the same way without the changes. Show it: run it
  on the base commit in a separate worktree. If you cannot show it, treat the
  failure as caused by the changes.
- There are **major** or **minor** findings.

List a concrete follow-up action in the report for every note.

## GO

None of the above applies, which means:

- Every `AC-n` and every `T-n` is **Met** with evidence.
- Every check passes, or could not run for a documented reason unrelated to
  the changes.
- No findings.

## Severity guide

| Severity | Meaning | Examples |
| --- | --- | --- |
| Blocking | Must be fixed before merge | failing test, security hole, missing AC or task |
| Major | Should be fixed soon; does not break an AC | missing edge-case test, poor error message on a rare path |
| Minor | Nice to fix | naming, small duplication, style |

## Evidence

Valid evidence: `path/to/file:line` showing the behavior, the name of a passing
test that exercises it, or an excerpt of command output. When a criterion can
only be checked manually, describe the exact manual steps and their result.
