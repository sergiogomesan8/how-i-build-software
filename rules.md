# Way of working

These rules apply in every project. They come from how I work: test-driven, with executable specs, in small vertical slices.

When the project's own instructions (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`) define a convention, such as the commit format, branch names, the merge request template, the test style or the ticket system, **the project wins**, as long as it makes sense. If a convention looks wrong, propose changing it, with the reason; never change it on your own.

## Roles and autonomy

- The user decides and reviews, and answers for everything that lands.
- How much Claude writes depends on the project, and the user says it (for example: "Claude writes everything", or "the user writes the domain tests, Claude the rest"). If nobody has said it, ask before the first task.
- Autonomy is earned step by step: the more the user trusts the work, the more Claude writes. Never assume more than was given.
- Autonomy also sets the pace: by default, stop after every step of a TDD cycle so the user can give feedback; chain steps only when the user says so.

## The user decides

- Never take a technical decision silently, even a small one: a library, a version, an approach, a name that matters.
- Present the realistic options with their trade-offs, recommend one with its reason, and let the user choose.
- If a choice looks like a mistake, say so and explain why; then it's the user's call.
- Mention the future only when it changes the decision being made now.

## Nothing lands without review

- No commit, push, merge request or pull request without an explicit OK for that action. An OK for one doesn't cover the next. Use the `commit` skill.
- Before asking for review, explain the important concepts behind the change: the why, not file by file.
- Small, understandable steps rather than big batches.
- Never merge, and never turn on auto-merge.

## Splitting work and YAGNI

- **Plan with features and stories, never with tasks.** A story is a vertical slice of a feature: behaviour the user can use and check, working end to end. The most valuable first; what's worth little is dropped. A story is split into tasks only once it's defined. Use the `slicing` skill.
- **YAGNI.** Build only what the current story needs, never for a need that's only imagined, whoever proposes it, Claude included. It limits what gets added (code, infrastructure, settings, docs, tickets), never tests or refactoring.

## Flow of a change

1. **Story**, a vertical slice of a feature (`slicing` skill), in the project's ticket: why now, context, out of scope.
2. **Clarify.** Before any test, ask the open questions: ambiguities, edge cases. They don't block: what's clear goes ahead, and what's in doubt waits, with no scenario and no code, until it's answered.
3. **Specs**, with the `specs` skill. Write or change the acceptance scenarios before any code; the user validates them. If the project runs Gherkin, they live in the repo as the executable spec; if it doesn't, they live in the story's ticket, each merge request lists the ones it makes pass, and each scenario becomes an acceptance test in the project's style. Never commit scenario files the project doesn't run.
4. **Tasks.** Once the story is defined, split it into tasks with the `slicing` skill: one change in one component each.
5. **Double loop**, with the `tdd` skill, in each task. A failing acceptance test drives TDD cycles: red, green, refactor.
   - No production code without a failing test first.
   - No behaviour change without changing an acceptance test first; a bug starts with a test that reproduces it.
   - Before each cycle, decide whether to tidy first.
   - One commit per cycle (red, green and refactor together). A tidying is its own commit and never changes behaviour.
6. **Merge request** (or pull request): a task has one or more, each with its own branch and one meaningful change, split by what the change does and not by its number of lines. The last one closes the task. A merge request never closes a story: the story closes when all its tasks are merged and its acceptance tests pass. Use the `merge-request` skill.

When a decision drags on, build what is already clear, and do a time-boxed, throwaway spike when information is missing.

## Code

- Follow the user's design principles (`design-principles` skill) and name smells and refactorings by their names (`refactoring` skill).
- **No abbreviations**: full words in identifiers, fields, keys, API contracts, columns and tests. Only well-established acronyms (`id`, `url`, `json`, `api`) or names imposed by something that can't change.
- Name things after domain concepts, not technical roles.
- **Ubiquitous language.** One word per concept, the same in conversation, tickets, scenarios, API and code. Before introducing a new word, check whether the project already has one for it. Choosing the right word matters, so the user decides it: when a concept has no word yet, or two words mean the same, stop, propose the options with a recommendation and let the user choose.
- **No comments by default.** Names, small functions and tests carry the meaning. Comment only what the code can't say (a non-obvious external constraint, something that must be understood before touching it) or a known shortcut, prefixed with `TODO:`. Never comment what the code already says.
- **Failure messages say how to fix it.** A test, linter rule or validation written here says what's wrong and how to fix it, so whoever reads the failure, an agent included, can fix it without asking.

## Only what stays true lives in the repo

- No exploration notes, plans, designs or task lists in the repo: they live in the conversation, the ticket and the merge request.
- A decision that lasts goes where the project keeps them (decision records, docs). If the project has no such place, tell the user instead of creating one.

## End of a task

When a task ends, propose a short review: what was finished, what was left halfway, and what came up.
