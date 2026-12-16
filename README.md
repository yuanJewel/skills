# Shared Skill Library

English | [简体中文](README.zh.md)

Skill packages for AI coding assistants, covering the engineering flow from
requirement to plan, implementation, review, testing, diagnosis and release,
plus focused methods for Go, gRPC, HTTP, MySQL, Redis, Vue, Playwright, pytest,
Docker, Jenkins, GitLab, LDAP, cloud APIs and container images. Each package is
a discoverable, executable and verifiable method, not a tutorial or a command
list.

It works with any host that reads `SKILL.md` frontmatter, for example
Claude Code (project `.claude/skills/`) and Codex (project `.agents/skills/`).
Both hosts use the same single source copy.

## Quick start

```bash
git clone https://github.com/yuanJewel/skills.git
```

In the consuming project, link or copy individual packages as needed; do not
link the repository root:

```bash
ln -s /path/to/skills/plan-design  <project>/.claude/skills/plan-design
ln -s /path/to/skills/plan-design  <project>/.agents/skills/plan-design
```

When copying a single package into another project, copy the package-root
`LICENSE-*.txt` and `NOTICE.md` (if present) along with it. Whether a host
actually discovers and triggers a package can only be observed in that host;
a format check cannot sign off on it.

## Package structure

```text
<name>/
  SKILL.md              entry: triggers and exclusions, inputs, decision branches, steps, failure recovery, output, sources
  references/           topic pages read only when conditions get complex
  assets/               delivery templates and synthetic examples
  scripts/              a few deterministic read-only helper scripts
  LICENSE-<source>.txt  full licence text of an adapted source, byte-identical to the pinned upstream version
  NOTICE.md             adaptation and modification record for Apache-2.0 sources (relevant packages only)
```

The `SKILL.md` frontmatter holds `name` (same as the directory name),
`description` (what it does, when to use it, adjacent exclusions) and
`metadata.version`. The body carries the method and its judgements; reference
pages are read on demand, so the whole package never has to be loaded into
context at once.

## Design principles

- **Project facts are inputs, not constants.** Packages contain no project
  paths, role head counts, model IDs, quota numbers or real credentials; time
  zone, permission model, directory layout and the like are supplied by the
  consuming project.
- **A method grants no permissions.** Invoking a package does not authorise
  Git, production, external-service or cross-project writes; commands quoted
  from source documents are not authorisation to run them.
- **Conclusions are bound to evidence.** Output separates fact, inference and
  unverified; exit code 0, a passing format check or a "done" summary never
  substitutes for business assertions and actual results.
- **Synthetic data only.** Examples, fixtures, directories and event payloads
  are all synthetic values and contain no real accounts or addresses.
- **Clean up after use.** Containers, images, processes, ports, temporary files
  and test data created during development, testing or diagnosis are reclaimed
  at wrap-up to keep the machine tidy; only objects registered as owned by the
  current run are reclaimed, never a global clean-up. The rules live in
  `task-implementation`.
- **Single source of truth.** The task document set, status fields, retention methods
  and the Skill authoring method are each maintained in exactly one package;
  other packages reference them by name.

## Package list

### Roles and context

| Package | Version | Purpose |
| --- | --- | --- |
| [role-bootstrap](role-bootstrap/SKILL.md) | 0.1.2 | When starting or changing an assigned role, locate its remit, authority and deliverable. Use session-takeover for an earlier execution. |
| [project-context](project-context/SKILL.md) | 0.1.2 | When a project task depends on local facts, locate authoritative versions and resolve conflicting evidence. General concept questions need no workspace search. |
| [context-handoff](context-handoff/SKILL.md) | 0.1.4 | When pausing your own work, save and read back a checkpoint. Use session-takeover to resume prior work and user-workbench for a progress page. |
| [session-takeover](session-takeover/SKILL.md) | 0.1.0 | When resuming interrupted work or taking over another session, establish execution state and write ownership. Saving your own checkpoint belongs to context-handoff. |
| [user-workbench](user-workbench/SKILL.md) | 0.1.0 | When updating a user-facing progress board or decision list, present current actions and handover links. Use session-takeover for resuming execution. |
| [context-budget](context-budget/SKILL.md) | 0.1.1 | When a live session is running short of context, assess available space and choose how to continue. Use estimation for cumulative cost. |

### Planning, execution and resources

