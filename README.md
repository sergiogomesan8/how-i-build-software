# How I build software

How I develop software, and how I work with AI coding agents, in any project: my principles, my practices, and a Claude Code plugin that applies them.

Nothing here belongs to a specific project. Each project keeps its own conventions, and they win over these whenever they make sense.

## Docs

| Doc | What it covers |
|---|---|
| [Specs that don't rot](docs/ai-assisted-development/spec-driven-development.md) | Why I don't keep a spec per change, how executable scenarios keep the spec true, and what I do when a project doesn't run them. |
| [Vertical slicing](docs/planning/vertical-slicing.md) | How I split a feature into stories and a story into tasks, what goes first, and when a task takes several merge requests. |
| [Software design principles](docs/software-design/principles.md) | My principles (readability, modularity, abstraction, encapsulation, hierarchy, testability), where they come from, how Beck's rules of simple design map onto them, and where SOLID falls short of them. |
| [YAGNI](docs/software-design/yagni.md) | Why I build nothing ahead of need, the four costs of doing it, and why it only works when change stays cheap. |
| [Tidy First and refactoring](docs/software-design/tidy-first-and-refactoring.md) | Refactor versus tidying, each tidying, when and how to tidy, coupling and cohesion, and smells with their refactorings. |

## The plugin: `no-yolo`

It loads the working rules at the start of every session, and adds skills for the procedures that repeat in my day-to-day:

| Skill | What it does |
|---|---|
| `slicing` | Splits a feature into vertical stories, the most valuable first, and a defined story into tasks, each with one or more small merge requests. Leaves out whatever the current story doesn't need. |
| `specs` | Before any code: the story, the open questions and the acceptance scenarios, validated. Kept in the repo when the project runs Gherkin; only in the story's ticket when it doesn't. |
| `tdd` | Drives the double loop: a failing scenario, then TDD cycles, deciding before each one whether to tidy first, and stopping after each step for feedback. |
| `design-principles` | Applies my design principles when writing, reviewing or discussing code. |
| `refactoring` | Names smells and applies refactorings and tidyings one small, safe step at a time. |
| `commit` | Runs the project's checks, shows the change, proposes the message and asks before committing or pushing. |
| `merge-request` | Checks the branch is ready, looks for stale docs, proposes where to split, writes the title and description, and asks before pushing and opening it. |

The skills read the docs above, so there's a single source for each idea.

Install it once per machine, in Claude Code:

```
/plugin marketplace add sergiogomesan8/how-i-build-software
/plugin install no-yolo@how-i-build-software
```

Update it with `/plugin marketplace update how-i-build-software`, or turn on auto-update for this marketplace in `/plugin`.

## How this repo grows

- Only what defines how I work comes in: ideas I hold as my own and apply day to day. What I'm still studying stays in my notes until then.
- An idea comes in once I have applied it in a real project and it held up. Each doc links its sources.
- A skill comes in once a procedure has repeated in my day-to-day.
- Changes go through a pull request, like in any other project.

## License

[MIT](LICENSE).
