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

## When to tidy: first, after, later or never

A tidying is a small structural change to existing code, made to make the next behaviour change easier ([Beck, 2023](#sources)). Before each TDD cycle, and whenever existing code gets in the way, when to tidy is a deliberate decision:

| When | I choose it when |
|---|---|
| **First** | The change will be easier after tidying, or tidying helps me understand the code. |
| **After** | I'll change the same area again soon, and tidying now is cheaper than later. |
| **Later** | There's no time now: I note it and come back in a quiet moment. It also teaches me how the code works, and it simply feels good. |
| **Never** | Only for code that will never change again, which is rare. |

**The clear case:** if cost(tidying) + cost(change after tidying) < cost(change without tidying), I tidy first. Otherwise it's a judgment call, helped by [four questions](#four-questions-before-tidying).

In practice:

| Situation | Decision | Why |
|---|---|---|
| The next change touches this code and it's hard to follow | **Tidy first** | The change becomes easier to write and to review |
| The code resists the change I'm about to make | **Tidy first** | Make the change easy, then make the easy change |
| Names don't say what the code does | **Tidy first** | Confusion compounds with every cycle |
| Duplication just appeared a second time | **Tidy first** | Remove it before a third copy |
| A function no longer fits on one screen | **Tidy first** | Split it before adding more |
| The code works and the next change is elsewhere | **Don't tidy** | The cost is higher than the benefit right now |
| Tidying would turn into a rabbit hole | **Tidy later** | Note it, deliver the behaviour, come back |

When in doubt, don't tidy: only tidy when there's a clear benefit for the next change.

### The tidyings

The fifteen from *Tidy First?*, each a few minutes of work:

| Tidying | What it does |
|---|---|
| **Guard clauses** | Checks the conditions that stop the work first, each with an early return, and leaves the main logic unnested. |
| **Dead code** | Deletes code that never runs, a little at a time; version control keeps it. |
| **Normalize symmetries** | When the same thing is done in different ways, picks one way and converts the rest, one kind of variation at a time. |
| **New interface, old implementation** | Writes the interface I wish I could call, delegating to the old one, and calls the new one. |
| **Reading order** | Reorders a file so the reader meets things in the order that helps to understand them. |
| **Cohesion order** | Puts elements that change together side by side: coupled functions next to each other, coupled files in the same directory. |
| **Move declaration and initialization together** | Declares and initializes each variable in one place, right before its first use. |
| **Explaining variables** | Extracts part of a complex expression into a variable named after its intent. |
| **Explaining constants** | Replaces a literal with a named constant that says what it means. |
| **Explicit parameters** | Passes each parameter a function really needs, instead of a map or an object with everything. |
| **Chunk statements** | Separates with a blank line the parts of a function that do different things. |
| **Extract helper** | Moves a block with a clear purpose into its own function. It also wraps calls that must always happen in a given order. |
| **One pile** | When code is split so much that it's hard to follow, inlines it into one pile and tidies again from there. |
| **Explaining comments** | Writes down what the code can't say, such as a coupling I just discovered. |
| **Delete redundant comments** | Deletes comments that say exactly what the code says. |

## How I tidy

- **Small batches.** The more tidyings in one batch, the higher three costs: collisions with other people's changes, interactions between tidyings that end up changing behaviour, and speculation about needs that aren't the next change. A batch covers only what the next change needs.
- **Rhythm.** More than an hour of tidying without a behaviour change is a warning sign: I've probably lost sight of the minimum the change needs. If it feels endless, I time-box it: two or three tidyings, then back to behaviour. Changes cluster in a few places, so over time most of them land in code that's already tidy.
- **No bingeing.** Tidying is addictive: I'm its only audience, so I'm always pleased with it, and one tidying leads to the next. I tidy first only what the next behaviour change needs, and leave the rest for later, when it doesn't delay a change someone is waiting for.

## Coupling and cohesion

Why tidying pays off ([Beck, 2023](#sources)):

- **Coupling.** Two elements are coupled with respect to a change when changing one forces changing the other. It only matters for changes that are likely to happen.
- **The cost of software is roughly its coupling.** Software costs about what changing it costs, mostly in a few big changes, and those come from coupling (Constantine's equivalence). Decoupling has a cost too, and decoupling for one kind of change often couples for another, so I choose which cost to pay.
- **Cohesion.** Elements coupled to each other belong in the same container, and the rest go elsewhere. Cohesion order and extract helper are this move at a small scale.

### Four questions before tidying

The answer changes every time, but the forces are the same:

| Force | Question |
|---|---|
| **Cost** | Will costs be smaller, later or less likely? |
| **Revenue** | Will revenue be bigger, sooner or more likely? |
| **Coupling** | Will fewer elements have to change? |
| **Cohesion** | Will the elements that change sit in a smaller, more concentrated scope? |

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
