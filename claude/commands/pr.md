---
description: Commit, push and open a PR for the current changes
---
Open a pull request for the current work. Extra instructions: $ARGUMENTS

1. If on the default branch, create a branch first (`fix/<issue>-slug` or a short descriptive name). Never commit to the default branch.
2. Stage only the files that belong to this change (never untracked files you didn't create, never secrets). Commit with a very brief message.
3. Push with `-u` and open the PR with `gh pr create`. The body states what changed, how it was verified (tests run, counts), and what is not done. Add `Fixes #<n>` when an issue is given or obvious.
4. Do not merge. Reply with the PR URL and a one-line summary.
