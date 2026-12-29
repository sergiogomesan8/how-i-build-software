# Vertical slicing

How I split work so that each piece delivers something the user can check, the most valuable first.

## Feature, story and task

| Level | What it is | As a ticket |
|---|---|---|
| **Feature** | Something big the product should offer. | A ticket |
| **Story** | A vertical slice of a feature: behaviour the user can use and check, working end to end. | A child ticket of its feature |
| **Task** | One change in one component, in one or more merge requests. | A sub-ticket of its story |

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
- **Nothing ahead of need.** Stories and tasks cover what's needed now, never an imagined need ([YAGNI](../software-design/yagni.md)).

## Branches and merge requests

- **A task has one or more merge requests**, each with its own branch. One is enough when the change is small; many small ones beat a very large one, because each is easier to understand and to revert.
- **Split by what the change does to the code, not by its number of lines.** Each merge request brings one behaviour or one meaningful change. A piece that says nothing on its own goes with the change it belongs to. When in doubt, split.
- **Each one leaves the main branch with its tests passing.** An acceptance test lands with the merge request that makes it pass.
- **The last one closes the task**; the ones before it only mention it.
- **Every story has at least one task**, so a merge request never closes a story.
- **A story is closed** when all its tasks are merged and its acceptance tests pass.
- **A task without a story** is the exception, for work that isn't product behaviour.

## Acceptance tests

- A story has as many acceptance tests as it needs, in each component it touches.
- **Many scenarios in one story are a sign that it still splits.**
- Jeffries suggests splitting until each slice has a single acceptance test ([Jeffries, 2015](#sources)). I don't take it as a rule: a story that works end to end often needs tests in more than one component, and slices that thin turn into many near-empty tickets.

## Sources

- Kent Beck with Cynthia Andres, *Extreme Programming Explained: Embrace Change*, 2nd edition (Addison-Wesley, 2004): the *Stories* and *Weekly Cycle* practices.
- Ron Jeffries, *The Nature of Software Development* (Pragmatic Bookshelf, 2015), and [*Slicing, Estimation, Trimming*](https://www.ronjeffries.com/articles/015-jul/slicing/) (2015).
