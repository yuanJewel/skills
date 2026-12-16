---
name: pytest-patterns
description: When writing or troubleshooting pytest cases, control fixture lifetime, parametrisation and asynchronous isolation. Use test-strategy for scope selection.
metadata:
  version: "0.1.2"
---

# pytest testing method

Use the narrowest fixture scope that preserves the required state. Register cleanup after each successful acquisition so partial setup can unwind. Follow task-implementation for owned test resources.

Parametrise meaningful boundaries with readable IDs. Patch the name used by the consumer and verify both returned values and effects. Restore patches between cases.

Align async fixtures with the configured loop lifetime. Await pending tasks before teardown. Partition files, ports and database rows by worker when reproducing parallel failures.

## Guidance

- [fixtures and async](references/fixtures-and-async.md)
- [parallel integration](references/parallel-integration.md)

## Examples and templates

- [pytest evidence](assets/pytest-evidence.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#pytest-patterns). Keep [LICENSE-EC.txt](LICENSE-EC.txt) with this package.
