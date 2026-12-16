---
name: skill-maintenance
description: When designing, changing or reviewing a reusable skill, verify triggers, behaviour, licensing and consumer compatibility. Ordinary guides belong to documentation-authoring.
metadata:
  version: "0.1.3"
---

# Shared Skill maintenance

Define one action, its inputs and failure recovery. Name the closest competing action in the description. Keep project settings with consumers. Distinguish a proposed design, an authorised edit and independent review.

Compare a positive request, a neighbouring negative and an interrupted operation. For a split, migrate active links and indexes, retain an entry from the original and check consumers on both versions.

Record pinned sources and adaptations in the public index. Keep required licenses and attribution with each package. Compare license hashes with the pinned copy and update Apache modification records.

Run [skill-lint.py](scripts/skill-lint.py) with a trusted parser outside the candidate. From the library root use

~~~sh
python3 skill-maintenance/scripts/skill-lint.py <package> --allow-reference-root . --node <trusted-node> --marked-module <trusted-marked-module>
~~~

Exit 0 covers static checks, 1 indicates noncompliance and 2 indicates missing inputs or runtime failure. Verify source attribution and actual host discovery separately.

## Guidance

- [authoring checklist](references/authoring-checklist.md)
- [compatibility and upgrades](references/compatibility-and-upgrades.md)
- [design and authoring](references/design-and-authoring.md)
- [review and evaluation](references/review-and-evaluation.md)

## Examples and templates

- [skill design card](assets/skill-design-card.md)
- [skill review](assets/skill-review.md)
- [source record](assets/source-record.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#skill-maintenance). Keep [LICENSE-AN.txt](LICENSE-AN.txt), [NOTICE.md](NOTICE.md) with this package.
