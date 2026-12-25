# PR description

The human reads only this. Write it for someone who has not seen the ticket or the run. Use plain sentences and numbered items, one claim each.

Use these sections, in this order. Leave out a section that would be empty, except "Needs your decision": write "Nothing." there when it is empty.

1. **State.** `READY`, `NEEDS DECISION` or `STOPPED`, and one sentence on why. While the run is still going, write `IN PROGRESS` and the current phase.
2. **Summary.** Two or three sentences a reader can stop after: what was wrong or missing, what this PR does about it, and whether anyone sees different behaviour.
3. **Why.** The background for a reader who has not seen the ticket. What the affected part does and who relies on it. What goes wrong or is missing, and what that costs or risks. Who found it: the ticket, an audit, an alert or this run.
4. **What changes.** What is different after merge, and for whom. Describe it where it shows: what a user sees in the UI, a rule the system now applies, a contract or stored data that changes, a job that runs differently, or how the code is organised. Then say where it applies and what stays the same. Label each mechanism the change relies on as existing, added or removed. Write the intent in words. Show code only when a reviewer must see its exact shape to judge the change, such as a schema, an API contract or a config value.
5. **Screenshots.** For a PR that creates or changes UI, add `## Screenshots` immediately after `## What changes`. Omit it for non-UI PRs. Name the synthetic fixture, viewport widths and theme. Quote the exact new or modified English strings for each condition. Choose the table per surface, using both for a mixed PR.

   **Existing surface or UI fix.** Use the same fixture, width and theme on base and head. Keep the primary desktop row visible. For layout or responsive changes, also show the affected mobile row. Lead with the affected viewport or theme for a mobile-only or dark-mode fix. Group secondary rows in labelled `<details>` blocks with the same columns.

   ```markdown
   | Condition and viewport | Before | After |
   | --- | --- | --- |
   | Empty results, “No matches”, 390 px, light | ![Base clips “No matches”](./empty-mobile-before.png) | ![Head shows “No matches” in full](./empty-mobile-after.png) |
   ```

   If the base renders an error, show it in Before. If it cannot be captured, put the reason in that cell and record the verification gap in Evidence.

   **Brand-new surface.** Say why there is no Before capture, then show the PR head at both widths. Keep primary states visible and group secondary variants in labelled `<details>` blocks.

   ```markdown
   | Condition and English copy | Desktop | Mobile |
   | --- | --- | --- |
   | Empty results: “No matches” | ![Empty results on desktop](./empty-desktop.png) | ![Empty results on mobile](./empty-mobile.png) |
   ```

6. **Needs your decision.** For each item: the question, the default this PR implements, and what changes if the human picks otherwise.
7. **Decisions made.** Each choice, the options rejected, and the evidence. Put decisions that are hard to reverse first. Record explicit defensive choices separately from observed facts, the simpler alternative and any redesign prompted by review.
8. **Evidence.** The finish condition checks and their results first. Then production counts with their queries, log lines, links to docs and issues, replay results, and what you saw at every place that shows changed data. Mark each claim as confirmed, inferred or unverified. Remove personal and payment details from anything you quote.
9. **For a bug fix.** Which change introduced the bug. Whether it still occurs. Why tests or specs missed it. Which records it affected, including ones still in progress. What corrects itself, and what needs a backfill, a re-send or a manual fix.
10. **Not handled.** Cases considered and not coded, with how you looked for them. Work outside the scope, with links to the follow-up tickets.
11. **Review record.** For each self-review, give the base, commit, scope, review mode, tier and findings. Record the optional P3-only pass as unused or used across both phases and resumes, including any fixes and their verification. Note severity corrections and why. Include direct checks of trivial P3 edits and bot runs used ("n of 5"). Distinguish missing verdicts from completed reviews. Give the fix or evidence for each P0, P1 and P2 before READY. List remaining P3s as non-blocking with a thread link or self-review reference. Keep these separate from fixed or disproved findings. They need no follow-up ticket or decision unless a user instruction or repository rule requires action.
12. **Rollout.** Steps a human must take in production, how to see it working or failing, and how to roll it back.

When a flow has more than three steps, add a diagram that the platform renders, such as a Mermaid block on GitHub. Plain text art does not render as a diagram.
