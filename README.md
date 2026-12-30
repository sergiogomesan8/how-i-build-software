<div align="center">

# How I build software

**AI agents write code fast. I still want to understand and decide everything that lands.**

My principles, my practices, and `no-yolo`, a Claude Code plugin that applies them.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code plugin](https://img.shields.io/badge/Claude_Code-plugin-d97757.svg)](#install)

[What it does](#what-it-does) · [Install](#install) · [First steps](#first-steps) · [Skills](#skills) · [Docs](#docs)

</div>

## What it does

Left alone, a coding agent tends to take decisions silently, build more than you asked for and hand you a diff too big to review. `no-yolo` makes Claude Code work the other way round:

- 🧭 **You decide.** Claude presents the options with their trade-offs and recommends one; you choose.
- 🔒 **Nothing lands without your OK.** Every commit, push and pull request is asked for separately. Claude never merges.
- 🧪 **Test first.** No production code without a failing test, and no code before the scenarios are validated.
- 🍰 **Small vertical slices.** Each story is something a user can use, and nothing is built ahead of need.
- 🐾 **Your pace.** Claude stops after each TDD step for feedback, until you tell it to go faster.

It has two parts: the [working rules](rules.md), loaded at the start of every session, and [skills](#skills) for the procedures that repeat.

It belongs to no specific project: each project keeps its own conventions, and they win over these whenever they make sense.

## Install

You need [Claude Code](https://code.claude.com/docs). Run these inside it, one at a time, once per machine:

```
/plugin marketplace add sergiogomesan8/how-i-build-software
```

```
/plugin install no-yolo@how-i-build-software
```

Then **start a new session**, because the rules load when a session starts. To check it works, ask Claude: *"What are the rules for committing?"* It should answer that it needs your explicit OK.

<details>
<summary><b>Update or uninstall</b></summary>

<br>

Update it, or turn on auto-update for this marketplace in `/plugin`:

```
/plugin marketplace update how-i-build-software
```

To uninstall it, open `/plugin` and remove `no-yolo` from the installed plugins.

</details>

## First steps

Ask for what you need in your own words, in your language, and Claude picks the skill:

> I want users to be able to reset their password. Let's split it into stories.

You can also call a skill by name, for example `/no-yolo:slicing`. This is how a feature moves through them:

```mermaid
flowchart LR
    feature([Feature]) --> slicing["<b>slicing</b><br>stories"]
    slicing --> specs["<b>specs</b><br>validated scenarios"]
    specs --> tasks["<b>slicing</b><br>tasks"]
    tasks --> tdd["<b>tdd</b><br>red, green, refactor"]
    tdd --> commit["<b>commit</b><br>one per cycle"]
    commit -->|next cycle| tdd
    commit --> request["<b>merge-request</b><br>one meaningful change"]
```

You don't have to go through all of it: each skill also works on its own.

## Skills

| Skill | What it does |
|---|---|
| [`slicing`](skills/slicing/SKILL.md) | Splits a feature into vertical stories, the most valuable first, and a defined story into tasks, each with one or more small merge requests. Leaves out whatever the current story doesn't need. |
| [`specs`](skills/specs/SKILL.md) | Before any code: the story, the open questions and the acceptance scenarios, validated. Kept in the repo when the project runs Gherkin; only in the story's ticket when it doesn't. |
| [`tdd`](skills/tdd/SKILL.md) | Drives the double loop: a failing scenario, then TDD cycles, deciding before each one whether to tidy first, and stopping after each step for feedback. |
| [`design-principles`](skills/design-principles/SKILL.md) | Applies my design principles when writing, reviewing or discussing code. |
| [`refactoring`](skills/refactoring/SKILL.md) | Names smells and applies refactorings and tidyings one small, safe step at a time. |
| [`commit`](skills/commit/SKILL.md) | Runs the project's checks, shows the change, proposes the message and asks before committing or pushing. |
| [`merge-request`](skills/merge-request/SKILL.md) | Checks the branch is ready, looks for stale docs, proposes where to split, writes the title and description, and asks before pushing and opening it. |

## Docs

The reasoning behind the rules, useful even if you don't install the plugin. The skills read these same docs, so there's a single source for each idea.

| Doc | What it covers |
|---|---|
| [Specs that don't rot](docs/ai-assisted-development/spec-driven-development.md) | Why I don't keep a spec per change, how executable scenarios keep the spec true, and what I do when a project doesn't run them. |
| [Vertical slicing](docs/planning/vertical-slicing.md) | How I split a feature into stories and a story into tasks, what goes first, and when a task takes several merge requests. |
| [YAGNI](docs/software-design/yagni.md) | Why I build nothing ahead of need, the four costs of doing it, and why it only works when change stays cheap. |
| [Software design principles](docs/software-design/principles.md) | My principles (readability, modularity, abstraction, encapsulation, hierarchy, testability), where they come from, how Beck's rules of simple design map onto them, and where SOLID falls short of them. |
| [Tidy First and refactoring](docs/software-design/tidy-first-and-refactoring.md) | Refactor versus tidying, each tidying, when and how to tidy, coupling and cohesion, and smells with their refactorings. |

## How this repo grows

- Only what defines how I work comes in: ideas I hold as my own and apply day to day. What I'm still studying stays in my notes until then.
- An idea comes in once I have applied it in a real project and it held up. Each doc links its sources.
- A skill comes in once a procedure has repeated in my day-to-day.
- Changes go through a pull request, like in any other project.

## License

[MIT](LICENSE).
