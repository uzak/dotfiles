---
description: Squash-merge a PR by number
argument-hint: <pr-number>
---
Squash-merge PR #$ARGUMENTS.

1. Run `gh pr view $ARGUMENTS` and confirm it is open and checks are not failing; if not, stop and report.
2. Run `gh pr merge $ARGUMENTS --squash --delete-branch`.
3. Reply with one line: merged or the error.
