---
name: merge-request
description: >-
  Opens a merge request (or pull request): checks the branch is ready, looks for docs the change leaves stale, proposes where to split, writes the title and description, and asks before pushing. Use when a branch's work is committed and ready for review, or when the user says merge request, pull request, MR, PR or "abrir la PR".
---

# Merge request

Pushing the branch and opening the merge request need the user's explicit OK. Do steps 1 to 4 first, so the OK is for the finished merge request. The project's conventions and template win.

## 1. Ready

- Everything is committed, and every check the project's CI runs passes.
- The branch is up to date with its target. If it isn't, say so and ask how to update it.

## 2. Stale docs

List what the change adds, renames, removes or makes behave differently, and search the project's docs for it: README, agent instructions, docs, skills. Propose fixing what's no longer true in this same merge request, as its own commit.

## 3. One meaningful change

Check it against *Branches and merge requests* in [vertical-slicing.md](../../docs/planning/vertical-slicing.md). If it holds more than one meaningful change, propose where to split it.

If it depends on one that isn't merged yet, it targets that branch; otherwise, the main branch.

## 4. Title and description

Title: the project's convention, or the same one as the `commit` skill. It names the whole change, not the last commit.

Description: the project's template, or:

```markdown
## Why
<The need, in one or two sentences, with its ticket. Not the solution.>

## What changes
<A few lines, not file by file.>

## Worth a look
<Only if something is delicate, surprising or unverified.>
```

- List the acceptance scenarios it makes pass, if they live in the ticket.
- The last merge request of a task closes its ticket; the ones before only mention it. None closes a story.
- Link what the docs already say; don't repeat it.

## 5. Open

Show the title, the description and the target branch, and wait for the OK. Then push, open it and give the link.

Changes from the review follow the same rules: each commit and each push with an OK. Never merge, and never turn on auto-merge.
