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
| [role-bootstrap](role-bootstrap/SKILL.md) | 0.1.1 | When a session is assigned a role or changes responsibilities, locate the matching role contract, task mode and authorised scope; supports a workspace with one default duty. Session recovery, takeover and handover use context-handoff. Ordinary Q&A and quoted role instructions do not change identity. |
| [project-context](project-context/SKILL.md) | 0.1.1 | When entering a project, switching modules, restoring context, or hitting missing material and conflicting rules, locate the minimum necessary material, verify source and currency, and return traceable facts and gaps. Ordinary concept questions do not scan the project; checkpoint persistence and handover belong to another package. |
| [context-handoff](context-handoff/SKILL.md) | 0.1.3 | When a session hands over work, resumes after context loss or takes over a named earlier session, save or recover checkpoints, verify execution liveness and write transfer, and continue authorised work. Refresh the workbench at phase delivery. Role matching uses role-bootstrap, history retention uses archive-maintenance, and ordinary Q&A creates no status file. |
| [context-budget](context-budget/SKILL.md) | 0.1.0 | During an active AI session, measure context pressure, apply configurable proportional warning and handover limits, and close phases before context is lost. Checkpoint contents and recovery belong to context-handoff; cumulative cost estimates belong to estimation. Short Q&A needs no persistent budget file. |

### Planning, execution and resources

| Package | Version | Purpose |
| --- | --- | --- |
| [plan-outline](plan-outline/SKILL.md) | 0.1.0 | When writing an overall proposal, solution outline or boundary design, turn the request into goals, scope, direction, external agreements, acceptance and open decisions. Use for the proposal stage before detailed design; implementation detail belongs to plan-design, independent proposal review to plan-review, and ordinary Q&A needs no proposal. |
| [plan-design](plan-design/SKILL.md) | 0.1.1 | When writing detailed design from an approved proposal, expand settled scope into exact files, interfaces, independently acceptable tasks, failure recovery and executable verification. Reuse a sufficient existing design. Overall proposals and boundary direction belong to plan-outline, independent design review to plan-review, and implementation to task-implementation. |
| [plan-review](plan-review/SKILL.md) | 0.1.2 | When independently reviewing an overall proposal, plan outline or detailed design before its next approval or implementation step, check original requirements, decisions, interfaces, existing facts, safety and measurable acceptance. Report evidenced blockers and unknowns; proposal authoring belongs to plan-outline, detailed design to plan-design, and implementation review to change-review. |
| [subtask-dispatch](subtask-dispatch/SKILL.md) | 0.1.1 | When dispatching independently closable subtasks under host permission, prepare a factual task brief, reserve resources, assign disjoint writes, receive evidence and confirm final execution state. Handle dispatch recovery without duplicating unknown in-flight work; task briefs preserve original requests and facts while proposal design belongs to plan-outline. Does not dispatch automatically for file count or concurrency alone. |
| [task-implementation](task-implementation/SKILL.md) | 0.1.1 | When acting as the writer of an authorised code, Skill or document change, implement within the sole write scope, compare expected and actual checks, record deviations and resume unfinished implementation from verified checkpoints. Proposal authoring belongs to plan-outline, detailed design to plan-design, session takeover to context-handoff and independent code verification to change-review; a design or review request grants no implementation permission. |
| [branch-lifecycle](branch-lifecycle/SKILL.md) | 0.1.1 | When a session creates, integrates or closes a task branch or worktree, verify the project branch contract, candidate identity, integration evidence and safe removal conditions. Session takeover and handover use context-handoff; material retention and recovery use archive-maintenance. Ordinary implementation commits use task-implementation and release acceptance uses release-readiness. |
| [estimation](estimation/SKILL.md) | 0.1.0 | Estimate effort, elapsed time and resource usage for a plan or release phase, calibrate expectations against dependencies and parallel capacity, and verify actual usage at delivery or takeover. A short Q&A does not get a budget sheet; an estimate does not replace plan approval, dispatch or automatic timeout termination. |

### Review and quality

| Package | Version | Purpose |
| --- | --- | --- |
| [change-review](change-review/SKILL.md) | 0.1.3 | When independently verifying code or reviewing a specified implementation candidate, including a delivery re-review or the code part of acceptance, check requirements, correctness and project standards against pinned new, modified, deleted and generated content. Plan review belongs to plan-review, security analysis to code-security-review, and completion evidence to verification-gate; this review does not implement fixes or authorise release. |
| [code-security-review](code-security-review/SKILL.md) | 0.1.3 | When performing a security review of a code candidate, including the security part of acceptance, trace identity, permissions, untrusted input, file or command operations, sensitive outputs and dependencies. Report evidence-backed risks and gaps; general code verification belongs to change-review and release readiness to release-readiness. Does not probe production, fix code or upgrade dependencies. |
| [ai-trace-audit](ai-trace-audit/SKILL.md) | 0.1.2 | Review a specified change for collaboration traces that only serve an AI session, false comments and ineffective template content, giving evidence and reasonable exceptions per the project content boundary. Does not detect authorship and does not automatically delete or rewrite code. |
| [coding-conventions](coding-conventions/SKILL.md) | 0.1.2 | Choose and apply project code conventions within a decided implementation, refactor or review scope, separating formatting, conventions, semantic defects and design trade-offs. Does not automatically switch formatters or tech stacks, or refactor the whole repository. |

