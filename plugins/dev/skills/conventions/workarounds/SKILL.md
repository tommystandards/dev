---
name: workarounds
description: Use when writing or reviewing code, configuration or instructions that make up for a bug, limit or missing feature in a library, tool, agent client, model or other dependency, or upgrading one, to label each workaround and delete it once fixed.
metadata:
  always-on: true
---

# Workarounds

Owns how code that makes up for a dependency's shortcoming is labelled, rechecked and removed.

- Ask what would remain if the dependency fixed its shortcoming. What the product wants either way is its own rule: build it without relying on the shortcoming, and leave it unlabelled. Only what would then be useless is a workaround.
- Keep a workaround in one place, behind the name of what it achieves, so deleting it changes nothing else.
- Label it where it lives: `WORKAROUND(<link>): <the shortcoming>, seen in <dependency and version>. Remove when <what to observe>.` Link the dependency's own issue or documentation, otherwise a work item. Where the file holds no comments, put the same line in a work item.
- When upgrading a dependency, find its labels with `git grep -n 'WORKAROUND('`, and try each without the workaround. Delete one that is no longer needed, with its tests, settings and documentation, in the upgrade's pull request, and tell the user what the upgrade made unnecessary. Otherwise update the version in its label.

```text
# WORKAROUND(https://github.com/example/client/issues/12): the client drops the last line of
# piped input, seen in client 2.1. Remove when a file with no final newline arrives whole.

Not a workaround: "a rare case doesn't block a merge" holds however well the reviewer rates.
```

## Check

Check that each thing that would be useless once a dependency is fixed carries its label, that nothing the product wants for itself does, and that an upgrade tried each of that dependency's workarounds deleted those no longer needed and told the user.
