# Third-Party Sources and License Notices

Original content in this library is released under the root [LICENSE](LICENSE) (MIT). The table below lists the third-party skills and official materials that were read and adapted or consulted while writing each package. All are pinned-version files from public repositories; what was borrowed is method organisation and decision framing, not upstream scripts or service implementations. Adaptation notes live in the package records below and, for Apache-2.0 sources, in the package `NOTICE.md`. The full license text of each source is kept at the package root as `LICENSE-<source abbreviation>.txt` (for example `LICENSE-EC.txt`), byte-identical to the upstream pinned version. This notice does not replace the per-package license files.

| Source | Upstream file (pinned version) | Repository | License | Used by |
| --- | --- | --- | --- | --- |
| SP01 | [using-superpowers](https://github.com/obra/superpowers/blob/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/using-superpowers/SKILL.md) | obra/superpowers | MIT | role-bootstrap |
| SP02 | [writing-plans](https://github.com/obra/superpowers/blob/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/writing-plans/SKILL.md) | obra/superpowers | MIT | estimation, plan-design |
| PB01 | [protobuf](https://github.com/bufbuild/claude-plugins/blob/c4766e5fff1b52283f38bd61122103efe58c60fd/plugins/protobuf/skills/protobuf/SKILL.md) | bufbuild/claude-plugins | Apache-2.0 | grpc-proto-contract |
| GH02 | [protobuf-grpc-api-review](https://github.com/github/awesome-copilot/blob/7cce7cfb4b61196c36d7e8eb8475ae84b356b126/skills/protobuf-grpc-api-review/SKILL.md) | github/awesome-copilot | MIT | grpc-proto-contract |
| MT02 | [handoff](https://github.com/mattpocock/skills/blob/b0618bc436ad893b3c5e84e55fba86586d34a404/skills/productivity/handoff/SKILL.md) | mattpocock/skills | MIT | context-handoff, session-takeover, user-workbench |
| CX01 | [filesystem-context](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/58b55a8921758d13453b440704fb1b5b208c0b0e/skills/filesystem-context/SKILL.md) | muratcankoylan/Agent-Skills-for-Context-Engineering | MIT | ai-workspace-governance, archive-maintenance, context-handoff, session-takeover, user-workbench, project-context |
| CX02 | [context-compression](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/58b55a8921758d13453b440704fb1b5b208c0b0e/skills/context-compression/SKILL.md) | muratcankoylan/Agent-Skills-for-Context-Engineering | MIT | context-handoff, session-takeover, user-workbench |
| EC12 | [strategic-compact](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/strategic-compact/SKILL.md) | affaan-m/ECC | MIT | context-handoff, session-takeover, user-workbench |
| AN01 | [skill-creator](https://github.com/anthropics/skills/blob/683bc88e56f3e09ba94f7055977f3d3aa499f202/skills/skill-creator/SKILL.md) | anthropics/skills | Apache-2.0 (package-level) | skill-maintenance |
| EC02 | [cost-aware-llm-pipeline](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/cost-aware-llm-pipeline/SKILL.md) | affaan-m/ECC | MIT | estimation |
| SP03 | [dispatching-parallel-agents](https://github.com/obra/superpowers/blob/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/dispatching-parallel-agents/SKILL.md) | obra/superpowers | MIT | subtask-dispatch |
| SP04 | [executing-plans](https://github.com/obra/superpowers/blob/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/executing-plans/SKILL.md) | obra/superpowers | MIT | task-implementation |
| GS01 | [plan-eng-review](https://github.com/garrytan/gstack/blob/c7edf46bcf6e8d1ccd2f58ffb0800a4e8119e805/plan-eng-review/SKILL.md); [review sections](https://github.com/garrytan/gstack/blob/c7edf46bcf6e8d1ccd2f58ffb0800a4e8119e805/plan-eng-review/sections/review-sections.md) | garrytan/gstack | MIT | plan-review, design-review |
| EC01 | [security-review](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/security-review/SKILL.md) | affaan-m/ECC | MIT | gitlab-webhook-local-git, ldap-rbac, code-security-review |
| AD01 | [code-review-and-quality](https://github.com/addyosmani/agent-skills/blob/1401c8b8030e023baeebb31781a6653fe8e93026/skills/code-review-and-quality/SKILL.md) | addyosmani/agent-skills | MIT | ai-trace-audit |
| MT01 | [code-review](https://github.com/mattpocock/skills/blob/b0618bc436ad893b3c5e84e55fba86586d34a404/skills/engineering/code-review/SKILL.md) | mattpocock/skills | MIT | change-review |
| VL01 | [triage](https://github.com/vercel-labs/skills/blob/e878c4502674f84094dc27b5ad94ddaf64f22551/.factory/workflows/triage/skills/triage/SKILL.md); [workflow](https://github.com/vercel-labs/skills/blob/e878c4502674f84094dc27b5ad94ddaf64f22551/.factory/workflows/triage/workflow.md) | vercel-labs/skills | MIT | change-review |
| HM01 | [systematic-debugging](https://github.com/NousResearch/hermes-agent/blob/25a71a744cb9ef06950a91638e6229b4f808d461/skills/software-development/systematic-debugging/SKILL.md) | NousResearch/hermes-agent (upstream notes adaptation from obra/superpowers) | MIT | systematic-diagnosis |
| SP05 | [test-driven-development](https://github.com/obra/superpowers/blob/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/test-driven-development/SKILL.md) | obra/superpowers | MIT | test-strategy |
| SP06 | [verification-before-completion](https://github.com/obra/superpowers/blob/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/verification-before-completion/SKILL.md) | obra/superpowers | MIT | release-readiness, test-strategy, verification-gate |
| EC10 | [deployment-patterns](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/deployment-patterns/SKILL.md) | affaan-m/ECC | MIT | deployment-patterns, jenkins-pipeline-jjb, release-readiness |
| GH01 | [documentation-writer](https://github.com/github/awesome-copilot/blob/7cce7cfb4b61196c36d7e8eb8475ae84b356b126/skills/documentation-writer/SKILL.md) | github/awesome-copilot | MIT | documentation-authoring |
| EC03 | [coding-standards](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/coding-standards/SKILL.md) | affaan-m/ECC | MIT | coding-conventions |
| EC04 | [golang-patterns](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/golang-patterns/SKILL.md) | affaan-m/ECC | MIT | go-patterns |
| EC05 | [golang-testing](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/golang-testing/SKILL.md) | affaan-m/ECC | MIT | go-testing |
| EC06 | [api-design](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/api-design/SKILL.md) | affaan-m/ECC | MIT | cloud-api-integration, gitlab-webhook-local-git, http-api-design |
| EC07 | [database-migrations](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/database-migrations/SKILL.md) | affaan-m/ECC | MIT | mysql-migration-safety |
| VUE01 | [vue-best-practices](https://github.com/vuejs-ai/skills/blob/c9d355ff23f654309dd02006be671859df0a134c/skills/vue-best-practices/SKILL.md) | vuejs-ai/skills | MIT | vue3-development |
| VUE02 | [vue-testing-best-practices](https://github.com/vuejs-ai/skills/blob/c9d355ff23f654309dd02006be671859df0a134c/skills/vue-testing-best-practices/SKILL.md) | vuejs-ai/skills | MIT | vue-testing |
| GH03 | [unit-test-vue-pinia](https://github.com/github/awesome-copilot/blob/7cce7cfb4b61196c36d7e8eb8475ae84b356b126/skills/unit-test-vue-pinia/SKILL.md) | github/awesome-copilot | MIT | vue-testing |
| AN02 | [webapp-testing](https://github.com/anthropics/skills/blob/683bc88e56f3e09ba94f7055977f3d3aa499f202/skills/webapp-testing/SKILL.md) | anthropics/skills | Apache-2.0 (package-level) | playwright-e2e |
| WS01 | [e2e-testing-patterns](https://github.com/wshobson/agents/blob/46891e7e60da0e52baf1050b7b6391b64e84c6d9/plugins/developer-essentials/skills/e2e-testing-patterns/SKILL.md) | wshobson/agents | MIT | playwright-e2e |
| EC08 | [python-testing](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/python-testing/SKILL.md) | affaan-m/ECC | MIT | pytest-patterns |
| EC09 | [docker-patterns](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/docker-patterns/SKILL.md) | affaan-m/ECC | MIT | container-image-management, docker-local-environment, external-dependency-simulation |
| EC11 | [api-connector-builder](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/api-connector-builder/SKILL.md) | affaan-m/ECC | MIT | cloud-api-integration, external-dependency-simulation, gitlab-webhook-local-git |
| RD01 | [redis-core](https://github.com/redis/agent-skills/blob/a84871d065f398fed55e1633f66b66f731eb4e2b/skills/redis-core/SKILL.md) | redis/agent-skills | MIT | redis-patterns |
| RD02 | [redis-connections](https://github.com/redis/agent-skills/blob/a84871d065f398fed55e1633f66b66f731eb4e2b/skills/redis-connections/SKILL.md) | redis/agent-skills | MIT | redis-patterns |
| WS02 | [deployment-pipeline-design](https://github.com/wshobson/agents/blob/46891e7e60da0e52baf1050b7b6391b64e84c6d9/plugins/cicd-automation/skills/deployment-pipeline-design/SKILL.md) | wshobson/agents | MIT | deployment-patterns, jenkins-pipeline-jjb |
| WS03 | [auth-implementation-patterns](https://github.com/wshobson/agents/blob/46891e7e60da0e52baf1050b7b6391b64e84c6d9/plugins/developer-essentials/skills/auth-implementation-patterns/SKILL.md) | wshobson/agents | MIT | ldap-rbac |
| WS04 | [incident-runbook-templates](https://github.com/wshobson/agents/blob/46891e7e60da0e52baf1050b7b6391b64e84c6d9/plugins/incident-response/skills/incident-runbook-templates/SKILL.md) | wshobson/agents | MIT | systematic-diagnosis |
| AD02 | [security-and-hardening](https://github.com/addyosmani/agent-skills/blob/1401c8b8030e023baeebb31781a6653fe8e93026/skills/security-and-hardening/SKILL.md) | addyosmani/agent-skills | MIT | systematic-diagnosis |
| DX01 | [buildx imagetools create](https://github.com/docker/buildx/blob/2b1e4d8995b3cf35e3ee9d86e913e4a687f8b2bd/docs/reference/buildx_imagetools_create.md), [inspect](https://github.com/docker/buildx/blob/2b1e4d8995b3cf35e3ee9d86e913e4a687f8b2bd/docs/reference/buildx_imagetools_inspect.md), [create.go](https://github.com/docker/buildx/blob/2b1e4d8995b3cf35e3ee9d86e913e4a687f8b2bd/util/imagetools/create.go) | docker/buildx (official technical material; verified command and copy semantics) | Apache-2.0 | container-image-management |
| HB01 | [API v2.0 swagger](https://github.com/goharbor/harbor/blob/4d425b805f318eb8dfe621842c02bef8dc0c0959/api/v2.0/swagger.yaml) | goharbor/harbor (official technical material; verified query and delete operations) | Apache-2.0 | container-image-management |

## Official material used for fact-checking only

The following official documentation was used only to verify technical semantics. Packages contain independent methods and short factual paraphrases; no documentation body is redistributed, and copyright stays with the respective owners: MySQL 8.4 Reference Manual (Oracle), Redis command documentation, protobuf.dev and grpc.io guides, GitLab documentation, Jenkins and Jenkins Job Builder documentation, Microsoft Learn (Azure ARM), IETF RFC 4513/4514/4515, Docker and Harbor documentation. Specific pages and read dates are recorded in the relevant package reference files.

## Package records

These records document provenance, including earlier adaptations. Current responsibilities and file locations are defined by the linked entries.

### ai-trace-audit

[Current method](ai-trace-audit/SKILL.md)

1. Pinned source: [AD01 code-review-and-quality](https://github.com/addyosmani/agent-skills/blob/1401c8b8030e023baeebb31781a6653fe8e93026/skills/code-review-and-quality/SKILL.md).
2. Borrowed only the Context -> review axes -> Verification -> Verdict organisation and the distinction between evidence and preference; semantic traces, fact checking, false-positive rules and the read-only boundary are own-authored for this package.
   Dropped mutating reviewed code, Git operations, mandatory model combinations and unrelated cleanup; correctness is not inferred from star counts.
3. License: shipped with the package as [LICENSE-AD.txt](ai-trace-audit/LICENSE-AD.txt) (AD, MIT). Copy the license file along when copying this package alone.

### ai-workspace-governance

[Current method](ai-workspace-governance/SKILL.md)

1. Pinned source: [CX01 filesystem-context](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/58b55a8921758d13453b440704fb1b5b208c0b0e/skills/filesystem-context/SKILL.md), sections `Core Concepts`, `The Static vs Dynamic Context Trade-off` and `Gotchas`.
2. Adopted locating material along a short entry, externalised originals with pointers and detection of stale references. Own-authored and pending behaviour verification: the canonical layout, the material classes, selective policy-change memory, the separation of responsibility from tool, the single archive root and acceptance-owner close-out.
   Stage commitments, the Q/N/P/E workbench and handover entries are own-authored. Dropped unlimited storage, full re-reads every turn, self-modifying instructions, cleanup by age and append-only writes as a concurrency answer.
3. License: shipped with the package as [LICENSE-CX.txt](ai-workspace-governance/LICENSE-CX.txt) (CX, MIT). Copy the license file along when copying this package alone.

### archive-maintenance

[Current method](archive-maintenance/SKILL.md)

1. Pinned source: [CX01 filesystem-context](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/58b55a8921758d13453b440704fb1b5b208c0b0e/skills/filesystem-context/SKILL.md), sections `Core Concepts`, `The Static vs Dynamic Context Trade-off`, `Pattern 1` and `Gotchas`.
2. Adopted externalised originals, short pointers, targeted retrieval and staleness classification; lifecycle, permission boundaries, manifest format and the verifier are own-authored for this package.
   Dropped default automatic cleanup by age/count.
3. License: shipped with the package as [LICENSE-CX.txt](archive-maintenance/LICENSE-CX.txt) (CX, MIT). Copy the license file along when copying this package alone.

### branch-lifecycle

[Current method](branch-lifecycle/SKILL.md)

1. No directly adopted external source; this package is own-authored.
2. The parameterised ref/worktree lifecycle, integration mapping and safety decisions are own-authored, pending host behaviour verification.
   Branch names, topology, deadlines and register states are project inputs; handover and material retention remain in their named packages.
3. No third-party license file is required; the root [LICENSE](LICENSE) applies.
   See the table above.

### change-review

[Current method](change-review/SKILL.md)

1. Pinned source: [MT01 code-review](https://github.com/mattpocock/skills/blob/b0618bc436ad893b3c5e84e55fba86586d34a404/skills/engineering/code-review/SKILL.md);
   [VL01 triage](https://github.com/vercel-labs/skills/blob/e878c4502674f84094dc27b5ad94ddaf64f22551/.factory/workflows/triage/skills/triage/SKILL.md)
   and its [workflow](https://github.com/vercel-labs/skills/blob/e878c4502674f84094dc27b5ad94ddaf64f22551/.factory/workflows/triage/workflow.md).
2. Adopted the specification/standards split, project standards first, and smells as heuristics; the candidate script, missing branches, evidence invalidation and templates are own-authored for this package.
   Dropped the fixed HEAD diff, mandatory tracker and mandatory parallel subtasks. On upgrade, re-verify the adopted scope; script changes require rerunning the synthetic boundary cases.
   From VL01, adopted the fix-claim criteria, regression-evidence validity, candidate-supplied text as untrusted evidence and the issue-matching standard;
   dropped its GitHub action bindings, labels, mentions, comment format and length limits, and the quiet-exit publishing policy.
3. License: shipped with the package as [LICENSE-MT.txt](change-review/LICENSE-MT.txt) (MT, MIT) and [LICENSE-VL.txt](change-review/LICENSE-VL.txt) (VL, MIT).
   Copy the license files along when copying this package alone.

### cloud-api-integration

[Current method](cloud-api-integration/SKILL.md)

1. Pinned sources: [EC11 api-connector-builder](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/api-connector-builder/SKILL.md), [EC06 api-design](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/api-design/SKILL.md); the Azure async summary is checked against the [ARM official documentation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/async-operations) (read 2026-10-09); specific providers/APIs follow the input version.
2. From EC11, adopted existing-pattern-first, narrow interfaces, and the transport/mapping/registration/test loop; from EC06, the method/response/error, pagination and compatibility topics. Cloud identity, signing, retry/polling and completeness methods are own-authored for this package, with no full attribution for idempotency specifics.
   Dropped the mandatory reading of a fixed number of similar components. After adding a provider or version, re-verify the actual call contract and synthetic counter examples; do not expand permissions based on historical collection success.
3. License: shipped with the package as [LICENSE-EC.txt](cloud-api-integration/LICENSE-EC.txt) (EC, MIT). Copy the license file along when copying this package alone.

### code-security-review

[Current method](code-security-review/SKILL.md)

1. Pinned source: [EC01 security-review](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/security-review/SKILL.md).
2. Adapted the input, authentication/authorisation, data output and negative-test checklists;
   authoritative outputs, machine-use restrictions, the identity source chain and review evidence boundaries are own-authored for this package.
   Dropped mandatory env/Supabase, uniform Strict cookies, automatic audit fix/upgrade/Git writes and unrelated on-chain examples.
3. License: shipped with the package as [LICENSE-EC.txt](code-security-review/LICENSE-EC.txt) (EC, MIT).
   Copy the license file along when copying this package alone.

### coding-conventions

[Current method](coding-conventions/SKILL.md)

1. Pinned source: [EC03 coding-standards](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/coding-standards/SKILL.md).
2. Adopted KISS/YAGNI, readable naming and comments that explain why; preserving error causes, cancellation, language differences, exceptions and project-configuration-first are own-authored for this package.
   Dropped always-immutable rules, fixed function length/nesting limits, automatic repository-wide reformatting and introducing tools. Concrete language/version facts are supplied by the project.
3. License: shipped with the package as [LICENSE-EC.txt](coding-conventions/LICENSE-EC.txt) (EC, MIT). Copy the license file along when copying this package alone.

### container-image-management

[Current method](container-image-management/SKILL.md)

1. Pinned source: [EC09 docker-patterns](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/docker-patterns/SKILL.md); Docker/Harbor/OCI technical facts are verified against [Technical sources](container-image-management/references/technical-sources.md).
2. Adopted the scenario-check and counter-example organisation; image state, cross-registry integrity and recovery methods are own-authored for this package.
   Dropped any deployment, installation or cleanup authorisation from the source.
3. License: shipped with the package as [LICENSE-EC.txt](container-image-management/LICENSE-EC.txt) (EC, MIT), [LICENSE-DX.txt](container-image-management/LICENSE-DX.txt) (Docker Buildx, Apache-2.0), [LICENSE-HB.txt](container-image-management/LICENSE-HB.txt) (Harbor, Apache-2.0); modification notes in [NOTICE.md](container-image-management/NOTICE.md). Copy the license files along when copying this package alone.

### context-budget

[Current method](context-budget/SKILL.md)

1. No directly adopted external source; this package uses host measurements to assess context pressure.
2. Wording and decision flow are own-authored, pending host behaviour verification; general context-budgeting ideas inform the policy.
   No scripts, hooks, absolute window sizes or host-specific guarantees are included. Checkpoint saving remains in context-handoff. Recovery belongs to session-takeover.
3. No third-party license file is required; the root [LICENSE](LICENSE) applies.

### context-handoff

[Current method](context-handoff/SKILL.md)

1. Pinned sources: [MT02 handoff](https://github.com/mattpocock/skills/blob/b0618bc436ad893b3c5e84e55fba86586d34a404/skills/productivity/handoff/SKILL.md), [CX01 filesystem-context](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/58b55a8921758d13453b440704fb1b5b208c0b0e/skills/filesystem-context/SKILL.md), [CX02 context-compression](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/58b55a8921758d13453b440704fb1b5b208c0b0e/skills/context-compression/SKILL.md), [EC12 strategic-compact](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/strategic-compact/SKILL.md).
2. Adopted short-entry deduplication, on-demand externalised reading, the intent/files/decisions/status/next-step structure and saving at phase boundaries; authorisation, write permission, in-flight occupancy, the user workbench and failure layering are own-authored for this package.
   Stage commitments, the Q/N/P/E workbench and handover entries are own-authored.
   Dropped temp-directory-only storage, auto-compaction/hooks, fixed thresholds, savings ratios and upstream host liveness assertions.
3. License: shipped with the package as [LICENSE-MT.txt](context-handoff/LICENSE-MT.txt) (MT, MIT), [LICENSE-CX.txt](context-handoff/LICENSE-CX.txt) (CX, MIT), [LICENSE-EC.txt](context-handoff/LICENSE-EC.txt) (EC, MIT). Copy the license files along when copying this package alone.

### deployment-patterns

[Current method](deployment-patterns/SKILL.md)

1. Pinned sources: [EC10 deployment-patterns](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/deployment-patterns/SKILL.md), [WS02 deployment-pipeline-design](https://github.com/wshobson/agents/blob/46891e7e60da0e52baf1050b7b6391b64e84c6d9/plugins/cicd-automation/skills/deployment-pipeline-design/SKILL.md) (WS02 entry file only; its references were not read).
2. From EC10 adopted the strategy comparison, health and recovery checklists; from WS02 adopted inputs/outputs, stage gates, and health and data-compatibility questions.
   State handling and the local synthetic scenario are own-authored for this package and not attributed to JJB or any specific plugin implementation.
   Dropped default rolling, zero-downtime/instant-rollback guarantees and production commands. Re-verify affected paths after strategy, topology or schema contract changes.
3. License: shipped with the package as [LICENSE-EC.txt](deployment-patterns/LICENSE-EC.txt) (EC, MIT), [LICENSE-WS.txt](deployment-patterns/LICENSE-WS.txt) (WS, MIT). Copy the license files along when copying this package alone.

### design-review

[Current method](design-review/SKILL.md)

Adapted the method from [plan-review](#plan-review) (GS01). When explicitly asked to independently review a detailed design, check implementation and recovery against the approved proposal. Use plan-review for outlines and change-review for code. The original source pins and adaptation history are listed with the parent package. Retain the inherited license files below.

[LICENSE-GS.txt](design-review/LICENSE-GS.txt)

### docker-local-environment

[Current method](docker-local-environment/SKILL.md)

1. Pinned source: [EC09 docker-patterns](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/docker-patterns/SKILL.md).
2. Referenced networks, volumes, loopback ports, readiness and container limits; the resource manifest, ownership, node isolation and diagnostic method are own-authored for this package.
   Dropped plugin installation, real credential injection, global prune and production commands.
3. License: shipped with the package as [LICENSE-EC.txt](docker-local-environment/LICENSE-EC.txt) (EC, MIT). Copy the license file along when copying this package alone.

### documentation-authoring

[Current method](documentation-authoring/SKILL.md)

1. Pinned source: [GH01 documentation-writer](https://github.com/github/awesome-copilot/blob/7cce7cfb4b61196c36d7e8eb8475ae84b356b126/skills/documentation-writer/SKILL.md).
2. Adopted the four Diátaxis reader purposes and structure-before-prose; fact tracing, version conflicts, synthetic examples, format checks and preserving entry points are own-authored for this package.
   The document set and agent-document rules are own-authored, informed by public conventions
   (BLUF and the Minto pyramid, narrative memos, design docs and RFCs, MADR, Keep a Changelog, AGENTS.md practice); no text is copied.
   Dropped re-asking for already known inputs every time, separate outline approval for every document, and a blanket ban on public fact-checking. Project facts and fixed layouts come from the project documentation conventions.
3. License: shipped with the package as [LICENSE-GH.txt](documentation-authoring/LICENSE-GH.txt) (GH, MIT). Copy the license file along when copying this package alone.

### estimation

[Current method](estimation/SKILL.md)

1. Pinned sources: [SP02 writing-plans](https://github.com/obra/superpowers/blob/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/writing-plans/SKILL.md), [EC02 cost-aware-llm-pipeline](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/cost-aware-llm-pipeline/SKILL.md).
2. SP02 lends task boundaries with explicit files/interfaces that are independently acceptable; EC02 lends per-task routing, accumulated ledger and transient-retry classification. Critical path, constrained parallelism, ranges and takeover reconciliation are own-authored for this package.
   Dropped commits/worktrees, fixed step sizes, fixed models and prices, character thresholds and automatic termination on budget exhaustion.
3. License: shipped with the package as [LICENSE-SP.txt](estimation/LICENSE-SP.txt) (SP, MIT) and [LICENSE-EC.txt](estimation/LICENSE-EC.txt) (EC, MIT). Copy the license files along when copying this package alone.

### external-dependency-simulation

[Current method](external-dependency-simulation/SKILL.md)

1. Pinned sources: [EC09 docker-patterns](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/docker-patterns/SKILL.md), [EC11 api-connector-builder](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/api-connector-builder/SKILL.md).
2. EC09 provides the isolated environment reference; EC11 provides the narrow call surface and transport layering. Stub selection, the state machine, independent contracts, unknown-request rejection and the difference table are own-authored for this package.
   Nothing is attributed to unread appendix pages. Dropped the real API examples and uniform coverage requirements.
3. License: shipped with the package as [LICENSE-EC.txt](external-dependency-simulation/LICENSE-EC.txt) (EC, MIT). Copy the license file along when copying this package alone.

### gitlab-webhook-local-git

[Current method](gitlab-webhook-local-git/SKILL.md)

1. Pinned sources: [EC11 api-connector-builder](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/api-connector-builder/SKILL.md), [EC06 api-design](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/api-design/SKILL.md), [EC01 security-review](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/security-review/SKILL.md).
2. Adopted narrow interfaces, validation and trust boundaries; GitLab authentication/events, local admission and the state machine are own-authored for this package and verified against official links per topic. Official documentation is used only for short official fact checks and is not relabelled MIT.
   Dropped mandatory platforms, env, global administrator bypass and automatic dependency/Git actions.
3. License: shipped with the package as [LICENSE-EC.txt](gitlab-webhook-local-git/LICENSE-EC.txt) (EC, MIT). Copy the license file along when copying this package alone.

### go-patterns

[Current method](go-patterns/SKILL.md)

1. Pinned source: [EC04 golang-patterns](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/golang-patterns/SKILL.md).
2. Adopted small interfaces, error wrapping, cancellation and simple design; resource owners, waiting, minimum version and failure branches are rewritten for this package.
   Dropped fixed directory layouts, one-size-fits-all interface/return-type rules, automatic dependency changes and worker/pool examples with unclosed ownership. When updating the language or dependencies, re-verify the related APIs and examples.
3. License: shipped with the package as [LICENSE-EC.txt](go-patterns/LICENSE-EC.txt) (EC, MIT). Copy the license file along when copying this package alone.

### go-testing

[Current method](go-testing/SKILL.md)

1. Pinned source: [EC05 golang-testing](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/golang-testing/SKILL.md).
2. Adopted table-driven tests, cleanup, httptest and the race/fuzz/benchmark layering; isolation, clock/time zone, result summary and detection-power boundaries are own-authored for this package.
   Dropped fixed coverage targets, mandatory red-green for every case, automatic golden updates and assertion-free examples. Before upgrading testing APIs, verify the minimum toolchain.
3. License: shipped with the package as [LICENSE-EC.txt](go-testing/LICENSE-EC.txt) (EC, MIT). Copy the license file along when copying this package alone.

### grpc-proto-contract

[Current method](grpc-proto-contract/SKILL.md)

1. Pinned sources: PB01 [protobuf entry](https://github.com/bufbuild/claude-plugins/blob/c4766e5fff1b52283f38bd61122103efe58c60fd/plugins/protobuf/skills/protobuf/SKILL.md), [evolution best practices](https://github.com/bufbuild/claude-plugins/blob/c4766e5fff1b52283f38bd61122103efe58c60fd/plugins/protobuf/skills/protobuf/references/best_practices.md); GH02 [protobuf-grpc-api-review entry](https://github.com/github/awesome-copilot/blob/7cce7cfb4b61196c36d7e8eb8475ae84b356b126/skills/protobuf-grpc-api-review/SKILL.md), [compatibility](https://github.com/github/awesome-copilot/blob/7cce7cfb4b61196c36d7e8eb8475ae84b356b126/skills/protobuf-grpc-api-review/references/protobuf-compatibility.md), [runtime](https://github.com/github/awesome-copilot/blob/7cce7cfb4b61196c36d7e8eb8475ae84b356b126/skills/protobuf-grpc-api-review/references/grpc-contract-review.md).
2. Adopted the match-existing-style approach, evolution checks, the four dimensions and the mixed-version method, reorganised; generation scope, identity trust and failure evidence methods are own-authored for this package, and the topic pages cite official semantics.
   Dropped mandatory new tools/new validation on every field and "adding to a oneof is unconditionally safe".
3. License: shipped with the package as [LICENSE-PB.txt](grpc-proto-contract/LICENSE-PB.txt) (PB, Apache-2.0) and [LICENSE-GH.txt](grpc-proto-contract/LICENSE-GH.txt) (GH, MIT); modification notes in [NOTICE.md](grpc-proto-contract/NOTICE.md). Copy the license files along when copying this package alone. Each part is governed by its own license; there is no single unified license statement.

### guided-evidence-collection

[Current method](guided-evidence-collection/SKILL.md)

1. No pinned external source; distilled from a consuming project's practice, with project facts generalised to project input.
2. All material is own-authored, pending behaviour verification. Dropped project names, specific systems and fields, and role contracts.
3. No third-party license file; the library license in the root [LICENSE](LICENSE) applies.

### http-api-design

[Current method](http-api-design/SKILL.md)

1. Pinned source: [EC06 api-design](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/api-design/SKILL.md).
2. Adopted the method/status, error, pagination and compatibility framework; idempotency key scope/fingerprint/atomic race/expiry, pagination change gaps and field permissions are own-authored for this package, and the upstream is not recorded as a complete source for idempotency keys.
   Dropped the mandatory new envelope, URL version restructuring, fixed quotas and generalisations such as "adding a field is always compatible".
3. License: shipped with the package as [LICENSE-EC.txt](http-api-design/LICENSE-EC.txt) (EC, MIT). Copy the license file along when copying this package alone.

### jenkins-pipeline-jjb

[Current method](jenkins-pipeline-jjb/SKILL.md)

1. Pinned sources: [WS02 deployment-pipeline-design](https://github.com/wshobson/agents/blob/46891e7e60da0e52baf1050b7b6391b64e84c6d9/plugins/cicd-automation/skills/deployment-pipeline-design/SKILL.md), [EC10 deployment-patterns](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/deployment-patterns/SKILL.md).
2. Adopted inputs/outputs, stage dependencies and the health/failure framework; the JJB/CPS/state-machine specifics are own-authored for this package and checked against the linked official material; the upstream is not claimed to provide a complete JJB package.
   Dropped fixed gates, deployment commands, credentials, default platforms and timeouts. Re-verify against actual versions when updating.
3. License: shipped with the package as [LICENSE-WS.txt](jenkins-pipeline-jjb/LICENSE-WS.txt) (WS, MIT), [LICENSE-EC.txt](jenkins-pipeline-jjb/LICENSE-EC.txt) (EC, MIT). Copy the license files along when copying this package alone.

### ldap-rbac

[Current method](ldap-rbac/SKILL.md)

1. Pinned sources: [WS03 auth-implementation-patterns](https://github.com/wshobson/agents/blob/46891e7e60da0e52baf1050b7b6391b64e84c6d9/plugins/developer-essentials/skills/auth-implementation-patterns/SKILL.md) and its [details](https://github.com/wshobson/agents/blob/46891e7e60da0e52baf1050b7b6391b64e84c6d9/plugins/developer-essentials/skills/auth-implementation-patterns/references/details.md), [EC01 security-review](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/security-review/SKILL.md).
2. From WS03, adopted separation of authentication/authorisation, permission checks and session revocation; from EC01, trust boundaries and negative verification. LDAP, sync completeness, scope and revocation timing are own-authored for this package; topic RFCs are used only to verify short facts, and no example implementation is copied.
   Dropped URL tokens, default admin allow-all, fixed token lifetimes and imposed OAuth/MFA/multi-tenancy.
3. License: shipped with the package as [LICENSE-WS.txt](ldap-rbac/LICENSE-WS.txt) (WS, MIT), [LICENSE-EC.txt](ldap-rbac/LICENSE-EC.txt) (EC, MIT). Copy the license files along when copying this package alone.

### mysql-migration-safety

[Current method](mysql-migration-safety/SKILL.md)

1. Pinned source: [EC07 database-migrations](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/database-migrations/SKILL.md); MySQL fact check in [official 8.4 sections](mysql-migration-safety/references/ddl-and-locks.md#official-fact-check).
2. Adopted only the expand/contract, batching and recovery organisation; the MySQL-specific content is own-authored for this package, no official manual text is copied, and Oracle material is not relabelled MIT.
   Dropped production data copies, PG syntax, universal rollback and automatic version forcing. Re-verify the relevant algorithms/limits on version upgrades or schema changes.
3. License: shipped with the package as [LICENSE-EC.txt](mysql-migration-safety/LICENSE-EC.txt) (EC, MIT). Copy the license file along when copying this package alone.

### plan-design

[Current method](plan-design/SKILL.md)

1. Pinned source: [SP02 writing-plans](https://github.com/obra/superpowers/blob/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/writing-plans/SKILL.md).
2. Adapted exact files/interfaces, independent acceptance granularity and requirement cross-check; source tracking, single detailed design, proposal boundary, authorisation continuation and budget contract are own-authored for this package.
   Dropped fixed paths, step-by-step commits, worktrees, TDD everywhere and mandatory second approval.
3. License: shipped with the package as [LICENSE-SP.txt](plan-design/LICENSE-SP.txt) (SP, MIT). Copy the license file along when copying this package alone.

### plan-outline

[Current method](plan-outline/SKILL.md)

1. No directly adopted external source; the proposal method and transferred requirements format are library-authored.
2. Own-authored overall-direction and boundary method; the requirements format preserves decision-first presentation and verbatim request provenance.
   General design-doc, RFC and decision-record conventions inform the format; no external text is copied.
   Detailed implementation planning, execution tracking and host-specific governance are excluded.
3. No third-party license file is required; the root [LICENSE](LICENSE) applies.

### plan-review

[Current method](plan-review/SKILL.md)

1. Pinned source: [GS01 plan-eng-review](https://github.com/garrytan/gstack/blob/c7edf46bcf6e8d1ccd2f58ffb0800a4e8119e805/plan-eng-review/SKILL.md) and the same version's [review sections page](https://github.com/garrytan/gstack/blob/c7edf46bcf6e8d1ccd2f58ffb0800a4e8119e805/plan-eng-review/sections/review-sections.md), sections Scope Challenge, Architecture, Code quality, Test, Performance.
2. Adopted the scope challenge and the four-dimension structure; two-state evidence, sole writer, version pinning and recovery are own-authored for this package.
   Dropped telemetry, brain, startup scripts, per-issue voting, the fixed-section-count flow, promotional figures and automatic write-back to the plan.
3. License: shipped with the package as [LICENSE-GS.txt](plan-review/LICENSE-GS.txt) (GS, MIT).
   Copy the license file along when copying this package alone.

### playwright-e2e

[Current method](playwright-e2e/SKILL.md)

1. Pinned sources: [AN02 webapp-testing](https://github.com/anthropics/skills/blob/683bc88e56f3e09ba94f7055977f3d3aa499f202/skills/webapp-testing/SKILL.md), [WS01 e2e-testing-patterns](https://github.com/wshobson/agents/blob/46891e7e60da0e52baf1050b7b6391b64e84c6d9/plugins/developer-essentials/skills/e2e-testing-patterns/SKILL.md) and its [details](https://github.com/wshobson/agents/blob/46891e7e60da0e52baf1050b7b6391b64e84c6d9/plugins/developer-essentials/skills/e2e-testing-patterns/references/details.md).
2. From AN02, adopted the static/dynamic and service-lifecycle triage and rendered-DOM reconnaissance, changed to triage by existing Node capability;
   from WS01, adopted critical journeys, fixture/POM, waiting for the response before the action, and the sharding concept.
   Isolation/crash recovery and the core API example are own-authored for this package.
   Dropped mandatory Python, networkidle as a universal condition, fixed sleeps, fixed retries, shared identities,
   secrets in default environment variables, per-project shard configuration and install commands.
3. License: shipped with the package as [LICENSE-AN.txt](playwright-e2e/LICENSE-AN.txt) (AN, Apache-2.0), [LICENSE-WS.txt](playwright-e2e/LICENSE-WS.txt) (WS, MIT), with modification notes in [NOTICE.md](playwright-e2e/NOTICE.md). Copy the license files along when copying this package alone.

### project-context

[Current method](project-context/SKILL.md)

1. Pinned source: [CX01 filesystem-context](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/58b55a8921758d13453b440704fb1b5b208c0b0e/skills/filesystem-context/SKILL.md).
2. Adopted the missing/under-fetched/over-fetched/scattered classification, dynamic retrieval, stale pointers and scoped search; authority conflicts and recovery verification are own-authored for this package.
   Dropped fixed token thresholds, permanent storage of all tool output, self-modified preferences, fixed directories and full re-reading every turn; instances do not become new project facts.
3. License: shipped with the package as [LICENSE-CX.txt](project-context/LICENSE-CX.txt) (CX, MIT). Copy the license file along when copying this package alone.

### pytest-patterns

[Current method](pytest-patterns/SKILL.md)

1. Pinned source: [EC08 python-testing](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/python-testing/SKILL.md).
2. Adopted the fixture/yield, parametrization, mock/autospec, async and temporary-resource topics;
   cleanup on setup failure, the strict/auto distinction, worker isolation and the no-plugin path are own-authored for this package.
   Dropped mandatory TDD for every task, fixed coverage, shared temporary files, automatic plugin installation and undeclared external calls.
3. License: shipped with the package as [LICENSE-EC.txt](pytest-patterns/LICENSE-EC.txt) (EC, MIT). Copy the license file along when copying this package alone.

### redis-patterns

[Current method](redis-patterns/SKILL.md)

1. Pinned sources: [RD01 redis-core](https://github.com/redis/agent-skills/blob/a84871d065f398fed55e1633f66b66f731eb4e2b/skills/redis-core/SKILL.md), [RD02 redis-connections](https://github.com/redis/agent-skills/blob/a84871d065f398fed55e1633f66b66f731eb4e2b/skills/redis-connections/SKILL.md) (only the pinned entry files were read, not the attached pages).
   Semantic check: [official locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/), [EXPIRE](https://redis.io/docs/latest/commands/expire/), [Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/), latest pages read on 2026-10-09; command capabilities must be verified against the target version.
2. Adopted choosing structures by access pattern, keyspace, pools/batching/failure paths; cache consistency, token/lease/fencing and the Go template are own-authored for this package.
   Dropped fixed clients, fixed TTLs, modules and client-side caching enabled by default.
3. License: shipped with the package as [LICENSE-RD.txt](redis-patterns/LICENSE-RD.txt) (RD, MIT). Copy the license file along when copying this package alone.

### release-readiness

[Current method](release-readiness/SKILL.md)

1. Pinned sources: [EC10 deployment-patterns](https://github.com/affaan-m/ECC/blob/ef648e01899ba3e8dc6371642deaaf64b4477775/skills/deployment-patterns/SKILL.md), [SP06 verification-before-completion](https://github.com/obra/superpowers/blob/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/verification-before-completion/SKILL.md).
2. From EC10, borrowed the health, recovery and release evidence categories, leaving concrete strategy implementation to the dedicated method; from SP06, borrowed binding conclusions to evidence.
   The original full-suite example, change impact analysis and the human acceptance boundary are own-authored for this package.
   Dropped fixed platforms, default strategies, production commands, the all-in-one unified checklist and rerunning on every statement.
3. License: shipped with the package as [LICENSE-EC.txt](release-readiness/LICENSE-EC.txt) (EC, MIT), [LICENSE-SP.txt](release-readiness/LICENSE-SP.txt) (SP, MIT). Copy the license files along when copying this package alone.

### role-bootstrap

[Current method](role-bootstrap/SKILL.md)

1. Pinned source: [SP01 using-superpowers](https://github.com/obra/superpowers/blob/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/using-superpowers/SKILL.md).
2. Borrowed the capability entry and the form of choosing a method per task; role resolution, default role and registration deduplication are own-authored for this package.
   Recovery and write-transfer decisions are maintained by `session-takeover`.
   Dropped "invoke at 1% likelihood", read-before-every-answer and fixed tool requirements.
3. License: shipped with the package as [LICENSE-SP.txt](role-bootstrap/LICENSE-SP.txt) (SP, MIT). Copy the license file along when copying this package alone.

### session-takeover

[Current method](session-takeover/SKILL.md)

Adapted the method from [context-handoff](#context-handoff) (MT02, CX01, CX02, EC12). When resuming interrupted work or taking over another session, establish execution state and write ownership. Saving your own checkpoint belongs to context-handoff. The original source pins and adaptation history are listed with the parent package. Retain the inherited license files below.

[LICENSE-CX.txt](session-takeover/LICENSE-CX.txt), [LICENSE-EC.txt](session-takeover/LICENSE-EC.txt), [LICENSE-MT.txt](session-takeover/LICENSE-MT.txt)

### skill-maintenance

[Current method](skill-maintenance/SKILL.md)

1. Pinned source: [AN01 skill-creator](https://github.com/anthropics/skills/blob/683bc88e56f3e09ba94f7055977f3d3aa499f202/skills/skill-creator/SKILL.md).
2. Adapted progressive disclosure and the goal -> draft -> evaluate -> feedback loop; the three modes, dual-source extraction, version/boundaries and lint are own-authored for this library or extensions of an existing implementation.
   Dropped the fixed CLI/viewer, aggressive triggering and automatic installation.
3. License: shipped with the package as [LICENSE-AN.txt](skill-maintenance/LICENSE-AN.txt) (AN, Apache-2.0), modification notes in [NOTICE.md](skill-maintenance/NOTICE.md). Copy the license file along when copying this package alone.

### subtask-dispatch

[Current method](subtask-dispatch/SKILL.md)

1. Pinned source: [SP03 dispatching-parallel-agents](https://github.com/obra/superpowers/blob/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/dispatching-parallel-agents/SKILL.md).
2. Adapted independent problem domains, self-contained task briefs and conflict acceptance; resource reservation, unknown in-flight work, stop-writing, accumulated usage and recovery are own-authored for this package.
   Dropped fixed task counts, never inheriting full history, splitting by test file and automatic full test runs.
3. License: shipped with the package as [LICENSE-SP.txt](subtask-dispatch/LICENSE-SP.txt) (SP, MIT). Copy the license file along when copying this package alone.

### systematic-diagnosis

[Current method](systematic-diagnosis/SKILL.md)

1. Pinned sources:
   [HM01 systematic-debugging](https://github.com/NousResearch/hermes-agent/blob/25a71a744cb9ef06950a91638e6229b4f808d461/skills/software-development/systematic-debugging/SKILL.md),
   adapted upstream from [SP systematic-debugging](https://github.com/obra/superpowers/tree/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/systematic-debugging),
   [WS04 incident-runbook-templates](https://github.com/wshobson/agents/blob/46891e7e60da0e52baf1050b7b6391b64e84c6d9/plugins/incident-response/skills/incident-runbook-templates/SKILL.md)
   and [AD02 security-and-hardening](https://github.com/addyosmani/agent-skills/blob/1401c8b8030e023baeebb31781a6653fe8e93026/skills/security-and-hardening/SKILL.md).
   HM and SP form one attribution chain, not independent evidence; only the WS04 entry file was adopted, not its references.
2. Adopted symptom feedback, minimisation and controlled experiments from HM/SP; symptom/precondition/failure/verification-time structure from WS04;
   data sources and trust boundaries from AD02.
   Classification, timeline uncertainty, probe admission, hypothesis ledger, authorised recovery and performance comparison are own-authored.
   Dropped fixed hypothesis/repetition counts, automatic architecture escalation, full runs after every fix, production remediation, cloud probes,
   on-call duties, message sending, secret reading, Git write/cleanup workflows, repeated approvals and promotional effectiveness figures.
3. License files shipped with this package: [LICENSE-HM.txt](systematic-diagnosis/LICENSE-HM.txt), [LICENSE-SP.txt](systematic-diagnosis/LICENSE-SP.txt),
   [LICENSE-WS.txt](systematic-diagnosis/LICENSE-WS.txt) and [LICENSE-AD.txt](systematic-diagnosis/LICENSE-AD.txt), all MIT.
   Copy all four with the package; see the table above.

### task-implementation

[Current method](task-implementation/SKILL.md)

1. Pinned source: [SP04 executing-plans](https://github.com/obra/superpowers/blob/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/executing-plans/SKILL.md).
2. Adopted the per-task loop, real inputs, expected-versus-actual comparison and completion evidence; approval boundaries, reuse of existing checkpoints, deviation classification and single-writer recovery are own-authored for this package.
   Dropped automatic Git/worktree and upstream scripts, mechanical TDD, self-adjudication of arbitrary conflicts and a default highest-cost final review.
3. License: shipped with the package as [LICENSE-SP.txt](task-implementation/LICENSE-SP.txt) (SP, MIT). Copy the license file along when copying this package alone.

### test-strategy

[Current method](test-strategy/SKILL.md)

1. Pinned sources: [SP05 test-driven-development](https://github.com/obra/superpowers/blob/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/test-driven-development/SKILL.md), [SP06 verification-before-completion](https://github.com/obra/superpowers/blob/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/verification-before-completion/SKILL.md).
2. From SP05, adopted observable behaviour, failing for the right reason and minimal regression; from SP06, adopted binding conclusions to execution evidence.
   Risk levels, impact propagation, isolation and result semantics are own-authored for this package.
   Dropped TDD for every change, deleting implementations to rewrite, a full suite per task, mandatory rerun on every statement and the absolutism that "partial evidence has no value".
3. License: shipped with the package as [LICENSE-SP.txt](test-strategy/LICENSE-SP.txt) (SP, MIT; both sources belong to obra/superpowers). Copy the license file along when copying this package alone.

### user-workbench

[Current method](user-workbench/SKILL.md)

Adapted the method from [context-handoff](#context-handoff) (MT02, CX01, CX02, EC12). When updating a user-facing progress board or decision list, present current actions and handover links. Use session-takeover for resuming execution. The original source pins and adaptation history are listed with the parent package. Retain the inherited license files below.

[LICENSE-CX.txt](user-workbench/LICENSE-CX.txt), [LICENSE-EC.txt](user-workbench/LICENSE-EC.txt), [LICENSE-MT.txt](user-workbench/LICENSE-MT.txt)

### verification-gate

[Current method](verification-gate/SKILL.md)

1. Pinned source: [SP06 verification-before-completion](https://github.com/obra/superpowers/blob/8ca22dba9a94f28898bbce59f2537ff4d87c747d/skills/verification-before-completion/SKILL.md).
2. Adopted the claim -> execute -> read -> judge loop; candidate applicability, tool semantics, four-state aggregation and recovery are own-authored for this package.
   Dropped rerunning for every success statement, "all partial evidence is invalid" and binding to Git actions.
3. License: shipped with the package as [LICENSE-SP.txt](verification-gate/LICENSE-SP.txt) (SP, MIT).
   Copy the license file along when copying this package alone.

### vue-testing

[Current method](vue-testing/SKILL.md)

1. Pinned sources: [GH03 unit-test-vue-pinia](https://github.com/github/awesome-copilot/blob/7cce7cfb4b61196c36d7e8eb8475ae84b356b126/skills/unit-test-vue-pinia/SKILL.md), [VUE02 vue-testing-best-practices](https://github.com/vuejs-ai/skills/blob/c9d355ff23f654309dd02006be671859df0a134c/skills/vue-testing-best-practices/SKILL.md) (for VUE02 only the pinned entry was read).
2. From GH03, adopted the narrowest boundary, public behaviour and the real/stub Pinia choice; from VUE02, adopted the topical classification of async/lifecycle/Suspense/Teleport/browser differences.
   Details and missing-capability branches are own-authored for this package.
   Dropped default shallow, installing test plugins and an absolute ban on wrapper.vm.
3. License: shipped with the package as [LICENSE-GH.txt](vue-testing/LICENSE-GH.txt) (GH, MIT), [LICENSE-VUE.txt](vue-testing/LICENSE-VUE.txt) (VUE, MIT). Copy the license files along when copying this package alone.

### vue3-development

[Current method](vue3-development/SKILL.md)

1. Pinned source: [VUE01 vue-best-practices](https://github.com/vuejs-ai/skills/blob/c9d355ff23f654309dd02006be671859df0a134c/skills/vue-best-practices/SKILL.md) (only this pinned entry was read; no claim of having read all its attached pages).
2. Adopted the single source of state, props/emits, and the responsibilities of derivation versus side effects; the interaction, request race and recovery examples are own-authored for this package.
   Dropped mandatory four references for every task, fixed component counts, Options API migration and adding a state library.
   After a Vue/UI library upgrade, re-verify by affected syntax and behaviour.
3. License: shipped with the package as [LICENSE-VUE.txt](vue3-development/LICENSE-VUE.txt) (VUE, MIT). Copy the license file along when copying this package alone.
