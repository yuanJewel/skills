---
name: user-workbench
description: When updating a user-facing progress board or decision list, present current actions and handover links. Use session-takeover for resuming execution.
metadata:
  version: "0.1.0"
---

# Update a user workbench

Read the current task records and decision originals. For each decision explain the consequence of each viable choice and what answer is needed.

Use the project's categories. For a Q/N/P/E board, put user actions in Q, active work in N, scheduled work in P and work ended this cycle in E. Keep waiting work visible with its dependency.

Point to the authoritative status and any handover entry by stable ID. A link does not transfer write ownership.

Write to a decision record or task register only with current authority for that record. Refresh the board even when originals are read-only. Keep answered questions pending until you verify the saved decision at its source. Read back the page against the register for omissions, stale commitments and duplicated actions.

## Guidance

- [workbench](references/workbench.md)

## Examples and templates

- [user update](assets/user-update.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#user-workbench). Keep [LICENSE-CX.txt](LICENSE-CX.txt), [LICENSE-EC.txt](LICENSE-EC.txt), [LICENSE-MT.txt](LICENSE-MT.txt) with this package.
