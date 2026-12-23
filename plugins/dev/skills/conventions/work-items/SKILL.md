---
name: work-items
description: Use when creating, linking, updating or closing an issue or work item, commenting on one, commenting on or editing a pull request, choosing a tracker, or noting a problem found during other work.
---

# Work items

Owns which tracker records work, what an item holds, creating, linking and writing to items, reading a pull request before commenting on or editing it, and problems noticed during other work.

- Record work in the tracker the project selects, under its creation policy, and report it when the tracker refuses or fails.
- Make every item hold why it matters and a done-when someone can observe, as `design:requirements` defines it. A requested item also holds the outcome the requester wants, quoted in their own words, and you ask the requester one question for each missing part instead of inferring it. An item nobody requested, such as a noticed problem or a deferred finding, holds the evidence you saw and a proposed done-when.
- Before commenting on or editing an existing item or pull request, read its current body, comments and reviews, and a pull request's changed files. Comment only with what they don't already say, apart from answering review comments as [respond comments](../../tasks/respond-comments/SKILL.md) says. Record a requester's later decision as a comment that quotes it and names the part of the item it changes.
- Search the tracker before creating an item, and link an existing item, branch or PR that already owns the work.
- Create an item once. After a create times out, look it up before writing again, and complete a partly applied create, such as a missing parent or status.
- When you notice an unrelated problem, keep the current goal and next action, tell the user, and record it in the tracker when the project and user permit. Fix it within the current work only when that work's acceptance depends on it. Switch goals only when asked to; a question or complaint is not a request.
- Link a PR that delivers an item and move the item to In Review, continuing the PR through any tracker error.
- Resolve an item only once its done-when is verified, which a merged PR alone does not show, and record that evidence on it. Keep an unknown cause unknown until evidence confirms one, and keep a blocked item's reason and resume condition.
- When picking work, take the first unblocked, high-value item and say why. Rule an item out only on a fact one command settles, such as work already in flight or a decision only its owner can make.

## Check

Check that each item and noticed problem is in the project's tracker, searched for first and created once; that it holds why it matters and an observable done-when, asked of the requester when missing and proposed when nobody requested it, with the evidence seen for an unrequested item; that a requested item holds the requester's quoted outcome, with later decisions quoted; that each comment on or edit to an existing item or pull request followed a read of its body, comments and reviews, and a pull request's changed files, and that each comment other than an answer to a review comment on your own pull request adds only what they don't already say; and that it was resolved only on verified evidence.
