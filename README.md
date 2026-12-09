# How I build software

How I develop software with AI coding agents, in any project: the principles I follow, and a Claude Code plugin that applies them.

Nothing here belongs to a specific project. Each project keeps its own conventions, and they always win over these.

## Principles

| Principle | In one line |
|---|---|
| The human decides | The agent presents options with trade-offs and a recommendation; it never decides silently. |
| Nothing lands without review | Every commit, push and merge request needs an explicit OK, after the why has been explained. |
| Earn autonomy | The agent writes more as trust grows, never more than it was given. |
| Specs that run | The spec of a feature is its acceptance tests: kept, executable and changed before the behaviour. |
| Test first, double loop | A failing acceptance test drives TDD cycles. No production code without a failing test. |
| Small vertical slices | One story, one branch, one small merge request that works end to end. |
| Only what stays true lives in the repo | Plans and notes rot and mislead the agent; they live in the ticket and the conversation. |
| Progressive disclosure | A short instructions file as a map; details load only when the task needs them. |
| Guides and sensors | Guide the agent before it acts, and check its work with tests, linters and reviews after. |
| Code explains itself | No comments by default; the why goes in the docs. |
| Skills from repetition | A procedure becomes a skill once it has repeated, not before. |

## The plugin: `no-yolo`

It loads the working rules at the start of every session. Skills for the procedures that repeat in my day-to-day are added as they come up.

Install it once per machine, in Claude Code:

```
/plugin marketplace add sergiogomesan8/how-i-build-software
/plugin install no-yolo@how-i-build-software
```

The repository is private for now, so each machine needs git access to it (for example, `gh auth login` with an account that can read it).

Update it with `/plugin marketplace update how-i-build-software`, or turn on auto-update for this marketplace in `/plugin`.

## How this repo grows

- A principle comes in once I have applied it in a real project and it held up. Each one links its sources.
- A skill comes in once a procedure has repeated in my day-to-day.
- Changes go through a pull request, like in any other project.
