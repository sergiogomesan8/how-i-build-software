# Specs that don't rot

An agent fills every gap in what I ask for with its own guesses, so before building anything we agree in writing on how the system must behave: the spec.

But a written spec that nothing checks rots. The code changes, the document doesn't, and from then on it lies. A person may notice; an agent reads the lie as truth and builds on it. So the question isn't only *what* to write down, but how to make sure it stays true.

## Why not a spec per change

Writing a spec for each change, and keeping it in the repo (proposals, designs, task lists), fills the repo with documents that stop being true the moment the change lands. Throwing them away after the change keeps nothing at all.

Neither works for me. What I keep has to stay true, and something has to prove it.

## What I do: executable scenarios

Two kinds of document, with different lifetimes:

| Document | What it says | Lives in | Lifetime |
|---|---|---|---|
| **The story** | Why this change, now: why, context, out of scope, open questions and their answers. Half a page at most. | The ticket | Dies when the story is closed |
| **The scenarios** | How the system behaves, in the language of the domain | The repo, as executable acceptance tests | As long as the behaviour exists |

The scenarios are the spec, and they run:

- **Written in Gherkin**, in `.feature` files under `specs/`: one file per capability of the system, never one per story. `Feature` (the capability) → `Rule` (a domain rule) → `Scenario` (a concrete example).
- **Run as acceptance tests** with Cucumber, or an equivalent Gherkin tool where the language has no official Cucumber. They check behaviour from the outside, through the system's entry points, not its internals.
- **Validated before any code.** The agent proposes them, I review them, and only then does the double loop start.

Because they run, they can't drift away from the code without someone noticing: if the system stops doing what a scenario says, the scenario fails. That's what makes them safe to keep, and what makes them documentation the agent can trust.

## When the project doesn't run Gherkin

Not every project has Cucumber or anything like it, and adding it is a team decision, not mine. There I still write the scenarios before any code, but **for the change, not for the repo**:

- They live in the **story's ticket**, next to the story, and die with it. A story can take several merge requests, so each one lists the scenarios its task makes pass.
- Each one becomes an **acceptance test in the project's style**, through the system's entry points, named after the scenario. That test is what stays.

No scenario file is committed, so nothing is left in the repo to rot. What stays true is the test, and it proves itself every time it runs.

## Rules

- **No behaviour change without changing a scenario first.** A new behaviour starts with a new scenario; a bug starts with a scenario that reproduces it.
- **Refactors don't change scenarios.** If a structural change breaks one, it wasn't structural.
- **Only what stays true lives in the repo.** Scenarios, code, tests and decision records. Exploration notes, plans and designs for a change live in the conversation, the ticket and the merge request.

## Where it needs care

Cucumber proves that the scenarios match the behaviour. It doesn't prove that they're good:

- **A step that checks nothing still passes.** Steps must assert what the scenario claims; review them like any other code.
- **A step with no implementation must fail**, not be skipped: run Cucumber in strict mode.
- **Behaviour without a scenario isn't covered.** The rule of changing a scenario first is what keeps the spec complete, so it's checked in every review.

## Sources

The terms *spec-first* and *spec-anchored* come from Birgitta Böckeler, [*Understanding Spec-Driven-Development*](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) (martinfowler.com, 2025). What I keep is spec-anchored, with the spec made executable.