| Package | Version | Purpose |
| --- | --- | --- |
| [plan-outline](plan-outline/SKILL.md) | 0.1.1 | When writing an overall proposal or outline, define direction, boundaries and acceptance. Use plan-design for implementation detail and plan-review for independent review. |
| [plan-design](plan-design/SKILL.md) | 0.1.2 | When expanding an approved proposal into a detailed design, map files, interfaces, dependencies and recovery to acceptance. Independent review belongs to design-review. |
| [plan-review](plan-review/SKILL.md) | 0.1.3 | When explicitly asked to independently review an overall proposal or outline, assess scope, feasibility and acceptance. Detailed design belongs to design-review and code to change-review. |
| [design-review](design-review/SKILL.md) | 0.1.0 | When explicitly asked to independently review a detailed design, check implementation and recovery against the approved proposal. Use plan-review for outlines and change-review for code. |
| [subtask-dispatch](subtask-dispatch/SKILL.md) | 0.1.2 | When delegating an authorised independent task, assign disjoint writes and reconcile execution and results. Keep tightly coupled edits together. |
| [task-implementation](task-implementation/SKILL.md) | 0.1.2 | When assigned to implement an authorised change, edit the owned scope and verify behaviour. Use session-takeover for transferred work and change-review for independent review. |
| [branch-lifecycle](branch-lifecycle/SKILL.md) | 0.1.2 | When creating, integrating or retiring a branch or worktree, verify identity and recoverability under the project contract. Ordinary edits belong to task-implementation. |
| [estimation](estimation/SKILL.md) | 0.1.1 | When estimating effort or elapsed time, account for dependencies, waiting and uncertain usage. Live context pressure belongs to context-budget. |

### Review and quality

| Package | Version | Purpose |
| --- | --- | --- |
| [change-review](change-review/SKILL.md) | 0.1.4 | When independently reviewing an implementation candidate, check the changed content and affected callers. Use plan-review for proposals and design-review for detailed designs. |
| [code-security-review](code-security-review/SKILL.md) | 0.1.4 | When reviewing a change for security risks, trace untrusted data and authority across boundaries. General correctness belongs to change-review. |
| [ai-trace-audit](ai-trace-audit/SKILL.md) | 0.1.3 | When auditing a change for irrelevant collaboration notes or misleading claims, check purpose and evidence. Do not infer authorship. |
| [coding-conventions](coding-conventions/SKILL.md) | 0.1.3 | When implementing or reviewing code, apply the project's conventions and explain relevant trade-offs. Avoid unrelated reformatting. |

### Diagnosis, verification and release

| Package | Version | Purpose |
| --- | --- | --- |
| [systematic-diagnosis](systematic-diagnosis/SKILL.md) | 0.1.4 | When investigating a fault or regression, test competing explanations against observations. Use guided-evidence-collection for inaccessible environments. |
| [guided-evidence-collection](guided-evidence-collection/SKILL.md) | 0.1.3 | When decisive evidence is outside your access, prepare safe read-only checks for an authorised operator. Use systematic-diagnosis for local investigation. |
| [test-strategy](test-strategy/SKILL.md) | 0.1.3 | When planning or running tests for a change, choose observable behaviours, counterexamples and isolation by risk. Claim assessment belongs to verification-gate. |
| [verification-gate](verification-gate/SKILL.md) | 0.1.3 | When asked to assess a completion or acceptance claim, determine what the evidence supports. Use test-strategy for test design and change-review for implementation review. |
| [release-readiness](release-readiness/SKILL.md) | 0.1.3 | When assessing a release candidate, relate applicable evidence and residual risk to the project's release conditions. Deployment mechanics belong to deployment-patterns. |

### Material and maintenance

| Package | Version | Purpose |
| --- | --- | --- |
| [archive-maintenance](archive-maintenance/SKILL.md) | 0.1.3 | When archiving or restoring project materials, preserve protected items and verify references and recovery. Live transfers belong to session-takeover. |
| [skill-maintenance](skill-maintenance/SKILL.md) | 0.1.3 | When designing, changing or reviewing a reusable skill, verify triggers, behaviour, licensing and consumer compatibility. Ordinary guides belong to documentation-authoring. |
| [ai-workspace-governance](ai-workspace-governance/SKILL.md) | 0.1.3 | When organising project working materials, define ownership, current versions and navigation. Use user-workbench for progress updates. |
| [documentation-authoring](documentation-authoring/SKILL.md) | 0.1.4 | When writing guides, task documents or changelogs, verify reader actions, examples and links. Progress boards belong to user-workbench. |

### Server side

| Package | Version | Purpose |
| --- | --- | --- |
| [go-patterns](go-patterns/SKILL.md) | 0.1.2 | When changing Go code, choose package boundaries, interfaces and concurrency ownership. Use go-testing for test cases. |
| [go-testing](go-testing/SKILL.md) | 0.1.2 | When writing or diagnosing Go tests, choose table cases, HTTP fixtures and race checks. Production code design belongs to go-patterns. |
| [grpc-proto-contract](grpc-proto-contract/SKILL.md) | 0.1.2 | When evolving Protobuf or gRPC interfaces, check wire compatibility, generated APIs and mixed versions. Use http-api-design for HTTP endpoints. |
| [http-api-design](http-api-design/SKILL.md) | 0.1.2 | When designing or changing HTTP endpoints, define access, request semantics, errors and retry behaviour. Use grpc-proto-contract for RPC schemas. |
| [mysql-migration-safety](mysql-migration-safety/SKILL.md) | 0.1.2 | When preparing a MySQL schema change or backfill, evaluate locking, application compatibility and recovery. Ordinary reads need no migration plan. |
| [redis-patterns](redis-patterns/SKILL.md) | 0.1.2 | When designing Redis keys, caches, leases or message handling, check expiry and duplicate effects. SQL migrations belong to mysql-migration-safety. |

