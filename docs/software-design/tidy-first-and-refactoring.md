# Tidy First and refactoring

How I change the structure of code without changing its behaviour, and how I decide when to do it.

## Two kinds of change

Every change is either a **behaviour change** (the system does something it didn't before) or a **structure change** (the system does the same, but the code is easier to work with). I wear one hat at a time and never mix them in the same step ([Fowler, 2018](#sources)).

Structure changes come in two forms in my way of working:

| | Refactor | Tidying |
|---|---|---|
| **When** | The third step of a TDD cycle: red, green, **refactor** | Before a cycle, between cycles or in the middle of a task |
| **On what** | The code the cycle just touched | Existing code that makes the next change hard |
| **Why** | Leave what we just wrote clean | Make the next change easy, then make the easy change |
| **Commit** | The same as the cycle | Its own, and it never changes behaviour |

## Tidy first, later or never

A tidying is a small structural change to existing code, made to make the next behaviour change easier ([Beck, 2023](#sources)). Before each TDD cycle, and whenever existing code gets in the way, it's a deliberate decision:

| Situation | Decision | Why |
|---|---|---|
| The next change touches this code and it's hard to follow | **Tidy first** | The change becomes easier to write and to review |
| The code resists the change I'm about to make | **Tidy first** | Make the change easy, then make the easy change |
| Names don't say what the code does | **Tidy first** | Confusion compounds with every cycle |
| Duplication just appeared a second time | **Tidy first** | Remove it before a third copy |
| A function no longer fits on one screen | **Tidy first** | Split it before adding more |
| The code works and the next change is elsewhere | **Don't tidy** | The cost is higher than the benefit right now |
| Tidying would turn into a rabbit hole | **Tidy later** | Note it, deliver the behaviour, come back |

When in doubt, don't tidy: only tidy when there's a clear benefit for the next change. If tidying feels endless, time-box it: two or three tidyings, then back to behaviour.

### Common tidyings

From *Tidy First?*: guard clauses, delete dead code, normalize symmetries, new interface with old implementation, reading order, cohesion order, move declaration and initialization together, explaining variables, explaining constants, explicit parameters, chunk statements, extract helper, one pile, explaining comments and delete redundant comments.

## Refactoring by name

When the code smells, name the smell and name the refactoring. A shared vocabulary makes the change easier to propose and to review. The mechanics of each refactoring are in [Fowler's catalog](https://refactoring.com/catalog/).

| Smell | Usual refactorings |
|---|---|
| Long function | Extract Function, Replace Temp with Query, Split Phase |
| Large class or module | Extract Class |
| Long parameter list | Introduce Parameter Object, Preserve Whole Object, Replace Parameter with Query |
| Data clumps | Extract Class, Introduce Parameter Object |
| Primitive obsession | Replace Primitive with Object |
| Repeated switches on type | Replace Conditional with Polymorphism |
| Divergent change: one module, many reasons to change | Extract Class, split by concern |
| Shotgun surgery: one change, many modules | Move Function, Inline Function |
| Feature envy | Move Function |
| Speculative generality | Collapse Hierarchy, Inline Function, remove dead code |
| Duplicated code | Extract Function, Slide Statements, Pull Up Method |
| Message chains | Hide Delegate |
| Middle man | Remove Middle Man |
| Comments that explain what the code does | Extract Function, Rename |
| Nested conditionals | Replace Nested Conditional with Guard Clauses, Decompose Conditional |

### Deciding where to start

1. **Is it hard to understand?** Rename, Extract Function, Extract Variable.
2. **Is there duplication?** Extract Function, Extract Class, Pull Up Method.
3. **Does the code resist the change I'm about to make?** Move Function, Split Phase, Replace Conditional with Polymorphism.
4. **Does one function or module do too much?** Extract Function, Extract Class.
5. **Is the coupling too tight?** Move Function, Hide Delegate, Replace Subclass with Delegate.

## Rules

- **Tests are the safety net.** No structural change without tests that cover the code. If there are none, write characterization tests first: tests that pin down what the code does today, even if it's wrong.
- **One change at a time**, running the tests after each one. If a test breaks, it wasn't a structural change: undo it and take a smaller step.
- **Structural changes never change test expectations.**
- **Rule of three.** The first time, just do it. The second time, notice the duplication. The third time, refactor.
- **Campsite rule.** Leave the code a little better than I found it, as a tidying, in its own commit.

## Sources

- Kent Beck, *Tidy First? A Personal Exercise in Empirical Software Design* (O'Reilly, 2023).
- Martin Fowler, *Refactoring: Improving the Design of Existing Code*, 2nd edition (Addison-Wesley, 2018), and its [online catalog](https://refactoring.com/catalog/).
