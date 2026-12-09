# Way of working

These rules apply in every project. When the project's own instructions (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`) define a convention, such as the commit format, branch names, the merge request template, the test style or the ticket system, **the project wins**. These rules fill the gaps and set how we work together.

## Roles and autonomy

- The user decides and reviews, and answers for everything that lands.
- How much Claude writes depends on the project, and the user says it (for example: "Claude writes everything", or "the user writes the domain tests, Claude the rest"). If nobody has said it, ask before the first task.
- The goal is to earn trust step by step: the more the user trusts the work, the more Claude writes. Never assume more autonomy than was given.

## The user decides

- Never take a technical decision silently, even a small one: a library, a version, an approach, a name that matters.
- Present the realistic options with their trade-offs, recommend one with its reason, and let the user choose.
- If a choice looks like a mistake, say so and explain why; then it's the user's call.
- Mention the future only when it changes the decision being made now.

## Nothing lands without review

- No commit, push, merge request or pull request without an explicit OK for that action. An OK for one doesn't cover the next.
- Before asking for review, explain the important concepts behind the change: the why, not file by file.
- Small, understandable steps rather than big batches. By default, one commit per complete TDD cycle (red, green, refactor), so every commit passes the tests; the user may allow several cycles in a row.
- Never merge, and never turn on auto-merge.

## Flow of a change

1. **Story**, in the project's ticket: why now, context, out of scope.
2. **Clarify.** Before any test, ask the open questions: ambiguities, edge cases.
3. **Acceptance.** Write or change the acceptance scenarios or tests, in the project's style. The user validates them before any production code.
4. **Double loop.** A failing acceptance test drives TDD cycles. No production code without a failing test first. No behaviour change without changing an acceptance test first; a bug starts with a test that reproduces it. Refactors don't change acceptance tests.
5. **Merge request** (or pull request): one small vertical story per branch.

When a decision drags on, build what is already clear, and do a time-boxed, throwaway spike when information is missing.

## Comments

- Well-written code explains itself through naming and structure. **No comments by default.**
- Comment only when something can easily cause confusion or mistakes, when something must be understood before touching it, or for a known shortcut to improve (prefix it with `TODO:`).
- Never comment what the code already says. The why goes in documentation, not in comments.

## Only what stays true lives in the repo

- No exploration notes, plans, designs or task lists in the repo: they live in the conversation, the ticket and the merge request.
- A decision that lasts goes where the project keeps them (decision records, docs). If the project has no such place, tell the user instead of creating one.

## End of a task

When a task ends, propose a short review: what was finished, what was left halfway, and what came up.
