# Finder briefs

Apply the scoped repository rules and [evidence guidance](../../principles/references/evidence-before-code.md).
Focus on concrete defects. Leave verdicts to independent verifiers.

## Repository contract and tests

Compare changed behaviour with the applicable instructions, specs and docs. Quote the
rule and offending line for a violation. For each changed behaviour, identify what test
would fail if it broke. Look for new or changed tests that would still pass, and for
existing assertions deleted, weakened or skipped without justification. Name the failure
that would escape detection.

## Changed code line by line

Read every hunk and its enclosing function. Check conditions, boundaries, null and zero,
error paths, missing awaits, swallowed failures and escaping. Trace untrusted inputs and
sensitive values across validation, authorization, privacy and masking boundaries.

## Surrounding impact

For each deletion or replacement, find where the old guard or guarantee survives.
Check callers and callees for changed assumptions, timing, ordering and partial failures.
Trace sibling paths through shared machinery. Follow changed data into storage, UI,
emails, documents, API responses, logs and analytics for omissions, leaks or false claims.

## Combined brief for Quick

Read every changed file in one pass. Check the applicable rules and tests, changed logic
and boundaries, then nearby callers and consumers for regressions. Use the same candidate
and coverage format as thorough review.
