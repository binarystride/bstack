# Review the result and open a PR

"It compiles" is not evidence. The [Prove It Works principle](../../skills/principles/references/prove-it-works.md) makes the agent check the real artifact before it reports success, and your job is to make "the real artifact" checkable. This page covers stating a finish condition, reviewing the change with fresh eyes, and opening a PR you'd want to review.

## State the finish condition up front

Put what done means in the first prompt, in whatever words fit:

```text
add json output to this command. text output stays byte-identical, the json parses, both run against the sample project. show me the evidence.
```

Now the agent has three checks it can run, not a mood to satisfy. When the reply comes back, it should carry the exact commands and outputs. If a check couldn't run, a good reply says "inconclusive", and you should treat a confident reply without evidence as a red flag.

Match the check to the change:

- A CLI change runs the real command.
- A UI change walks the changed flow in the running app. For an existing screen, Ship puts matching base and head screenshots side by side in the PR. For a brand-new screen, it shows desktop and mobile captures and explains why there is no baseline.
- A parser or migration replays a saved input.
- A perf change compares before and after profiles.
- A storage change reads back the written value.

## Give the agent a harness to drive

The UI bullet above hides a real requirement. The agent needs a scripted way to drive your app.

If your project already has one, a Playwright suite, an e2e runner, a demo recorder, an expect script, say so once and agents will reuse it. That is always the better path, because a checked-in harness knows your app's startup, env, and prompts.

**Worth building once:** a short checked-in doc naming the launch command, the env the app needs, and what a healthy start looks like. Every agent that touches the repo after you gets it for free, and it stops each one rediscovering your startup by trial and error.

## Review it before you push with `/review`

```text
/review
```

[`/review`](../../skills/review/SKILL.md) checks the change against repository rules and tests, reads the changed code and traces the impact on callers and downstream outputs. It follows `REVIEW.md` at the root and `AGENTS.md` from the root down to each changed file. A separate fresh reviewer checks each distinct candidate against the evidence before you see a finding.

For a small change or a tighter budget, use `/review --quick`. It spends less on finding defects and keeps the same independent verification.

- `--low`, `--med`, `--high` set the depth tier, which picks the model and reasoning effort every pass runs at. `--low` is the default. All tiers use Sol 6.1 in Codex and Opus 5.5 in Claude Code, at medium, high, and xhigh effort respectively.
- `--fix` alternates reviewing and fixing until nothing above P3 remains.
- `--base <ref>` sets what the diff is taken against.

## Open the PR

```text
open the pr. small ordered commits, evidence in the description.
```

Five narrow PRs beat one fat one, and stacked follow-ups beat a growing branch. Rebase the work into small ordered commits and put the evidence in the description. If you want AI writing patterns removed, explicitly request [`/unslop`](../../skills/unslop/SKILL.md) before you post it.

An open PR starts collecting blockers immediately: checks fail, reviewers comment, trunk moves. Take them in order, batch the fixes into one push so checks restart once, and stay skeptical of the review list. Humans and bots file real catches and noise together. A real finding gets a fix; noise gets dismissed with the disproof posted on the thread.

To hand an agent a whole ticket and come back to a finished PR, use [`/ship`](../../skills/ship/SKILL.md). It runs these steps in order, loops with your review bot, and stops at a PR you only need to read and merge.

Ship checks the plan before coding. If a bug claim lacks evidence, it stops with options and opens no PR. You can explicitly request a defensive change anyway. Ship audits the whole diff for scope and unnecessary machinery before simplifying it. Repeated defects in one flow prompt a fresh look at the premise and design.

Before final verification and self-review, Ship makes one pass over the task's changed code and affected callers using [Codebase Design](../../skills/principles/references/codebase-design.md) and [Code Simplification](../../skills/principles/references/code-simplification.md). These shared references cover useful module ownership, interface tests, and incremental changes that preserve behavior. Ship applies worthwhile edits and verifies them; leaving code unchanged is a valid result.

## Use a more lenient review threshold with `/ship --fast`

```text
/ship --fast add an empty state to the saved searches list using the existing empty-state component. verify the empty and populated states in the running app.
```

[`/ship --fast`](../../skills/ship/SKILL.md#fast-mode) uses Quick self-review and keeps the shipping workflow, including self-review, the review bot, CI, and the finish condition. P0 and P1 findings still block. P2 and P3 findings are recorded as deferred, without fixes, extra investigations, follow-up tickets, or another review round solely for those findings. A completed bot verdict with only P2/P3 satisfies the review gate; a pending bot run does not.

The PR and final reply name fast mode and disclose deferred findings. Repository-required checks, approvals, and explicit instructions to fix a finding still apply. Omitting `--fast` starts a new run with the normal threshold; resuming a PR preserves its recorded mode unless you explicitly request a different one. Fast mode saves the work of chasing lower-priority findings and keeps the same merge-ready finish line. It never merges the PR.

Next: [Steer with principle names](./05-principles.md).
