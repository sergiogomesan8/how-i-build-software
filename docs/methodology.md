# Methodology

How I build software with an AI coding agent: an iterative, progressive way of working based on Extreme Programming (XP).

## 1. Why XP

Before working with agents I followed a phased process: understand the domain, design the architecture, design the details, implement, test, refactor, document. Each phase finished before the next began. It looked orderly, but feedback came late: a wrong design decision only showed up when the code and the tests met it, and by then it was expensive to undo.

XP turns that around. Instead of one long pass, many short loops, each one ending in working, tested software. Design doesn't disappear; it happens a little at a time, guided by tests and refactoring.

With an agent this matters even more. An agent writes code much faster than I can review it, and it fills every gap in what I asked for with its own guesses. Short loops are what keep both of us honest: the smaller the step, the sooner a wrong guess is caught and the less it costs.

### The values

XP rests on five values ([Beck and Andres, 2004](#sources)). This is what each one means when one of the pair is an agent:

| Value | With an agent |
|---|---|
| **Communication** | Everything the agent needs lives where it can read it: the ticket, the specs, the docs. What isn't written, it guesses. |
| **Simplicity** | The simplest thing that works for the current story. Agents tend to over-build; simplicity is something I ask for explicitly. |
| **Feedback** | Tests, linters and my review, as early and as often as possible. Fast feedback is what lets me trust fast code. |
| **Courage** | Throwing away code that works but is wrong, and saying no to a design I don't understand, even when it was cheap to produce. |
| **Respect** | For whoever reads the code next, human or agent: code for people, and documentation that stays true. |

## 2. XP practices with an agent

The primary practices from the second edition of *Extreme Programming Explained*, plus real customer involvement (one of its corollary practices, the *on-site customer* of the first edition), and how I apply each one:

| Practice | How I apply it |
|---|---|
| **Real customer involvement** (on-site customer) | I am the customer: I bring the needs, answer the open questions and validate the scenarios. In a team, the customer is whoever owns the need, and I bring their answers. |
| **Pair programming** | The agent drives and I navigate. It writes; I decide, question and review. Before asking for review it explains the concepts behind the change, so I understand what lands, not just approve it. |
| **Stories** | Small, vertical stories, each in its ticket: why now, context, out of scope, open questions. Half a page at most. |
| **Weekly cycle** (planning) | Each session starts from the work in progress: what was left, what's next, what's blocked. Then I pick the next story. |
| **Quarterly cycle** | Themes and roadmap live outside the code, and are revisited in retrospectives. |
| **Slack** | Time-boxed spikes when information is missing, and room for tidying. Not every session has to ship a story. |
| **Ten-minute build** | A fast test suite. It's the sensor the agent runs after every change, so it has to be quick enough to run all the time. |
| **Continuous integration** | Short-lived branches and small merge requests, merged often. CI runs the same sensors again after integrating. |
| **Test-first programming** | No production code without a failing test first. See [the double loop](#4-how-a-change-moves). |
| **Incremental design** | Design emerges a little every day, as each story needs it: refactoring inside each TDD cycle, and tidying before or between cycles when the code resists the next change. See [Tidy First and refactoring](software-design/tidy-first-and-refactoring.md). |
| **Energized work** (sustainable pace) | My review is the bottleneck, not the agent's speed. Small batches keep my review sharp; when I'm tired, we stop. |
| **Informative workspace** | The board shows what's in progress, and a session-start hook reminds the agent of it. |
| **Sit together / whole team** | The agent and I share the same context: the repo, the ticket and the conversation. Context that lives only in my head is context the agent doesn't have. |

And two more I treat as rules:

- **Root-cause analysis** (a corollary practice). A bug starts with a test that reproduces it.
- **Coding standards** (a practice of the first edition). The project's conventions apply to the agent as much as to anyone on the team.

## 3. Roles

| | Me | The agent |
|---|---|---|
| **Decides** | Every technical decision, even a small one | Nothing silently: it presents the realistic options, their trade-offs and a recommendation |
| **Writes** | As much as I choose for this project | The rest: stories, scenarios, tests, code, merge requests |
| **Reviews** | Every commit, push and merge request, before it lands | Its own work against the tests and the specs before showing it |
| **Answers for** | Everything that lands | — |

**Autonomy is earned.** How much the agent writes depends on how much I trust its work in that project. It starts low and grows with each change I review and understand. It never assumes more than it was given.

Autonomy also sets the pace. By default the agent stops after every step of a TDD cycle (the test, the code that makes it pass, the refactor) so I can give feedback in the middle of the loop. As trust grows, I can let it chain steps, for example until the test is green.

## 4. How a change moves

```
story → clarify → scenarios → double loop → merge request → review → retrospective
```

1. **Story**, in the ticket: why now, context, out of scope.
2. **Clarify.** Before any scenario, the agent asks the open questions: ambiguities, edge cases, things the story doesn't say. My answers go into the story.
3. **Scenarios.** The agent adds or changes the acceptance scenarios; I validate them before any code.
4. **Double loop.** A failing scenario (outer loop) drives TDD cycles (inner loop): red, green, refactor. After each cycle we go back to the scenario, until it passes.
   - **Before each cycle**, a deliberate question: does the code resist this change? If it does, tidy first.
   - **Each cycle is one commit**: red, green and refactor together, so every commit passes the tests.
   - **Each tidying is its own commit**, outside the cycle, and never changes behaviour.
5. **Merge request.** One story, one branch, one small merge request.
6. **Review and merge.** I review and merge. Nothing is committed, pushed or opened without my explicit OK.
7. **Retrospective**, every few merge requests: what works, what to change.

Two rules hold the loop together:

- **No production code without a failing test first.**
- **No behaviour change without changing a scenario first.** Refactors and tidyings don't change scenarios.

### Refactor and tidying

Both change structure without changing behaviour. The difference is where they happen:

| | Refactor | Tidying |
|---|---|---|
| **When** | The third step of a TDD cycle | Before a cycle, between cycles or in the middle of a task |
| **On what** | The code the cycle just touched | Existing code that makes the next change hard |
| **Why** | Leave what we just wrote clean | Make the next change easy, then make the easy change |
| **Commit** | The same as the cycle | Its own |

The details, and how to decide whether to tidy first, later or not at all, are in [Tidy First and refactoring](software-design/tidy-first-and-refactoring.md).

## 5. Specs: light, spec-anchored SDD

Spec-driven development (SDD) means agreeing in writing on what to build before building it. With an agent, the spec is also its main guide: whatever the spec doesn't say, the agent fills in its own way.

Birgitta Böckeler sorts SDD into three levels by how long the spec lives ([Böckeler, 2025](#sources)):

| Level | The spec… | Why not, for me |
|---|---|---|
| **Spec-first** | is written for one change and discarded | Nothing keeps code and spec together over time |
| **Spec-anchored** | is kept and evolves with the feature | **This is the one I use** |
| **Spec-as-source** | is the only thing edited; code is generated | Rigid, and non-deterministic at the same time |

I keep it **light**: no extra tools and no extra documents, just two kinds of document with different lifetimes:

| Document | Lives in | Lifetime |
|---|---|---|
| **The story**: the why of a change | The ticket | Dies when the change is merged |
| **The scenarios**: the behaviour of a feature | The repo, as executable acceptance tests | As long as the feature exists |

Because the scenarios run, a scenario that stops being true fails. A spec that can't go stale without anyone noticing is what makes it safe to keep.

## 6. Iterative and progressive

"Progressive" means two things.

### The work advances in thin slices

- **Vertical slices.** Each story crosses every layer and works on its own. Never all the domain, then all the database, then all the API.
- **Walking skeleton.** The first story of anything new is the thinnest version that works end to end ([Cockburn](#sources)).
- **Last responsible moment.** Decide only what the current story needs ([Poppendieck and Poppendieck, 2003](#sources)).
- **Two-way and one-way doors.** A decision that's easy to undo: take the recommended option, note when to revisit it, move on. A decision that's hard to undo, or missing information: spike first.
- **Spikes.** A short, time-boxed experiment on a throwaway branch. The learning stays; the code doesn't.
- **Small merge requests.** Above roughly 200 changed lines, 10 files or 3 new scenarios, stop and ask whether it can be split. Documentation, lockfiles and generated files don't count.

### Trust and the method itself grow

- **Trust in the agent** grows with each change I review and understand, and with it the agent's autonomy.
- **The methodology** is reviewed in retrospectives and changes through a merge request, like any code. This document is part of it.

## 7. Guides and sensors

To trust an agent's work with less supervision, it needs a harness: what guides it before it acts, and what checks its work after ([Böckeler, 2026](#sources)).

| | Before the agent acts (**guides**) | After it acts (**sensors**) |
|---|---|---|
| **What** | Instructions, skills, specs, the story | Tests, linters, type checks, review |
| **Deterministic** | — | Tests, linters, static analysis: cheap and fast, so they run on every change |
| **Inferential** | — | An AI reviewer: catches problems of meaning no rule covers, but slower, costlier and non-deterministic, so it runs at chosen moments |

**Keep quality left:** the earlier a problem is reported, the cheaper it is to fix. Fast sensors run while the agent works, the rest in CI. A sensor is most useful when its message tells the agent how to fix the problem, not just that there is one.

## 8. The agent's context

An agent's context window is finite, and it follows each instruction less reliably as the context grows.

- **Progressive disclosure.** The instructions file (`AGENTS.md`) is short and works as a map: what applies in every session, and where to find the rest. Docs are read when the task needs them, procedures are skills, and file-specific rules load only with those files.
- **Only what stays true lives in the repo.** Specs, code, tests, living docs and decision records. No exploration notes, plans, designs or task lists: they go stale and mislead the agent. They live in the conversation, the ticket and the merge request.
- **Decision records.** A decision that lasts is written down with its context, the options considered and its consequences. Records are never rewritten; a new one amends or supersedes them.

## 9. Conventions

- **The project's conventions win.** Commit format, branch names, merge request template, test style, ticket system: I adapt to what the project already uses, as long as it makes sense.
- **If I think a convention should change, I propose it** to the team, with the reason. I don't change it on my own.
- **My defaults**, for projects that don't have their own: [Conventional Commits](https://www.conventionalcommits.org) for commits and merge request titles (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`…), branches named `<type>/<ticket>-<short-description>`, and squash merge so each story lands as one commit.

## Sources

- Kent Beck and Cynthia Andres, *Extreme Programming Explained: Embrace Change*, 2nd edition (Addison-Wesley, 2004).
- Birgitta Böckeler, [*Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl*](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) (martinfowler.com, 2025).
- Birgitta Böckeler, [*Harness engineering for coding agent users*](https://martinfowler.com/articles/harness-engineering.html) (martinfowler.com, 2026).
- Alistair Cockburn, *walking skeleton*, in *Crystal Clear* (Addison-Wesley, 2004).
- Mary and Tom Poppendieck, *Lean Software Development: An Agile Toolkit* (Addison-Wesley, 2003).
