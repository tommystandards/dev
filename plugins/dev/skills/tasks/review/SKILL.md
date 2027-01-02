---
name: review
description: Use when reviewing a commit, PR, range or working change, or asked whether a code fix is right, before calling one ready or merging it, and when fixing findings and reviewing again. A listed skill for documentation or designs alone goes first.
metadata:
  covers-commands: ["tj review", "codex review"]
  covers-moments: [review]
  loads-on: {run: gh pr diff 12}
  not-on: {run: git status}
---

# Review a change

## Running the review

Freeze the target: a PR's merge base and head as full commit IDs, both endpoints of a two-endpoint diff, or the staged, unstaged and relevant untracked files of working changes. Read the contributor instructions for the affected paths and the accepted designs, or their steps, that the change builds, as the user accepted them. Then open each listed skill, from the plugins the target selects, that covers what the change touches, such as its code, tests, docs or workflows. Review is read-only.

### Run the native reviewer

Dispatch one native pass. Inside an existing native review (`codex review` or Claude's built-in `code-review`), examine the candidate directly and return findings to the caller, which applies the designs and conventions below. Review a committed candidate in a clean checkout at the frozen head, a disposable detached one if needed, leaving the user's checkout in place. Resolve project selections in the target context, and report any selection or host inventory you can't verify there.

- **Codex:** from the target worktree root, run the [Codex reviewer](scripts/codex_review.py) with Python 3.12+ and `--range <base-sha> <head-sha>`, `--commit <sha>`, `--uncommitted` or `--staged`, plus `-- <paths...>` to bound it.
- **Claude Code:** invoke the built-in `code-review` through the Skill tool with `<base-sha>..<head-sha>`, plus ` -- <quoted paths>` to bound it; for one commit, the diff it introduced; for working changes, only the pending staged, unstaged and relevant untracked changes, or just the index when asked for staged only. Keep a requested effort and omit posting and fixing flags. If the Skill tool can't call it, run `claude -p '/code-review <same target and scope>'` from the target.

Check what the reviewer examined. If it fails, skips files, the candidate moves or the runner can't honour the comparison, report the gap and continue the read-only assessment over the requested diff, naming the checks you ran.

### Apply the target's conventions

Run the [resolver](../../../scripts/conventions.py) with Python 3.12+, the reviewing host and a directory holding the changed paths, once per distinct project selection:

```sh
python -I /path/to/installed/scripts/conventions.py --host codex --project .   # --host claude in Claude Code
```

Apply each relevant returned `body` to the changed behaviour in its scope, reading truncated ones at their returned paths and verifying their hashes. Supplement the native result only with departures from those designs and these convention skills of the active, target-selected plugins, leaving project instructions to the native pass. Count an identical body once per scope.

The resolver finds installed plugins only. For a selected plugin it lists under `gaps` whose skills your session lists, such as one the agent's tooling loaded from a folder at launch, open its convention skills relevant to the change and apply them as returned bodies, unless their folder or manifest shows another publisher's plugin of that name. Report each plugin applied this way with the folder it was read from, the selections neither covers, conflicting rules and resolver errors with their paths. An empty selection needs only the native review and the designs.

Trace each finding, native, design or convention, through its callers, across languages, and confirm it with a focused reproduction or project check, or a departure by citing the design against the change. Keep each demonstrated in-scope defect once, with its file and line, the real caller, input or upstream contract that triggers it, its consequence, and the design or convention it breaks or the failure it shows. Drop a finding nothing triggers, and add no code for it. Rate each:

- `CRITICAL`: an immediately exploitable security, data-loss or catastrophic availability defect.
- `HIGH`: a likely correctness, security or boundary failure with material impact, or an unaccepted departure from an accepted design.
- `MEDIUM`: a concrete defect with limited impact.
- `LOW`: a concrete rule violation with small impact.

End with the comparison and paths, the native reviewer's outcome, designs and conventions applied, checks run and coverage gaps.

## Acting on findings

Fix findings only in work you are implementing or the user asks you to fix; a review-only request ends at the findings. Fix each finding on the reviewed branch, with a test that fails before the fix and passes after where the defect is testable. Defer only a finding that pre-existed and the change doesn't worsen, recording it with a done-when as [`dev:work-items`](../../conventions/work-items/SKILL.md) says; the one other deferral is below. After the first round, review only the diff since the last reviewed head, freezing it as above with that head as the base, and give a verdict on each earlier finding. Where the agent's tooling or the project asks you to check your fixes before the head's next review, do so once, on the fixes alone and with the skills it names, and fix what that finds. The check is neither a round nor the head's one review, which the head still needs. After a base merge, review the PR's diff against its new base instead, with a verdict on each earlier finding. As that one other deferral, file a later finding on lines no fix touched as a work item unless it is CRITICAL or HIGH, or something since the last reviewed head introduced or worsened it. The top two severities of the reviewer that ran count as CRITICAL and HIGH: the review command the agent's tooling provides where `dev:pull-requests` runs one, otherwise the native reviewer. After that reviewer's round cap, or three rounds where it has none, stop and hand the open findings to the user with a recommendation. Where you may fix findings, you may fix those too without asking, but say what the fixes change, and keep them out of every push and review until the user agrees to them. Once the user agrees, or when the head changes after the cap for another reason, the new head gets one review of the diff since the last reviewed head, which isn't a round, and its open findings go to the user.