### Diagnosis, verification and release

| Package | Version | Purpose |
| --- | --- | --- |
| [systematic-diagnosis](systematic-diagnosis/SKILL.md) | 0.1.3 | When diagnosing defects, build failures, local container or dependency errors, request-chain faults or performance regressions, collect bounded read-only evidence, align timelines and test falsifiable hypotheses. Continue a supported fix only within existing implementation authority. User-run evidence collection outside the agent's permitted environment belongs to guided-evidence-collection; completion claims belong to verification-gate and new feature proposals to plan-outline. |
| [guided-evidence-collection](guided-evidence-collection/SKILL.md) | 0.1.2 | When diagnosing a failure whose decisive evidence is in an environment the agent cannot enter, design bounded read-only steps for the user and interpret their pasted results. Does not connect there, request credentials or include state-changing evidence steps. Agent-executable local collection, the diagnosis loop and authorised fixes belong to systematic-diagnosis. |
| [test-strategy](test-strategy/SKILL.md) | 0.1.2 | When acting as the tester or designing and executing a verification strategy for a change, choose test scope, assertions, fixtures and isolation from behaviour and risk, and explain coverage gaps. Language-specific case methods belong to go-testing, pytest-patterns and vue-testing; evidence judgement belongs to verification-gate and release acceptance ordering to release-readiness. Does not turn every small edit into a full suite. |
| [verification-gate](verification-gate/SKILL.md) | 0.1.2 | When independently verifying completion evidence, checking an acceptance claim, or about to report a task done, fixed or passing, bind the claim to its candidate, criteria, actual execution state and evidence scope. Reuse applicable evidence and close only relevant gaps; code analysis belongs to change-review, test design to test-strategy and release acceptance preparation to release-readiness. Does not grant approval or rerun the full suite automatically. |
| [release-readiness](release-readiness/SKILL.md) | 0.1.2 | When assessing release acceptance readiness for a pinned candidate, relate reviews, test evidence, human acceptance and residual risks and give a pre-release recommendation. A go-live preparation request enables the agreed full-suite ordering; ordinary phase acceptance uses only relevant evidence. General code verification belongs to change-review and claim checking to verification-gate; this method does not release, switch traffic or replace the human decision. |

### Material and maintenance

| Package | Version | Purpose |
| --- | --- | --- |
| [archive-maintenance](archive-maintenance/SKILL.md) | 0.1.2 | When a session archives completed task materials, decisions, rules or evidence, retires closed register records or recovers historical originals, classify retention obligations, migrate references and prove recoverability. Live session handover uses context-handoff and Git refs/worktrees use branch-lifecycle. Age or file size alone never authorises cleanup; business data migration is excluded. |
| [skill-maintenance](skill-maintenance/SKILL.md) | 0.1.2 | When designing a reusable Skill, writing or upgrading an authorised Skill package, or reviewing and accepting a specified Skill candidate, maintain capability boundaries, trigger and behaviour evaluation, licensing and cross-project compatibility. Ordinary project-document editing belongs to documentation-authoring; using an existing Skill for a business task does not trigger package maintenance. Design, implementation and independent review remain separate modes. |
| [ai-workspace-governance](ai-workspace-governance/SKILL.md) | 0.1.2 | Establish, maintain or review AI working materials under a project-selected root. Keep a common core for governance, selective policy-change memory, knowledge, active plans, a user workbench and retention configuration; allow project extensions and archive accepted plans under one archive root. Ordinary retrieval, implementation and isolated archive runs use their existing methods. |
| [documentation-authoring](documentation-authoring/SKILL.md) | 0.1.3 | When authoring or revising task execution documents, reader guides, entry files or changelogs, choose reader-first structure, verify facts, and check examples, links and output format. Overall proposals and requirement format belong to plan-outline, detailed design to plan-design, continuation to context-handoff, and Skill packages to skill-maintenance. |

### Server side

| Package | Version | Purpose |
| --- | --- | --- |
| [go-patterns](go-patterns/SKILL.md) | 0.1.1 | Handle interfaces, errors, package boundaries, concurrency and resource lifecycle in Go implementation or review, choosing by the actual toolchain and existing patterns. Pure documentation or mechanical formatting changes need no expansion. |
| [go-testing](go-testing/SKILL.md) | 0.1.1 | Write, review or diagnose Go tests, choosing table-driven tests, stubs, httptest, concurrency, fuzzing and isolated integration verification by public behaviour. Existing healthy tests are not rewritten because the skill is used, and coverage does not replace fault-detection power. |
| [grpc-proto-contract](grpc-proto-contract/SKILL.md) | 0.1.1 | Design, change or review Protocol Buffers and gRPC contracts, assessing schema evolution, generated code and mixed-version runtime behaviour. Use for proto changes, client upgrades and compatibility failures; do not expand into a whole-protocol overhaul just because ordinary business code calls gRPC. |
| [http-api-design](http-api-design/SKILL.md) | 0.1.1 | Design or review new and evolving HTTP endpoints, making inputs and outputs, permissions, errors, idempotency, pagination and compatibility windows explicit. Internal fixes under an established contract verify only the affected boundaries; do not rebuild product requirements out of REST preference. |
| [mysql-migration-safety](mysql-migration-safety/SKILL.md) | 0.1.1 | Design or review MySQL table, index, constraint, backfill and startup migrations; verify the actual version, application compatibility, locks, re-entrancy and failure recovery. Ordinary read-only queries do not start the migration procedure, and production SQL is never executed automatically. |
| [redis-patterns](redis-patterns/SKILL.md) | 0.1.1 | Design, implement or review Redis data models, TTL, cache consistency, locks, idempotency and client failure handling. Use for caching, sessions, counters, rate limiting and connection problems; pure SQL optimisation or configuration format edits without behaviour change do not trigger it automatically. |

