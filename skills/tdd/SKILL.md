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
- **Show before writing.** Every test appears in the chat before it's written, drawing first and code after. Every production change appears in a few lines before it's written, and the user reads it in the app or their editor once it passes.
- **Run the tests after every change**, behaviour or structure, plus any other fast check the project has (linter, type checker), so a mistake shows up as early as possible.
- **One commit per cycle** (red, green and refactor together). **One commit per tidying**, and a tidying never changes behaviour or test expectations.
- **Nothing is committed without the user's OK.** Propose the commit as soon as a cycle or a tidying is green and reviewed; don't pile up uncommitted work.

## Pace

By default, **stop at each of these steps** and wait until the user says it's understood:

1. **Test:** what we're going to test, before writing it.
2. **Red:** it fails, and why.
3. **Green:** it works. The user stops here to read and judge the code.
4. **Refactor:** only if something needs tidying.

The commit always comes last, and always with a question. End each stop with one question, title it in plain words and write it in the user's language.

The user can widen the pace, for example "do the whole cycle", but only for the current task: the next one starts again from this default, even if a memory from an earlier session says otherwise.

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

**Test.** Start from the validated scenario and agree which tests the code needs. Draw each one, then show its code:

````markdown
### <the behaviour, in one plain sentence>

```text
📍 STARTING POINT     <what exists before, with its real values,
      │                and whatever helps to understand it>
      ▼
🛠️ WHAT WE DO         <one action>
      │
      ▼
🎯 WHAT WE EXPECT     <the exact result, and why>

💥 WITHOUT THIS TEST  <the mistake nobody would notice>
```

<the test's code>
````

- When several tests are almost the same, show one whole, and of the others only what changes and what each is for.
- Say which tests you'd leave out and why. If the scenario already covers everything, say so instead of inventing more.
- If it isn't obvious where a new rule belongs, ask here.

**Red.** Write the agreed tests, run them and confirm they fail for the right reason. Then show the failure with its real values, and the minimal code that would fix it, explaining any syntax that's new to the user:

````markdown
```text
🎯 WE EXPECTED        <result>
❌ WE GOT             <result>

🔍 WHY                <the cause, in plain words>
```

**What would fix it:** <one sentence>

<the code, in a few lines>
````

**Green.** Write that code and run all the tests. Open the changes for the user and keep the message short, because they're here to read the code:

```markdown
**What I did:** <…>
**Why:** <…>
**How:** <…>

**Where to look:** <the file, and what deserves attention in it>
**Tests:** <how many pass and fail>

**Does anything need tidying?** <your opinion, with its reason>
**Commit, if you're happy with it:** <type>: <description>
```

**Never paste the diff in the chat**: it spends tokens on something the user can already see. If the app has a panel for changes, open it yourself before writing the message, on the uncommitted changes and at the file that matters most; never ask the user to open it. Close it as soon as they say the change is fine, unless they already had it open. Only if it can't be opened, say so in one line and name the changed files.

Add a line only for something the user must know, such as a test that fails or a part left broken on purpose. If they ask for a change, make it, run the tests and show this step again.

**Refactor.** Only if you or the user see something to tidy. Clean only the code this cycle touched, without changing behaviour: names, duplication, small extractions. Say what bothers, what you'd do and what doesn't change, name the refactoring (see the smells table in the tidying doc), and wait for the OK. Run the tests and open the changes, as in Green.

**Back to the outer loop.** After the commit, say whether the scenario passes or what it still needs, and what the next cycle is.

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
