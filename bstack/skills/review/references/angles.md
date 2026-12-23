# The angles

Each of these is a separate pass. Give it the diff, the standing instruction from step 2,
and its own text below.

**A. Line by line.** Read every hunk. Then read the whole enclosing function for each
hunk: a bug in an unchanged line of a changed function is in scope, because the change
re-exposes it or failed to fix it. For each line, ask what input, state, timing or
platform makes it wrong. Inverted conditions, off-by-one, missing await, zero treated as
absent, null dereference, the wrong variable from a copy-paste, an error swallowed in a
catch, an unescaped pattern.

**B. Removed behaviour.** For every line the diff deletes or replaces, name the invariant
or behaviour it enforced, then find where the new code re-establishes it. If you cannot
find it, that is a candidate: a dropped guard, a removed error path, a narrowed
validation, an early return that used to protect a case, a deleted test that covered
something real.

**C. Blast radius.** For each changed function or type, find its callers and check whether
the change breaks them: a new precondition, a changed return shape, a new thrown error, a
new ordering or timing dependency. Check its callees too, in case another change in this
same diff makes the call unsafe. Search for stale imports and call sites left behind by a
rename.

**D. Consumers and surfaces.** Follow the changed data outward to everywhere it is
rendered, sent, stored or reported: screens, emails, documents, API responses, logs,
analytics. Ask two questions. Does every surface get the change, or only the one that was
being worked on? And does any surface now state something the underlying data does not
support, such as showing a definite value where the data is unknown or absent?

**E. Reuse.** Find new code that re-implements something the codebase already has. Search
shared and utility modules and the files next to the change. Name the existing thing to
call instead.

**F. Simplification.** Find complexity the diff adds: state that can be derived,
copy-paste with small variations, dead code left behind, nesting that flattens,
or speculative layers and fallbacks for unsupported cases. Name the
simpler form that does the same job.

**G. Efficiency.** Find wasted work the diff introduces: repeated I/O or recomputation,
independent operations run in sequence, work added to a startup or hot path, long-lived
objects capturing a whole scope. Name the cheaper alternative.

**H. Altitude.** Check that each change sits at the right depth. A special case layered on
top of shared machinery usually means the fix covers only the path that was being worked
on. For each one, find the sibling path the special case misses: the other caller, the
other supplier, the other surface that goes through the same machinery. That missed path
is the failure scenario; a special case with no missed path is not a candidate. Prefer
generalising the mechanism to adding another special case.

**I. Conventions.** Find the documents that govern the changed files: the repository's
agent or contributor instructions at the root, any equivalent file in a directory above a
changed file, and editor or agent rule files if the project uses them. A directory's rules
apply only to files at or below it. Read the ones that exist, then find clear violations.

Only report a violation when you can quote the exact rule and the exact line that breaks
it. No style preferences and no inferences about intent. Name the document and quote the
rule so the report can cite it. If nothing governs these files, return nothing.

**J. Tests.** For each behaviour the diff changes, check there is a test that would fail
without the change. Flag tests that assert what the type system already guarantees, model
states the types forbid, or assert incidental detail that will break on any refactor.