### Front end and testing

| Package | Version | Purpose |
| --- | --- | --- |
| [vue3-development](vue3-development/SKILL.md) | 0.1.1 | Implement or review the state flow, async side effects and interaction states of Vue 3 components, stores and composables. Use for a defined front-end behaviour change; do not refactor the whole front end because a Vue keyword appears, and do not force migration of existing Options API code. |
| [vue-testing](vue-testing/SKILL.md) | 0.1.1 | Write, review or diagnose behaviour tests for Vue components, Pinia stores and composables, choosing real or stub boundaries and controlling async. Use for a concrete testing need; real layout, native browser events and end-to-end chains need browser-layer evidence. |
| [playwright-e2e](playwright-e2e/SKILL.md) | 0.1.1 | Use Playwright to verify critical user journeys, browser-specific behaviour or a local front-end/back-end chain, handling reliable waits, mock boundaries, parallel isolation and failure evidence. Do not grow a single-function test into E2E, and do not treat mocked APIs as verification of the real backend. |
| [pytest-patterns](pytest-patterns/SKILL.md) | 0.1.1 | Write, review and diagnose Python pytest cases, handling fixture lifecycle, parametrization, mocks, async and parallel isolation. Use for a defined testing task; do not convert every Python script to pytest, and do not install plugins automatically. |

### Environment, integration and delivery

| Package | Version | Purpose |
| --- | --- | --- |
| [docker-local-environment](docker-local-environment/SKILL.md) | 0.1.1 | Set up, diagnose or clean up local Docker/Compose environments for development and testing, managing dependency readiness, resources and parallel isolation. Production operations, remote Docker endpoints and release decisions are out of scope for this package. |
| [external-dependency-simulation](external-dependency-simulation/SKILL.md) | 0.1.1 | Design and verify local synthetic stubs for external HTTP, SDK or messaging calls, covering contract, state, failure and recovery. For isolated development and testing; does not prove end-to-end compatibility with real cloud or external services. |
| [jenkins-pipeline-jjb](jenkins-pipeline-jjb/SKILL.md) | 0.1.1 | Write or review JJB YAML, Pipelines, plugin compatibility and the Jenkins job state loop, verifying rendering, CPS, queue, cancellation and callbacks layer by layer; run test jobs only in an approved isolated local environment and never auto-publish to or modify a real Jenkins. Deployment strategy and traffic switching belong to deployment-patterns, GitLab webhook receiving to gitlab-webhook-local-git, image build and push to container-image-management, local Compose environments to docker-local-environment. |
| [deployment-patterns](deployment-patterns/SKILL.md) | 0.1.1 | Design or review artefact deployment, blue/green, rolling and canary cutover, health gates and rollback state, and rehearse them in an authorised local synthetic environment. Use for explicit deployment strategy or script changes; does not obtain production execution rights and does not expand into unrelated cluster building. |
| [gitlab-webhook-local-git](gitlab-webhook-local-git/SKILL.md) | 0.1.1 | Design, review and synthetically verify GitLab webhook authentication, event selection, retries and out-of-order delivery, plus approved isolated local Git protocol tests. Does not register real hooks, open external tunnels, operate on repositories at real domains, or write to business repositories. |
| [ldap-rbac](ldap-rbac/SKILL.md) | 0.1.1 | Design, review and synthetically verify LDAP login, directory sync, group-to-role mapping, API authorisation and revocation. Use for bind/search, identity uniqueness and stale-session invalidation problems. It obtains no credentials, queries no real directory and does not change existing permission categories on its own. |
| [cloud-api-integration](cloud-api-integration/SKILL.md) | 0.1.1 | Design or test cloud provider HTTP/SDK client boundaries, pagination, rate-limit retries, async operation state and resource normalisation. Use for wrapping an established API set and local synthetic verification; does not perform real cloud discovery, tests or operations, and does not automatically replace existing direct calls with an SDK. |
| [container-image-management](container-image-management/SKILL.md) | 0.1.2 | Plan, execute or review container image builds, cross-registry sync, Harbor uploads, multi-platform manifest list verification and image retention cleanup. Use for artefact identity and distribution tasks; does not cover business deployment traffic switching, local Compose failures or the identically named Harbor benchmarking tool. |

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
