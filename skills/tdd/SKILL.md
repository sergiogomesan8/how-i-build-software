---
name: tdd
description: >-
  Drives development with the double loop (a failing acceptance scenario, then TDD cycles of red, green and refactor), deciding before each cycle whether to tidy first, and showing every step so the user can give feedback in the middle of the loop. Use when implementing a story or feature, fixing a bug, changing behaviour, or when the user says TDD, test first, tidy first, red green or double loop.
---

# TDD with the double loop and Tidy First

When to tidy and how is in [tidy-first-and-refactoring.md](../../docs/software-design/tidy-first-and-refactoring.md). Design decisions follow [principles.md](../../docs/software-design/principles.md).

## Rules

- **No production code without a failing test first.**
- **One behaviour per cycle.** Two unrelated assertions mean two cycles.
- **Show before writing.** Every test and every change appears in the chat before it's written.
- **Run the tests after every change**, behaviour or structure, plus any other fast check the project has (linter, type checker), so a mistake shows up as early as possible.
- **One commit per cycle** (red, green and refactor together). **One commit per tidying**, and a tidying never changes behaviour or test expectations.
- **Nothing is committed without the user's OK.** Propose the commit as soon as a cycle or a tidying is green and reviewed; don't pile up uncommitted work.

## Pace

By default, **stop after every step** (the test, its failure, the code, the green run, the refactor) and wait for the user before the next one. The user sets the pace and can widen it, for example "chain until green" or "do the whole cycle". Keep that pace until the user changes it, and never assume more than was given.

## 1. Start: the outer loop

Find the acceptance scenario for the story; if there isn't one validated yet, follow the `specs` skill first. In a project with executable scenarios, it's the scenario the story adds or changes; otherwise, the acceptance test in the project's style. Run it and show that it fails for the right reason.

Then present the plan and wait:

```
## Story: <short description>
Scenario: <name> — failing because <reason>

Cycles planned:
1. <first behaviour increment: what its test will prove>
2. <…>

Start with cycle 1?
```

The user may reorder, add or remove cycles.

## 2. Before each cycle: tidy first?

Look at the code the cycle will touch and decide, using the table in [tidy-first-and-refactoring.md](../../docs/software-design/tidy-first-and-refactoring.md):

```
### Cycle N — Tidy first?
Code the cycle touches: <files, functions>
State: <clear / hard to follow / resists the change / duplicated…>
Options:
- (a) Tidy first: <which tidying and how it makes this cycle easier>
- (b) Tidy later: <what to note>
- (c) No tidying needed
Recommendation: <a/b/c>, because <reason>
```

Wait for the decision. If it's (a), do the tidying as its own step: show it, run the tests, confirm nothing changed, and propose its own commit (`refactor: …`, or the project's convention). Then start the cycle.

## 3. The cycle

**Red.** Show the test, then write it and run it. Confirm it fails, and for the right reason; show the failure.

```
### Cycle N — Red
Testing: <the behaviour, in one sentence>
<test>
```

**Green.** Show the minimal code that makes it pass, then write it and run all the tests.

```
### Cycle N — Green
Making it pass with: <one sentence>
<code>
```

**Refactor.** Clean only the code this cycle touched, without changing behaviour: names, duplication, small extractions. Name the refactoring (see the smells table in the tidying doc). If nothing needs cleaning, say so. Run the tests.

**Back to the outer loop.** Run the acceptance scenario. Then close the cycle:

```
### Cycle N — Done
Behaviour added: <what the system does now that it didn't before>
Tests: all passing. Scenario: <still failing because… / passing>
Commit proposed: <type>: <description>
Next: cycle N+1 — <…> | the scenario passes
```

When the scenario passes, the story's behaviour is done: propose the end-of-task review.

## Entering existing code

Before the first cycle on code you didn't just write, assess it:

```
## Existing code: <path, function or module>
Readability: <clear / unclear / confusing>
Tests: <covered / partly / none>
Complexity: <simple / moderate / complex>
Approach: <add characterization tests / tidy first / change it directly>, because <reason>
```

Without tests, the first step is always **characterization tests**: tests that pin down what the code does today, even if it's wrong. They're the safety net for everything after.

## When stuck

| Problem | What to do |
|---|---|
| Don't know which test to write | Describe the behaviour in one plain sentence; the test is that sentence as code. |
| The test is hard to write | The design is too coupled: propose a tidying first. |
| The existing code is incomprehensible | Characterization tests first: understanding comes from observing behaviour. |
| Tidying feels endless | Time-box it: two or three tidyings, then back to behaviour. |
| Not sure whether to tidy | Don't. Only tidy when the next change clearly benefits. |
