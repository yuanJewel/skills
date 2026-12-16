# Task document set

## 1. The set

| Document | Reader | Writer | Purpose |
| --- | --- | --- | --- |
| Proposal and requirements | Decider | Proposal author | Overall direction, boundary, acceptance and verbatim request, per `plan-outline` |
| Details | Designer, implementer, reviewer | Detailed designer | Implementation design, contracts and task checks, per `plan-design` |
| Status file | Decider and successor | Recorder | Current progress, evidence and next step |
| Technical | Reviewer, verifier and implementer | Project-assigned document writer | Facts, decisions, interfaces and recovery |
| Build | Implementer | Project-assigned document writer | Implementation scope, constrained changes and checks |
| Test | Tester and verifier | Project-assigned document writer | Read-only checks and report format |
| Acceptance | Acceptor | Project-assigned document writer | Acceptance items and human steps |
| Delivery | Delivery executor | Project-assigned document writer | Close-out steps and recovery |

Precedence: requirements > details > agent documents.
An agent document never changes a decision; on conflict stop and report in your receipt.
Use [plan-outline](../../plan-outline/SKILL.md), [plan-design](../../plan-design/SKILL.md) and [agent documents](agent-docs.md) for their respective section rules.

## 2. Who writes what

Each document has one writer appointed by the project contract.
The proposal author owns the proposal; the detailed designer expands only its approved boundaries.
Execution-document writers consume those decisions without pre-writing choices assigned to implementers.
The recorder is the only writer of the status file, whose fields belong to `context-handoff`.
Each executor writes only the receipt section of its own agent document or its own report, at the location fixed by the project contract.
Details carry design and its changes, never progress; the status file carries progress, never design.

## 3. Tiers and splitting

| Tier | Files | Use |
| --- | --- | --- |
| Small | Requirements sections, followed by details and agent sections in one file; state in the existing status file or workbench | One executor, one batch |
| Medium | Requirements and details files; agent sections in details | Independent testing or acceptance |
| Large | Separate requirements, details and five agent documents | Different sessions take different execution steps |

Move up a tier when another session takes an execution step; a reader must skip others' parts; the decisions are buried;
the change list spans more than one batch; or two people take turns editing one section.
Move sections verbatim, leave a one-line pointer, log the split in the details change log and update document locations in the status file.
Record where each section moved and that its content did not change. No re-approval is needed when content is unchanged.
The recorder updates status locations; the split does not grant another writer permission.

## 4. IDs and tracing

Use R for requirement items, G for goals, E for facts, D for decisions, I for interfaces, P for paths,
#n for change items, V for checks and AC for acceptance items.
The detailed design maintains requirement-to-task/file/interface-to-verification coverage per `plan-design`.
Execution documents reference those IDs; the status file references checks by ID.

## 5. Owner index

| Template family or method | Owner package |
| --- | --- |
| Task document set and standing document format | `documentation-authoring` |
| Overall proposal method and requirements format | `plan-outline` |
| Detailed-design method and template | `plan-design` |
| Status file and plan envelope | `context-handoff` |
| User workbench | `user-workbench` |
| Agent handover and location rules | `ai-workspace-governance` |
| Subtask brief and receipt | `subtask-dispatch` |
| Implementation receipt fields | `task-implementation` |
| Skill authoring and review forms | `skill-maintenance` |
| Domain forms | Their domain packages |

Reference owners by package name; never copy a template body.

## 6. Length

Use the writing conventions of `skill-maintenance`: one judgment per sentence; source lines around 200 characters.
Host limits are project inputs.

## 7. Existing documents

Existing filled documents are not retrofitted. Keep their filenames and approved content; use this format for new documents.

## 8. Pre-delivery check

- State the tier and include its sections.
- Keep proposal decisions in the single record and open-question entry owned by `plan-outline`.
- Keep status out of details.
- Give every agent document the four-item header.
- Give every build item Locate / Change / Check / Stop if.
- Give every V a literal expectation.
- Reference each owner template without copying its body.
