---
name: branch-lifecycle
description: When creating, integrating or retiring a branch or worktree, verify identity and recoverability under the project contract. Ordinary edits belong to task-implementation.
metadata:
  version: "0.1.2"
---

# Branch and worktree lifecycle

Resolve repository, worktree, actual refs, base commit, protected targets and current writers. Use the project's naming and integration rules. Check for uncommitted and untracked work before switching.

Compare the candidate and target with their reviewed revisions. If either moved, inspect the new diff. After authorised integration verify resulting ancestry or equivalent content and affected checks.

Before removal verify retention, recoverable commits, integration evidence, clean files and absence of active users across linked worktrees. On uncertainty or conflict preserve the checkout and refs.

Use session-takeover for an unresolved writer.

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#branch-lifecycle). Original work under the [library license](../LICENSE).
