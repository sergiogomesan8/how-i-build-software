---
name: slicing
description: >-
  Splits work the way the user plans it: a feature into vertical stories, the most valuable first, and a defined story into tasks, each with one or more small merge requests, leaving out whatever the current story doesn't need (YAGNI). Use when planning a feature or a big piece of work, ordering or trimming stories, breaking a story into tasks, before creating tickets, or when the user mentions a feature, epic, story, task, slice, slicing, YAGNI, "partir" or "dividir".
---

# Slicing: features, stories and tasks

The model, the rules and the why are in [vertical-slicing.md](../../docs/planning/vertical-slicing.md), and what not to build is in [yagni.md](../../docs/software-design/yagni.md). Read both before splitting.

Tickets go where the project keeps them; if that isn't clear, ask. Never create, change or close a ticket without the user's OK.

## 1. The feature

Name the feature in one sentence and say why it matters. If its ticket already exists, read it and propose only what's missing.

## 2. Stories

Split the feature into stories:

- **Vertical.** Each story is behaviour the user can use and check, working end to end. Name it after that behaviour, never after a layer.
- **The most valuable first.** Prefer a minimal version of several stories to a complete version of one. Propose dropping the stories worth little.
- **Keep splitting.** Check each story for smaller stories that still work end to end.

Present them and wait:

```
Feature: <name> — <why>

Stories, most valuable first:
1. <story> — the user can <what they can do and check>
2. <…>

Dropped or left for later: <story> — <why it's worth little now>
```

The user decides the order and may merge, split or drop stories. Don't split them into tasks yet: each story is defined first, with the `specs` skill.

## 3. Tasks, once the story is defined

When the story has its validated scenarios, look at how many there are: many scenarios are a sign that it still splits, so propose that first. Otherwise split it into tasks:

- **One task, one change in one component.** It can take several merge requests.
- **Tasks may follow layers or components** (database, backend, frontend, mobile, infrastructure, design). The story has to work end to end; each task on its own doesn't.
- **Every story has at least one task.**

```
Story: <name>
Tasks:
1. <component>: <the change>
2. <…>
```

Wait for the OK. Then the `tdd` skill drives each task, in one or more merge requests, each with its own branch: propose where to split when the change holds more than one behaviour or meaningful change. A task that comes up along the way is proposed and added to its story.

Propose closing the story only when all its tasks are merged and its acceptance tests pass.

## YAGNI, at every step

Before proposing a story, a task, a file, a setting, a dependency or a ticket, check that the current story needs it. If it doesn't, leave it out and say so in one line:

```
Left out: <what> — no current story needs it
```

If the user asks for something ahead of need, name the four costs (building it, the delay, carrying it, repairing it) and let them decide. YAGNI never leaves out tests or refactoring.
