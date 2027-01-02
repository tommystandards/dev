# Development standards

Apply these language-agnostic conventions to how a change is branched, committed,
verified, reviewed and landed. Use `dev:review` to review a PR, commit range, or
working change once across language and package boundaries. It checks the
changed behavior and the conventions adopted by the target repository, then
returns one set of findings.

In Claude Code invoke `/dev:review` with the PR or range. In Codex select
`dev:review` from the skill picker and give it the same target.
Use `dev:respond-comments` to answer reviewers on your own pull request.
Requirements and design before code are the `design` plugin's, from
[tommystandards/design](https://github.com/tommystandards/design). Claude Code installs it
with `dev`, which depends on it; in Codex, select it yourself.
[Install the plugin](docs/install/README.md) · [Review procedure](plugins/dev/skills/tasks/review/SKILL.md)

## Using the conventions

Each convention lives in full in the skill that applies it and owns one
subject. A project's own instructions and explicit exceptions take precedence.

| Skill | What it covers |
| --- | --- |
| [`dev:delivery`](plugins/dev/skills/conventions/delivery/SKILL.md) | The unit of work, defect repair, plans, weighing a proposed approach, no unrelated work mid-goal, reporting and how a turn ends |
| [`dev:branching`](plugins/dev/skills/conventions/branching/SKILL.md) | Existing work, branch base and name, and cleanup |
| [`dev:commits`](plugins/dev/skills/conventions/commits/SKILL.md) | Commit cadence, staging, messages and pushing |
| [`dev:pull-requests`](plugins/dev/skills/conventions/pull-requests/SKILL.md) | Opening, scoping, describing and landing a PR, when it is ready, what one PR contains, when a goal may split into several, and finishing open PRs before new work |
| [`dev:verification`](plugins/dev/skills/conventions/verification/SKILL.md) | Local checks, CI waits and hung checks, failing tests and suspected flakes |
| [`dev:testing`](plugins/dev/skills/conventions/testing/SKILL.md) | Which tests to write, their tier, what they assert and when to use a test double |
| [`dev:work-items`](plugins/dev/skills/conventions/work-items/SKILL.md) | Tracker selection, item content, creating and resolving items, and recording the problems and ideas the user raises |
| [`dev:refactors`](plugins/dev/skills/conventions/refactors/SKILL.md) | What new code follows while a refactor, new structure, pattern or replacement waits to be built, and removing that wording once it lands |
| [`dev:modelling`](plugins/dev/skills/conventions/modelling/SKILL.md) | One type for each thing the product is about, its life stages as state, even when another system stores it; always in an agent's instructions where its tooling reads `always-on` |
| [`dev:comments`](plugins/dev/skills/conventions/comments/SKILL.md) | When a code comment earns its place, and how a TODO is written |
| [`dev:workarounds`](plugins/dev/skills/conventions/workarounds/SKILL.md) | Labelling what exists only because a dependency falls short, and deleting it once a new version fixes that; `always-on`, as `dev:modelling` is |
| [`dev:logging`](plugins/dev/skills/conventions/logging/SKILL.md) | What is logged, and where routine detail goes instead |
| [`dev:configuration`](plugins/dev/skills/conventions/configuration/SKILL.md) | Settings files: where each scope's file lives, how settings nest and are named, defaults, renamed keys and validation |
| [`dev:adopting-conventions`](plugins/dev/skills/tasks/adopting-conventions/SKILL.md) | Task: proposing, adopting or changing a shared convention, and resolving it against a project's instructions |
| [`dev:review`](plugins/dev/skills/tasks/review/SKILL.md) | Task: reviewing a change with the host's native reviewer, its accepted designs and the target's conventions |
| [`dev:respond-comments`](plugins/dev/skills/tasks/respond-comments/SKILL.md) | Task: drafting replies to reviewers on your own pull request |

GitHub conventions live in [tommystandards/github](https://github.com/tommystandards/github):
the `github` plugin for `gh`, issues, reviews and comments, and the `github-actions` plugin
for workflows. Select them beside `dev`.

Enable the `dev` plugin for a project to make these conventions available to
the agent. Both clients list each convention by its description, and
`dev:review` applies the ones the project selected.

A convention marked `metadata: {always-on: true}` in its frontmatter, such as
`dev:modelling`, is also in the agent's instructions wherever the tooling that
starts the agent reads that key. Nothing in this repository reads it, and Claude
Code and Codex don't: without such tooling it loads by its description, as the
others do.

`covers-files` and `covers-commands`, under the same `metadata`, name the files
and commands a convention is about, written as the
[publisher layout](https://github.com/tommystandards/plugin-template#how-a-publisher-is-laid-out)
says. TJentic shows or names the convention to an agent at its first such step.

## Layout

This repository follows the
[publisher layout](https://github.com/tommystandards/plugin-template#how-a-publisher-is-laid-out).
The `dev` plugin lives at `plugins/dev/`. Its rule sets are in
`skills/conventions/` and its procedures, `review`, `respond-comments` and
`adopting-conventions`, are in `skills/tasks/`. Both plugin manifests list both folders.
`scripts/conventions.py` finds the conventions of each plugin a project selected,
for `dev:review`.

## Contributing

Follow the [adoption instruction](plugins/dev/skills/tasks/adopting-conventions/SKILL.md)
when proposing a shared rule.
