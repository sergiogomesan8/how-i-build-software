---
name: refactoring
description: >-
  Identifies code smells and applies named refactorings and tidyings safely, one small step at a time with the tests green. Use when tidying or refactoring code, in the refactor step of a TDD cycle, when deciding whether to tidy first, in code review, or when the user says refactor, tidy, smell, clean up, simplify, extract, inline, move or rename.
---

# Refactoring and tidying

The vocabulary, the tidy-first decision, the smells table and the rules are in [tidy-first-and-refactoring.md](../../docs/software-design/tidy-first-and-refactoring.md). Read it before proposing a structural change.

## Procedure

1. **Check the safety net.** If the code isn't covered by tests, propose characterization tests first.
2. **Name the smell**: what's wrong, and where.
3. **Name the refactoring or tidying** that fixes it. Mechanics follow [Fowler's catalog](https://refactoring.com/catalog/); adapt them to the language (modules and functions instead of classes and methods, pattern matching instead of polymorphism, and so on).
4. **Say what kind of change it is:**
   - **refactor**: the third step of the current TDD cycle, on the code the cycle touched, in the cycle's commit;
   - **tidying**: on existing code, before or between cycles, in its own commit.
5. **Propose it and wait** for the user's OK.
6. **Apply it one small step at a time**, running the tests after each step. A structural change never changes test expectations: if a test breaks, undo and take a smaller step.

## How to propose it

```
Smell: <name> — <where and why it hurts now>
Change: <refactoring or tidying, by name> (<refactor in this cycle / tidying in its own commit>)
Why now: <what it makes easier>
```
