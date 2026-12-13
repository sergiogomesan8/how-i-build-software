# Vertical slicing and YAGNI

How I split work so that each piece delivers something the user can check, and how I keep out whatever nobody needs yet.

## Feature, story and task

| Level | What it is | As a ticket |
|---|---|---|
| **Feature** | Something big the product should offer. | A ticket |
| **Story** | A vertical slice of a feature: behaviour the user can use and check, working end to end. | A child ticket of its feature |
| **Task** | One change in one component: what one merge request does. | A sub-ticket of its story |

Where the tickets live is up to each project.

### An example

The feature *categorize expenses* gives, among others, the story *tag an expense with a category*. Its tasks:

1. The category field in the database.
2. The tagging endpoint.
3. The tagging screen.

No task is useful to the user on its own. The story is, once all three are merged.

## How I split

- **Stories are vertical.** Each one crosses every layer it needs and works end to end on its own. Never a story per layer.
- **The most valuable first.** A minimal version of several stories beats a complete version of one: feedback comes sooner, on more of the product. Stories worth little are dropped, not built.
- **Keep splitting.** Once a story is written, check whether it splits into smaller stories that still work end to end. A big story usually hides smaller ones, some worth much more than others.
- **Plan with features and stories, never with tasks.** Technical pieces hide what works and what's worth most. A story is split into tasks only once it's defined, as in Beck's Weekly Cycle: pick the stories first, then break them into tasks ([Beck, 2004](#sources)).
- **Tasks may follow layers or components**: database, backend, frontend, mobile, infrastructure, design. What has to work end to end is the story, not each task.
- **Tasks that come up along the way** are added to their story.

## Branches and merge requests

- **One task, one branch, one merge request.**
- **Every story has at least one task**, so a merge request never closes a story.
- **A story is closed** when all its tasks are merged and its acceptance tests pass.
- **A task without a story** is the exception, for work that isn't product behaviour.

## Acceptance tests

- A story has as many acceptance tests as it needs, in each component it touches.
- **Many scenarios in one story are a sign that it still splits.**
- Jeffries suggests splitting until each slice has a single acceptance test ([Jeffries, 2015](#sources)). I don't take it as a rule: a story that works end to end often needs tests in more than one component, and slices that thin turn into many near-empty tickets.

## YAGNI

*You aren't gonna need it.* I build only what the current story needs, never for a need that's only imagined, whoever proposes it, an AI agent included.

Building something before it's needed has four costs ([Fowler, 2015](#sources)):

| Cost | What it is |
|---|---|
| **Building it** | The effort to analyse, write and test it. |
| **Delay** | What's needed now waits while it gets built. |
| **Carrying it** | Its complexity slows down every other change, whether it's used or not. |
| **Repairing it** | When the guess was wrong, which is common, it has to be redone or removed. |

Even a right guess pays the delay and the carrying.

- **It limits what gets added**: code, infrastructure, settings, docs, tickets. Never tests or refactoring.
- **It only works because change stays cheap.** Tests, refactoring and continuous integration are what make building it later affordable. Without them, waiting gets expensive.
- **In code, it's my principle of minimization** ([design principles](../software-design/principles.md#readability-legibilidad)): if it can't be justified now, it goes.

## Sources

- Kent Beck with Cynthia Andres, *Extreme Programming Explained: Embrace Change*, 2nd edition (Addison-Wesley, 2004): the *Stories* and *Weekly Cycle* practices.
- Ron Jeffries, *The Nature of Software Development* (Pragmatic Bookshelf, 2015), and [*Slicing, Estimation, Trimming*](https://www.ronjeffries.com/articles/015-jul/slicing/) (2015).
- Martin Fowler, [*Yagni*](https://martinfowler.com/bliki/Yagni.html) (martinfowler.com, 2015).
