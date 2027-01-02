---
name: workarounds
description: Use when writing or reviewing code, configuration or instructions that make up for a bug, limit or missing feature in a library, tool, agent client, model or other dependency, or when one has a new version, to label and later delete the workaround.
metadata:
  covers-files: ["**/*.rs", "**/*.py", "**/*.pyi", "**/*.ts", "**/*.tsx", "**/*.mts", "**/*.cts", "**/*.js", "**/*.jsx", "**/*.mjs", "**/*.cjs", "**/*.vue", "**/*.svelte", "**/*.cs", "**/*.fs", "**/*.razor", "**/*.c", "**/*.cc", "**/*.cpp", "**/*.cxx", "**/*.h", "**/*.hh", "**/*.hpp", "**/*.hxx", "**/*.ixx", "**/*.go", "**/*.java", "**/*.kt", "**/*.kts", "**/*.scala", "**/*.swift", "**/*.m", "**/*.mm", "**/*.rb", "**/*.php", "**/*.dart", "**/*.ex", "**/*.exs", "**/*.lua", "**/*.sh", "**/*.bash", "**/*.ps1", "**/*.sql", "**/*.proto", "**/*.yml", "**/*.yaml", "**/*.toml", "**/*.json", "**/*.tf", "**/*.csproj", "**/*.props", "**/*.cmake", "**/CMakeLists.txt", "**/Dockerfile*", "**/AGENTS.md", "**/CLAUDE.md", "**/SKILL.md"]
  covers-commands: ["cargo add", "cargo update", "cargo upgrade", "uv add", "uv lock", "pip install", "npm update", "pnpm update", "yarn upgrade", "dotnet add", "go get", "brew upgrade"]
  loads-on: {write: src/export.rs}
  not-on: {write: README.md}
---

# Workarounds

Owns how code that makes up for a dependency's shortcoming is labelled, retried and removed.

- Ask what would remain if the dependency fixed its shortcoming. What the product wants either way is its own rule: build it without relying on the shortcoming, and leave it unlabelled. Only what would then be useless is a workaround.
- Keep a workaround in one place, behind the name of what it achieves, so deleting it changes nothing else.
- Label it where it lives: `WORKAROUND(<dependency> <version seen>, <link>): <the shortcoming>. Remove when <what to observe>.` Link the dependency's own issue or documentation, otherwise a work item. Where the file holds no comments, put the same line in a work item.
- When a dependency has a new version, whether you upgrade it, it updates itself or its host changes it, find its labels with `git grep -nF 'WORKAROUND(' -- :/` and in the tracker, and try each without the workaround. Once no version still in use needs one, delete it, in the upgrade's pull request or one of its own, with the settings, documentation and tests of how it worked, keep the tests of what it achieved, and tell the user what the new version made unnecessary. Update the version in the label of one that stays.

```text
# WORKAROUND(client 2.1, https://github.com/example/client/issues/12): the client drops the
# last line of piped input. Remove when a file with no final newline arrives whole.

Not a workaround: "a rare case doesn't block a merge" holds however well the reviewer rates.
```

## Check

Check that each thing that would be useless once a dependency is fixed carries its label, and that nothing the product wants for itself does. For a new version, check that each of that dependency's workarounds was tried, that those no version in use needs were deleted with the tests of what they achieved kept, and that the user was told.
