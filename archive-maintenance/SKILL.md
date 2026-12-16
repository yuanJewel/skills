---
name: archive-maintenance
description: When archiving or restoring project materials, preserve protected items and verify references and recovery. Live transfers belong to session-takeover.
metadata:
  version: "0.1.3"
---

# Archiving, retention and recovery

Identify retention rules, permitted paths and active writers. Leave protected, unknown and in-use items in place. Use session-takeover to resolve uncertain ownership.

Record original and destination paths, identities, digests and exclusions in a manifest. Copy eligible items, compare content and verify a representative restore away from live files.

Migrate indexes and test retrieval through the new references. On mismatch retain originals, identify incomplete copies and repair links. Removal needs its own retention basis and authority.

Use task-implementation to clean up only temporary restore copies owned by this run.

## Guidance

- [recovery](references/recovery.md)
- [retention and references](references/retention-and-references.md)

## Examples and templates

- [archive record](assets/archive-record.md)

## Tools

- [archive verify](scripts/archive-verify.py)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#archive-maintenance). Keep [LICENSE-CX.txt](LICENSE-CX.txt) with this package.
