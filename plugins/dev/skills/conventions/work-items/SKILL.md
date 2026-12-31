---
name: work-items
description: Use when creating, linking, updating or closing an issue or work item, choosing a tracker, noting a problem found during other work, or when the user complains, reports a problem or says something keeps happening.
metadata:
  covers-commands: ["gh issue create", "gh issue edit", "gh issue close", "gh issue reopen", "tj item create", "tj item edit", "az boards work-item create", "az boards work-item update", "gh issue comment"]
---

# Work items

Owns which tracker records work, what an item holds, creating and linking items, and problems noticed or raised during other work.

- Record work in the tracker the project selects, under its creation policy, and report it when the tracker refuses or fails. Record a problem whose cause lies in another repository the user or their organization maintains in that repository's tracker instead. When someone else maintains the repository, the current project's included, write to its tracker only when the user asks. Until then, record a problem that affects a project the user or their organization maintains in that project's tracker, and any other only in your reply.
- Leave out of every item and comment, its evidence included, secrets, personal data and anything about a private project that the tracker's readers couldn't already see, such as its code, data, hosts, clients, paths or plans. Cut or paraphrase a quote that holds any of these. Put a security weakness, or a project's exposure to a known one, that isn't public yet only in a private tracker of the project that causes it or is exposed, whichever tracker the first rule gives, or in your reply when there is none.
- Make every item hold why it matters and a done-when someone can observe, as `design:requirements` defines it. A requested item also holds the outcome the requester wants, quoted in their own words, and you ask the requester one question for each missing part instead of inferring it, except for a raised problem, which is recorded first as below. An item nobody requested, such as a noticed problem or a deferred finding, holds the evidence you saw and a proposed done-when. An item that changes how code is to be built, such as a refactor or a new structure, also says what new code follows until it lands, as [refactors](../refactors/SKILL.md) says.
- Record a requester's later decision as a comment that quotes it and names the part of the item it changes.
- Search the tracker before creating an item, and link an existing item, branch or PR that already owns the work.
- Create an item once. After a create times out, look it up before writing again, and complete a partly applied create, such as a missing parent or status.
- When the user raises a problem, even as a complaint, a question or an aside, record every part of it in the same turn, before you reply: comment on the item that covers that part, or create one, in the tracker the first rule gives. Raising it is the user's authority for that write, except to a tracker someone else maintains, or where they or the project said not to write. Leave out heated wording. Never hold the record back for a missing part, even when they asked for an item: write a done-when marked as proposed, and say so in the reply. Name in the reply each part and its item, or why a part isn't recorded. Work on it then only when it belongs to the current goal, another rule has you fix it or the user asks.
- When you notice an unrelated problem, keep the current goal and next action, tell the user, and record it in the tracker when the project and user permit. Fix it within the current work only when that work's acceptance depends on it. Switch goals only when asked to; a question or complaint is not a request.
- Link a PR that delivers an item and move the item to In Review, continuing the PR through any tracker error.
- Resolve an item only once its done-when is verified, which a merged PR alone does not show, and record that evidence on it. Keep an unknown cause unknown until evidence confirms one, and keep a blocked item's reason and resume condition.
- When picking work, take the first unblocked, high-value item and say why. Rule an item out only on a fact one command settles, such as work already in flight or a decision only its owner can make.

## Check

Check that each item and noticed problem is in the tracker the rules above give, searched for first and created once, or in the reply with why it isn't recorded; that every part of a problem the user raised was recorded there before the reply, which names its item, or that the reply says why it wasn't recorded; that nothing was written that the rules above leave out, or to a tracker they keep for when the user asks; that each item holds why it matters and an observable done-when, asked of the requester when missing and proposed for a raised problem or when nobody requested the item, with the evidence seen for an unrequested item; that an item that changes how code is to be built says what new code follows until it lands; that a requested item holds the requester's quoted outcome, with later decisions quoted; and that it was resolved only on verified evidence.
