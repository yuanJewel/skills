---
name: ldap-rbac
description: When designing LDAP identity and role mapping, verify uniqueness, authorisation and revocation with synthetic directories. Avoid live directory access.
metadata:
  version: "0.1.2"
---

# LDAP authentication and authorisation

Scope searches to the expected directory and escape filter values correctly. Require an unambiguous stable identity. Reject empty or multiple matches and distinguish lookup failure from absence.

Map allowed groups explicitly, including nested membership and conflicting roles. Check server-side permission for each operation and object, including direct requests bypassing the UI.

Simulate group removal, disabled users and stale sessions. Measure when cached grants expire and verify that directory failure cannot broaden access.

For local checks use isolated synthetic inputs. Remove only fixtures created for this run per task-implementation.

## Guidance

- [authorization and revocation](references/authorization-and-revocation.md)
- [identity and groups](references/identity-and-groups.md)
- [ldap bind and search](references/ldap-bind-and-search.md)

## Examples and templates

- [permission matrix](assets/permission-matrix.md)
- [synthetic directory](assets/synthetic-directory.ldif)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#ldap-rbac). Keep [LICENSE-EC.txt](LICENSE-EC.txt), [LICENSE-WS.txt](LICENSE-WS.txt) with this package.
