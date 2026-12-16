---
name: docker-local-environment
description: When running or troubleshooting local Compose environments, isolate dependencies and resources. Use systematic-diagnosis for broader faults.
metadata:
  version: "0.1.2"
---

# Local container environment

Confirm a local engine and inspect resolved service dependencies without exposing sensitive configuration. Check host ports, bind mounts, external volumes and available disk before startup.

Give each worker a project name and independent mutable storage. Explicit names and fixed ports may bypass project isolation. Probe service readiness from the consuming container.

Correlate health transitions with bounded sanitised logs. On failure preserve evidence and remove only owned resources per task-implementation. Retain shared volumes.

## Guidance

- [compose readiness](references/compose-readiness.md)
- [diagnostic tree](references/diagnostic-tree.md)
- [isolation and resources](references/isolation-and-resources.md)

## Examples and templates

- [compose local](assets/compose-local.yaml)
- [environment manifest](assets/environment-manifest.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#docker-local-environment). Keep [LICENSE-EC.txt](LICENSE-EC.txt) with this package.
