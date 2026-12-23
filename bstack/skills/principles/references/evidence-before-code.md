# Evidence Before Code

“Add X” defines a product requirement. “Y breaks on Z” makes a claim, even in a ticket or an agent-written brief. Verify it before adding a branch, guard, retry or fallback. A user who explicitly asks to handle Z even if unobserved has made a design choice. Honour it, label the premise unverified if it still is, and show a leaner alternative if the defence is costly.

## What establishes a case

- For existing inputs, check real examples or count records. Give the query, scope and result. A fixture can exercise a path without proving the input occurs. A zero count describes only the sample.
- Read the contract. An explicit guarantee, supported input or documented failure warrants handling. A schema or document merely leaving a shape possible tells you nothing about whether it occurs.
- Trace a reachable path from supported inputs or reproduce the defect. Code can prove a regression, race or partial failure, including one the change itself creates, before there is any history.

## Boundaries

- Always validate at [trust boundaries](boundary-discipline.md). Keep protections against observed, documented or reproducible loss of money or data, including paths proven by code. The stakes alone cannot establish invented external behaviour.
- Label claims **confirmed** (how you checked), **inferred** (from what) or **unverified** (what is missing). Say when you lack access or history. Distinguish missing evidence from disproof.
- Without support or an explicit requirement, leave the case out. Explain the search under “Not handled” if there is a PR. For a review claim, reply with the evidence and its limits.
