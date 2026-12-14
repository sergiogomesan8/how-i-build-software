---
name: commit
description: >-
  The workflow before every commit: run the project's checks, show the change for review, propose a message in the project's convention, confirm the branch and ask what to do (commit, commit and push, or skip). Use after a TDD cycle, a tidying, a fix or any change that's ready to be saved, or when the user says commit, push or "vamos a commitear".
---

# Commit

Nothing is committed or pushed without the user's explicit OK, and an OK for one commit doesn't cover the next.

## 1. Verify

Run every check the project's CI runs: tests, formatter, linter. Take the commands from the project (its `AGENTS.md` or `CLAUDE.md`, its CI configuration, its `Makefile` or scripts); if they can't be found, ask once.

If a check fails, fix it and run them all again. Only go on when everything passes, so CI has no surprises.

## 2. Show the change

- `git diff --stat`, and in a few lines what changed and why, not file by file.
- If the change is bigger than expected, say so and propose splitting it.
- Wait for the user's review.

## 3. Propose the message

The project's convention if it has one; otherwise [Conventional Commits](https://www.conventionalcommits.org): `type(scope): description`, with one of these types:

| Type | When |
|---|---|
| `feat` | New behaviour for the user. |
| `fix` | A bug fix. |
| `refactor` | A structure change that doesn't change behaviour, such as a tidying. |
| `test` | Adds or changes tests only, without touching production code. |
| `docs` | Documentation only: README, docs, comments. |
| `style` | Formatting only: whitespace, indentation, semicolons. |
| `perf` | Makes it faster or lighter, without changing behaviour. |
| `build` | The build system or dependencies. |
| `ci` | The CI configuration. |
| `chore` | Other maintenance: configuration, scripts. |
| `revert` | Reverts an earlier commit. |

- Describe the intent, not the implementation. What's obvious from the diff doesn't go in the message.
- A TDD cycle is usually `feat:` or `fix:`; a tidying is `refactor:`.
- Details belong in the merge request description, not in commit messages.
- Attribution trailers (such as `Co-authored-by`): follow what the user decided for this project. If nothing is decided, ask once.

## 4. Confirm the branch and the action

Show the current branch and confirm it's the right one; never commit to the default branch. Then offer:

- commit only;
- commit and push;
- skip.

Wait for the choice. Never push without an explicit OK.

## 5. Do it and sum up

Run what was chosen, confirm it worked (branch and commit hash), and say in one line where we are and what's next.
