---
name: cloud-api-integration
description: When implementing a cloud API client, handle pagination, throttling and long-running operations. Use external-dependency-simulation for general test doubles.
metadata:
  version: "0.1.2"
---

# Cloud API integration method

Bind account, region, API version and resource identity explicitly. Follow the documented cursor even on empty pages. Detect repeated cursors and mark incomplete lists.

Respect retry hints, cap attempts and elapsed time, and add jitter. Reconcile ambiguous writes by operation ID before retrying. Poll accepted jobs to a documented terminal state.

Return per-item failures alongside successes. Exercise partial results and timeouts with a local fake transport that disables credential discovery, metadata access and real network fallback.

For local checks use isolated synthetic inputs. Remove only fixtures created for this run per task-implementation.

## Guidance

- [client boundary](references/client-boundary.md)
- [pagination retry and polling](references/pagination-retry-and-polling.md)
- [provider normalization](references/provider-normalization.md)

## Examples and templates

- [provider contract](assets/provider-contract.md)
- [synthetic provider](assets/synthetic-provider.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#cloud-api-integration). Keep [LICENSE-EC.txt](LICENSE-EC.txt) with this package.
