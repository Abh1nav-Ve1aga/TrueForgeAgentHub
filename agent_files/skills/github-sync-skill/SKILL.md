---
name: github-sync

description: Synchronize with remote main before work and publishing, then commit and push completed changes safely.
---

# GitHub Sync

Work against the repository’s `main` branch.

## Before Work

1. Verify the repository and current branch. Check for uncommitted changes.
2. Check remote `main`. For a local checkout, fetch and integrate incoming changes while preserving local work.
3. Coordinate writes when agents share a checkout. Avoid overlapping edits and simultaneous Git mutations.

## Before Push

1. Review the diff. Include only changes belonging to the task.
2. Exclude secrets, credentials, local configuration, and unrelated generated files.
3. Run checks appropriate to the changes. Fix failures caused by the task. Report checks that failed or could not run.
4. Check remote `main` again. If it advanced, review and integrate incoming changes, then rerun affected checks.
5. Stage specific paths or hunks. Avoid blanket staging that could include another agent’s work.
6. Commit with a concise message describing the change. Do not create an empty commit.
7. Push explicitly to remote `main`. Never force-push, discard local work, or bypass repository protections.
8. If rejected because `main` advanced, fetch, integrate, rerun affected checks, and retry. Stop after three retries and report the blocker.
9. Verify that the saved commit is present on remote `main`. Do not claim success based only on a local commit.

## GitHub MCP Writes

- Apply the same scope, review, and synchronization rules.
- Ensure submitted file contents incorporate the latest remote changes.
- Use an expected commit SHA when supported to prevent overwriting concurrent updates.
- After a conflict or stale-write rejection, reread affected files and merge changes before retrying.

## Conflicts and Reporting

- Resolve straightforward conflicts while preserving both intended changes.
- Ask the planning agent when resolution requires a product or design decision.
- If repository protections require a pull request, follow that workflow and report its status.
- Report the saved commit SHA, changed paths, check results, and remaining blockers.
- Use compact caveman prose for agent reports; concise modern English for the user.