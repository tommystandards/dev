---
name: delivery
description: Use when starting, scoping or finishing requested work, fixing a bug, ending a turn or reporting what was done, to decide when the outcome is finished.
metadata:
  covers-moments: [plan, report]
  loads-on: {run: gh pr merge 12}
  not-on: {run: git status}
---

# Delivery

Owns the unit of work, the path from a request to its finished outcome, how a turn ends, and defect repair.

- The requested outcome is the unit of work. Report it done only when nothing requested remains, even after a PR merges; otherwise name what remains.
- End a turn only when nothing you can do remains and each requested part is done, with its item resolved or left as [work items](../work-items/SKILL.md) says and any closeout the agent's tooling records; blocked, with its item left open with its reason and resume condition, as [work items](../work-items/SKILL.md) says; or waiting on something that wakes you by itself, such as a background command, a subagent, a pull-request watch or another session's message, on a decision or action asked of the user, at the top of your reply when first asked, or on a successor session that has taken it.
- Before the first edit, read the contributor instructions and selected conventions for the paths you expect to change, and settle the success condition from repository evidence.
- Repair a defect at its cause: reproduce it or anchor it in direct evidence, trace the symptom to the first incorrect state, make the smallest repair of that cause, and add a regression test at the tier [testing](../testing/SKILL.md) gives the failing code. Run the test before the repair to see it fail where its environment exists locally; otherwise say in the PR that the failure wasn't shown. Fix the error itself, keeping its assertions and coverage; change a timeout only with a diagnosis, as [verification](../verification/SKILL.md) says.
- Keep one writer per checkout, giving a concurrent writer or build its own worktree. Run independent read-only questions in parallel; keep the diagnosis, design decisions and final judgment yourself, and check a delegated change against Git before relying on it.
- Divide work too big for one pass into phases that each leave the tree building and passing, each with its own verification check, delivered in one PR unless [pull requests](../pull-requests/SKILL.md)' split test holds. A phase that ships something a later phase consumes states its exact shape. Keep the checkpoint, next action and evidence of what passed and failed in the tracked plan, `plans/<name>/PLAN.md`, and delete it once the work is finished. Record each decision in the document that owns it, such as the design or the rule it changes.
- Fix a wrong check, rule or shared tool in the repository that owns it, or report it to the user. For an ambiguous or silent rule, propose concrete wording and keep working under the existing rule.
- When the user proposes an approach, state its main cost and any cheaper alternative before taking it.
- While a requested goal is unfinished, start no unrelated work, such as triage, dependency updates or standards edits, unless the user asks.
- When you finish requested work, or the user asks where it stands, open the report with what is different for them, after only a decision or action you ask of them and before any status, link or check result. Give it as a table with a row for each change, even for one: what happened or what they couldn't do before, what happens now, and whether it works for them already or what still has to happen first, such as an update, a restart or a release. Cover everything since their request, not only the last step, and say plainly what is still as it was. Name what they see or do, not the pull requests, files or rules that did it. When nothing is different for them, as after an investigation, a review or a refactor, open with the answer or say so in one line.
- Report what was verified and how, marking unavailable evidence unknown.

```text
| Before | Now | Works for you |
| --- | --- | --- |
| Export stopped at 1,000 rows | It exports every row | Yes, in new windows |
| An expired sign-in lost your draft | Nothing yet: the fix waits for your yes | No |
```

## Check

Before starting or resuming work, find existing work and choose the branch as [branching](../branching/SKILL.md) says, and finish your open PRs as [pull requests](../pull-requests/SKILL.md) says. Before ending a turn, check that each requested part is done, blocked or waiting as above, and that a report of finished work, or of where it stands, opens with what is different for the user, after only what is asked of them, as a table of before, now and whether it works for them yet, or the answer when nothing is different.
