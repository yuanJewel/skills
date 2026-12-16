---
name: session-takeover
description: When resuming interrupted work or taking over another session, establish execution state and write ownership. Saving your own checkpoint belongs to context-handoff.
metadata:
  version: "0.1.0"
---

# Resume interrupted work

Match the task and checkpoint to the original scope, current authorisation and candidate. Distinguish the persistent task ID from each execution handle.

Check the old execution and its children, tools and queued writes. A lost connection or accepted stop request leaves the outcome unknown until confirmed. Retain occupied capacity and avoid duplicate dispatch.

While liveness is uncertain, inspect permitted evidence and continue disjoint work. Reconcile any partial side effects before retrying.

Confirm release of the old write scope and assignment to one successor. Recheck content, evidence, outstanding resources and cumulative usage before resuming. Record the transfer and next action.

## Guidance

- [takeover](references/takeover.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#session-takeover). Keep [LICENSE-CX.txt](LICENSE-CX.txt), [LICENSE-EC.txt](LICENSE-EC.txt), [LICENSE-MT.txt](LICENSE-MT.txt) with this package.
