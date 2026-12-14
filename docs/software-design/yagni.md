# YAGNI

*You aren't gonna need it.* I build only what the current story needs, never for a need that's only imagined, whoever proposes it, an AI agent included.

## The four costs of building ahead

Building something before it's needed has four costs ([Fowler, 2015](#sources)):

| Cost | What it is |
|---|---|
| **Building it** | The effort to analyse, write and test it. |
| **Delay** | What's needed now waits while it gets built. |
| **Carrying it** | Its complexity slows down every other change, whether it's used or not. |
| **Repairing it** | When the guess was wrong, which is common, it has to be redone or removed. |

Even a right guess pays the delay and the carrying.

## What it limits, and what it doesn't

- **It limits what gets added**: code, infrastructure, settings, docs, tickets.
- **It never limits tests or refactoring.** They're what keep the code easy to change.
- **It only works because change stays cheap.** Tests, refactoring and continuous integration are what make building it later affordable. Without them, waiting gets expensive.

## How I apply it

- **Imagine the change.** Before building something ahead, I picture what adding it would take once the need is real. It's usually not much more than now, and by then I know what's actually needed.
- **Distrust memory.** The few times waiting turned out expensive are the ones I remember, so they feel more common than they are.

## How it fits with the rest

- **In code, it's my principle of minimization** ([design principles](principles.md#readability-legibilidad)): if it can't be justified now, it goes.
- **In planning, stories and tasks cover only what's needed now** ([vertical slicing](../planning/vertical-slicing.md)).

## Sources

- Martin Fowler, [*Yagni*](https://martinfowler.com/bliki/Yagni.html) (martinfowler.com, 2015).