### Front end and testing

| Package | Version | Purpose |
| --- | --- | --- |
| [vue3-development](vue3-development/SKILL.md) | 0.1.2 | When implementing Vue 3 components or composables, trace reactive state and effect lifetime. Use vue-testing for behaviour tests. |
| [vue-testing](vue-testing/SKILL.md) | 0.1.2 | When testing Vue components, Pinia stores or composables, assert reactive behaviour. Use playwright-e2e for browser-specific evidence. |
| [playwright-e2e](playwright-e2e/SKILL.md) | 0.1.2 | When verifying a user journey in Playwright, exercise browser behaviour with reliable waits. Use vue-testing for isolated component tests. |
| [pytest-patterns](pytest-patterns/SKILL.md) | 0.1.2 | When writing or troubleshooting pytest cases, control fixture lifetime, parametrisation and asynchronous isolation. Use test-strategy for scope selection. |

### Environment, integration and delivery

| Package | Version | Purpose |
| --- | --- | --- |
| [docker-local-environment](docker-local-environment/SKILL.md) | 0.1.2 | When running or troubleshooting local Compose environments, isolate dependencies and resources. Use systematic-diagnosis for broader faults. |
| [external-dependency-simulation](external-dependency-simulation/SKILL.md) | 0.1.2 | When replacing an external service in local tests, model its contract and state transitions. Real integration needs separate evidence. |
| [jenkins-pipeline-jjb](jenkins-pipeline-jjb/SKILL.md) | 0.1.2 | When writing or diagnosing Jenkins pipelines or JJB jobs, isolate rendering, CPS execution, queue and callback faults. Deployment strategy belongs to deployment-patterns. |
| [deployment-patterns](deployment-patterns/SKILL.md) | 0.1.2 | When planning a rollout or rollback, choose traffic movement, health observations and recovery by risk. Image distribution belongs to container-image-management. |
| [gitlab-webhook-local-git](gitlab-webhook-local-git/SKILL.md) | 0.1.2 | When implementing GitLab webhook handling, check event identity, redelivery and ordering with isolated fixtures. Live registration is outside this method. |
| [ldap-rbac](ldap-rbac/SKILL.md) | 0.1.2 | When designing LDAP identity and role mapping, verify uniqueness, authorisation and revocation with synthetic directories. Avoid live directory access. |
| [cloud-api-integration](cloud-api-integration/SKILL.md) | 0.1.2 | When implementing a cloud API client, handle pagination, throttling and long-running operations. Use external-dependency-simulation for general test doubles. |
| [container-image-management](container-image-management/SKILL.md) | 0.1.3 | When building, distributing or retiring container images, verify digests and platform coverage. Use deployment-patterns for traffic changes. |

## Bundled scripts

Three read-only scripts ship with their packages; they are not standalone
Skills, and their input/output contracts are documented in each package's
reference pages. Exit codes are uniform: `0` pass, `1` non-conformance found,
`2` input or runtime-condition error; finer-grained states go in the JSON
`status` field.

| Script | Purpose |
| --- | --- |
| [change-review/scripts/candidate-manifest.py](change-review/scripts/candidate-manifest.py) | Pin a review candidate: path, type, content hash, deletion state; rejects escapes from the root, symlinks and path traversal, gives no stable verdict if content changes while being read, and reports the specific reason on failure |
| [skill-maintenance/scripts/skill-lint.py](skill-maintenance/scripts/skill-lint.py) | Static check of a Skill package: frontmatter, directory name, encoding, reference reachability, placeholders; requires an explicitly specified trusted Node and marked parser, and exits 2 without one |
| [archive-maintenance/scripts/archive-verify.py](archive-maintenance/scripts/archive-verify.py) | Pre- and post-archive verification: missing items, size/hash, symlink boundaries, target conflicts, text references, recovery spot checks; read-only, never copies or deletes |

When checking any package in this library, add `--allow-reference-root <library root>`,
because packages link to files at the library root:

```bash
python3 skill-maintenance/scripts/skill-lint.py plan-design --allow-reference-root . --node "$(command -v node)" --marked-module /path/to/node_modules/marked/lib/marked.esm.js
```

## Maintenance

The three maintenance modes (design, review, implementation) and the authoring
method are described in [skill-maintenance](skill-maintenance/SKILL.md).
Upgrading the shared source copy affects every project that references it, and
already-loaded sessions do not refresh automatically; before an upgrade, pin
the affected consumers, the recovery point and the verification scope. Version
history is recorded in [CHANGELOG.md](CHANGELOG.md).

## Licence

Original content in this library is released under the [MIT](LICENSE) licence.
Packages adapted from third-party Skills each retain the full upstream licence
text and a record of modifications; sources, pinned versions, licences and the
packages that use them are summarised in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Official technical
documentation is used only for fact-checking and its text is not
redistributed. This library does not represent an endorsement by any upstream
project or vendor.
