---
name: comments
description: Use when writing, editing or reviewing a code comment or TODO in any language, or deciding whether a comment should stay.
metadata:
  covers-files: ["**/*.rs", "**/*.py", "**/*.ts", "**/*.tsx", "**/*.js", "**/*.cs", "**/*.cpp", "**/*.h", "**/*.sh", "**/*.sql", "**/*.jsx", "**/*.mjs", "**/*.c", "**/*.cc", "**/*.hpp", "**/*.ps1"]
  loads-on: {write: src/export.rs}
  not-on: {write: README.md}
---

# Code comments

Owns explanatory code comments and TODOs. Each language's code-style convention owns documentation of exported items.

- Comment only a legacy trap or non-obvious intent you can state in one specific sentence, such as a storage constraint, a concurrency guard or a serialisation quirk. Re-read every comment you added before calling a change done.
- Leave to names, types and the diff what they already say: cut a comment that repeats a name, says what the code does not do, defends an unquestioned choice, describes past behaviour, restates a documented convention or explains a redo after review.
- Put intent in a name first: a magic string becomes a named constant, a repeated check a method or property of the value, a repeated mapping one function.
- Write a TODO only when the comment implies future work: `TODO(<work item reference>)` for a deferred deliverable, a plain `TODO:` for a decision waiting on someone else. Keep a `WORKAROUND(` label whole, in the form [dev:workarounds](../workarounds/SKILL.md) gives.

## Check

For code you wrote or are reviewing, name the specific trap each comment records, and cut each that fails these rules.
