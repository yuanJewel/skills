---
name: code-security-review
description: When reviewing a change for security risks, trace untrusted data and authority across boundaries. General correctness belongs to change-review.
metadata:
  version: "0.1.4"
---

# Security boundary review

Map actors, assets and trust transitions. Follow input through decoding and validation to storage, commands, outbound requests and output. Check the effective identity at each side effect.

Compare object and tenant ownership with the actual authorisation check. Inspect fallback paths, stale sessions, error output and logging for exposure of credentials or personal data.

Use sanitised evidence to describe reachability, missing control and impact. Recommend the narrowest fix and a negative regression case. Record unverified assumptions separately.

## Guidance

- [threat checks](references/threat-checks.md)

## Examples and templates

- [security review](assets/security-review.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#code-security-review). Keep [LICENSE-EC.txt](LICENSE-EC.txt) with this package.
