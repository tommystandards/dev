---
name: comments
description: Use when creating, changing or reviewing a module or source file in any language, writing, editing or reviewing a docstring, code comment or TODO, or deciding whether a comment should stay.
---

# Code comments

Owns module and file summaries, explanatory comments and TODOs. Each language owns documentation syntax and how to document exported items.

- At the top of each module or source file you create or change, after any required preamble, summarise the purpose of the whole module or file in one sentence. Say what it does for its callers or users beyond what its name tells them.
- Use the language's module or file documentation syntax, falling back to a leading comment where it has none. One summary covers a file that is a module. Skip generated files and formats that allow neither.
- Add an inline explanation only for a legacy trap or non-obvious intent the summary leaves out, such as a storage constraint, a concurrency guard or a serialisation quirk. State it in one specific sentence.
- Leave to names, types and the diff what they already say: cut a comment that repeats a name, says what the code does not do, defends an unquestioned choice, describes past behaviour, restates a documented convention or explains a redo after review.
- Put intent in a name first: a magic string becomes a named constant, a repeated check a method or property of the value, a repeated mapping one function.
- Write a TODO only when the comment implies future work: `TODO(<work item reference>)` for a deferred deliverable, a plain `TODO:` for a decision waiting on someone else. Keep a `WORKAROUND(` label whole, in the form [dev:workarounds](../workarounds/SKILL.md) gives.

## Check

Read each required summary on its own. Can you tell what the whole module or file does? Rewrite one that only repeats the filename or describes an implementation detail. Cut inline explanations that repeat the summary or capture no trap or non-obvious intent. Check each TODO against its purpose.
