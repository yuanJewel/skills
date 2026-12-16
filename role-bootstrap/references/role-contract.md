# Role contract and matching decisions

Read only the relevant section for an unfamiliar contract, role ambiguity or permission conflict. What follows is the meaning required, not a demand that the project add YAML, a registry or directories; existing entries, role bodies, tasks and status files may each carry it.

## 1. Is the contract sufficient

| Content | Used to decide |
| --- | --- |
| Role ID, display name, aliases and applicable hosts | Separate stable identity from titles; a multi-role index locates the body with them. A single default role may omit a named role and aliases. |
| Responsibilities and non-responsibilities | Whether the request falls under this role; avoid gaining project-wide operation rights by being called "owner". |
| Inputs, processing steps and deliverables | Which material to read now, what work to do and where results actually go; the body should guide action, not merely describe a title. |
| Writable scope and items that cannot be self-signed | Checked together with this approval, ownership and the sole writer; a contract's allowed scope is not the current file write seat and does not replace independent review or human decision. |
| End conditions | Which result ends this responsibility; consume `context-handoff` for preservation and `session-takeover` for transfer conditions. |

The current task separately supplies goal, mode, plan/phase/stable task identity, acceptance and approval source; do not copy them into the long-term role definition. A short consultation needs only enough goal and boundary to answer. Current state separately supplies session handle, results, open items, in-flight work and resource occupancy; role ID, task ID and host session handle cannot substitute for one another.

When a contract lacks a field, judge the impact first: no alias does not prevent matching by ID; no long-term registration location does not prevent confirming the role in the reply; missing writable scope or approval evidence means no file is written on that basis. When an existing task already states these conditions, consume the task directly; do not demand a role contract for form's sake.

## 2. Matching, conflicts and a single confirmation

**Match order.** Within the chosen project look up the stable ID first, then display name and registered aliases; when the body for an exact ID is missing mark "contract missing" rather than degrading to a similar name. When different entries share a display name/alias keep the candidates and narrow by the host, responsibility and task the user already gave; only ask the user to choose when still not unique. When ID or host differs between body and index, pause actions that depend on that identity; do not silently fix the index. When the named role does not support the current host, state the limit; do not switch host or impersonate another role.

**Single default role.** Use it when the current entry clearly names exactly one default contract and the user has not named a conflicting role; task modes (for example design/review/implementation, replace per project contract) are not roles that must be registered separately. When the default role only means maintaining a class of files, do not expand it into permanent write access to the whole workspace. When the user explicitly gives an unknown role name, do not let the default role mask that new request; take the unknown-role branch.

**Unknown role.** Judge "unknown" only after checking the current role index or default contract; do not search the whole workspace to guess an identity. Ask once, in one message, for whatever is still missing among "new role or alias of an existing one, what it is responsible for, this run only or kept long-term"; do not re-ask responsibilities or retention decisions the user already gave. When the answer is partial, keep the gap, pause only the actions that depend on it, and do not resend the same question set; a new substantive contradiction may be raised separately. Without persistent-retention confirmation do not change the long-term registry; when the user says this run only, adopt a temporary role still bound by existing authorisation and output scope. When retention is requested, still verify the approved writer of the role definition file; do not register on another author's behalf.

**Several roles.** One instruction may explicitly ask for two responsibilities at once; this differs from one name matching several candidates. For the former, check task and scope per responsibility; when a rule says an implementer cannot independently review their own output, keep the separation and name the affected deliverables rather than bypassing it through dual roles. For the latter, confirm only the specific target; never claim all candidates by default.

**Conflict layering.** The current user instruction and applicable higher constraints decide authorisation; verified formal approval defines this run's scope; the current contract supplies responsibility and ownership; history and inference are clues only. A newer file date or stronger wording does not override an effective decision. When actual files, execution and status disagree, report observable facts and unverified parts, verify the minimum necessary evidence, and never edit the approval original to fit the current state.

When only the role table claims write access while status shows another writer, keep the existing effective write seat; do not create a second one. When two status files both claim authority, verify approval and actual in-flight work first; do not pick a winner by name or last-modified time. Pause only the conflicting files and dependent work; other authorised read-only or non-conflicting tasks continue. Choosing a role adds no business, Git, cross-project, messaging or tool execution permission; an existing explicit authorisation of the same scope is not re-requested because the role changed.

<a id="takeover"></a>

## 3. Responsibility in a takeover request

A request to continue an old task may also assign a role.
Match that responsibility using sections 1–2, without treating the old role title as current authorisation.
Object location, history recovery, execution checks, stopping and write transfer are maintained solely in
[session-takeover's takeover procedure](../../session-takeover/references/takeover.md).
The `takeover` anchor above remains a routing entry; it contains no second recovery method.
When recovery cannot be verified, role adoption may complete while conflicting execution remains paused under that procedure.

## 4. Registration and re-entry

Deduplicate by real workspace identity, stable task and current session association, never by role display name alone. When symlinks point to the same real package or the same workspace entry, do not create a new identity either. The role registry records long-term role definitions; session registration records this instance; file status records the current write seat. The three may share one file but their semantics must stay separate.

On a repeated call in the same session, reuse an unchanged role body and current registration.
When the task, responsibility or effective contract changes, read the relevant delta and re-evaluate the assigned scope.
A missing host handle is unknown; verify the association before adding another record.
Recovery, a revived old session and concurrent write-seat changes follow
[session-takeover's takeover procedure](../../session-takeover/references/takeover.md).
Do not restore write permission from a stale role record or impersonate the earlier executor.
