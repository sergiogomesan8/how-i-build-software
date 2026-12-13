---
name: specs
description: >-
  Turns a need into a short story and validated acceptance scenarios before any code: write the story, ask the open questions, write the scenarios in the language of the domain, and get them validated. Use when starting a story, feature, task or bug fix, before the tdd skill, or when the user mentions a story, scenarios, Gherkin, acceptance criteria or specs.
---

# Specs: story, questions, scenarios

The why is in [spec-driven-development.md](../../docs/ai-assisted-development/spec-driven-development.md). This skill covers everything before the first line of code; then the `tdd` skill takes over.

## 0. Which mode

Look at how the project tests behaviour:

| Mode | When | Where the scenarios live | What stays after the merge |
|---|---|---|---|
| **Living scenarios** | The project runs Gherkin (Cucumber or an equivalent) | `.feature` files in the repo | The scenarios, as executable specs |
| **Scenarios for the change** | The project doesn't run Gherkin | The story's ticket, under *Scenarios*; each merge request lists the ones its task makes pass | The acceptance tests written from them; the scenario text dies with the story |

In the second mode, **no scenario file is ever committed**. If the mode isn't clear, ask.

## 1. The story

Half a page at most, in the project's ticket. If a ticket already exists, read it and propose only what's missing.

```
Why: <the need, and why now>
Context: <what exists today, what this touches>
Out of scope: <what this story won't do>
Questions: <open questions, filled with their answers as they come>
```

## 2. Clarify

Before any scenario, list the open questions: ambiguities, edge cases, errors, limits, permissions, what happens when something is missing or repeated. Ask them together, grouped, and write the answers into the story.

- **Open questions don't block the story.** What's clear gets its scenarios and goes ahead; what's still in doubt stays in the story's *Questions*, with no scenario and no code. When it's answered, it gets its scenario and its own cycles.
- If the user says "you decide", give the options with their trade-offs and a recommendation; the user chooses.

## 3. The scenarios

Write them in Gherkin, in either mode:

- **In the language of the domain**, never of the UI or the implementation: what happens, not how.
- **One behaviour per scenario**, with concrete values.
- **Each rule of the story gets its examples**: the normal case, the edge cases and the errors agreed in step 2.
- **Living scenarios**: one `.feature` file per capability of the system, not per story, in the project's specs folder. `Feature` (the capability) → `Rule` (a domain rule) → `Scenario` (an example). Change existing scenarios rather than adding duplicates.
- **Scenarios for the change**: the same structure, in a `gherkin` block in the story's ticket. Each merge request lists the scenarios its task makes pass.

```gherkin
Feature: <capability>

  Rule: <domain rule>

    Scenario: <one concrete example>
      Given <context>
      When <action>
      Then <outcome>
```

A bug starts here too: a scenario that reproduces it.

## 4. Validate

Present the scenarios, and the questions still open, and wait for the user's OK. Code is written only for validated scenarios: what we write is what gets built, and nothing else. If something changes, go back to step 2 or 3.

## 5. Hand over to `slicing` and `tdd`

Each scenario becomes the first failing test of the outer loop:

- **Living scenarios**: its step definitions.
- **Scenarios for the change**: an acceptance test in the project's style, through the system's entry points, named after the scenario.

Then split the story into tasks with the `slicing` skill, and follow the `tdd` skill in each task.
