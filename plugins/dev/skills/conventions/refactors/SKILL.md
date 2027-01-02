---
name: refactors
description: Use when recording, accepting or putting off a refactor, new structure, shared pattern or replacement that isn't being built now, writing code in an area one will change, or landing or dropping one, to settle what new code follows until then.
metadata:
  covers-commands: ["gh issue create", "gh issue edit", "gh issue comment", "gh issue close", "tj item create", "tj item edit", "az boards work-item create", "az boards work-item update"]
  loads-on: {run: tj item create}
  not-on: {run: git status}
---

# Refactors

Owns what new code follows while a refactor, new structure, pattern or replacement waits to be built, and where that is written.

- When you record such a change, or its owner accepts it, and it isn't being built now, decide in the same turn whether new code follows it already, and write the answer and its reason on the item.
- Only a change its owner accepted binds new code. Until then write no rule, keep new code in today's shape, and name in your reply what the owner would be accepting.
- Decide for each part of the change. New code follows a part when it can take its final place and shape on its own. It keeps today's shape where following would leave two ways of doing one thing, or needs something the change hasn't built yet.
- Put what new code follows in the skill that writing that code loads, or in the project's contributor instructions where no skill of its own covers it, in the same piece of work as the item. Start it with `Until <item link> lands:`, and say what goes where, which parts wait, and that existing code stays where it is. Leave out what that file's readers couldn't already see, the link included, as [work items](../work-items/SKILL.md) says of an item.
- Write code that belongs inside a file the change will move in that file, as a unit that can move whole, and leave the move to the change. When the change is already being built, choose your base as [branching](../branching/SKILL.md) says.
- Add removing the `Until` wording to the item's done-when. When the change lands or is dropped, delete the wording, or keep what still holds as a standing rule, in the same pull request, or in one beside it where the skill lives in another repository.

```text
Accepted, not started: "Split `server/` by feature, on a new event bus."
In the skill that server code loads:
"Until https://github.com/example/app/issues/12 lands: put a new feature in `server/<feature>/`.
Publish on today's bus, and leave existing files where they are."
```

## Check

Check that each recorded or accepted change of this kind that isn't being built says on its item whether new code follows it, that only an accepted one binds new code, that what new code follows is in a skill or instructions loaded when that code is written, with the parts that wait and, where its readers can see the item, its link, that no new code adds a second way of doing one thing or starts the move, and that no `Until` wording outlives its change.
