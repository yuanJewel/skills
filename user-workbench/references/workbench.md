# User workbench

Use these conventions for projects that adopt the Q/N/P/E format. Other projects supply their own headings, cycle and timing rules. Use [the template](../assets/user-update.md) for its shape; this page is the rule authority.

## 1. Board layout and optional version

Use `# User workbench`, followed by `Updated: {{date_time_timezone}}`.
Keep these four sections in this order: `Q Waiting on you`, `N In progress`, `P Scheduled`, `E Ended`.
Keep the letters when localising titles. Write `None` in an empty section; never remove its heading.
The update line contains only time, with no commit, version-source explanation or Git state.
If the board tracks a development version, append it to the title using the project's declared source on each refresh. Never infer it from tags or memory.
If a required version is unavailable, show `Version unknown`. Add Q only when the user must resolve it.
Use the project's reporting period for E. Use `E Ended this cycle` for cycle-based boards. Otherwise show ended tasks in scope.
Do not add entry or continuation sections; the material root's README holds the reading entry.
A necessary user-forwarded handover is a Q operation, using the project's collaboration contract.

## 2. Task states and requirement labels

The project task register is the state authority; the workbench maps it rather than keeping the only record.

| State | Meaning | Workbench position |
| --- | --- | --- |
| backlog | Registered for later, outside the current schedule | Count only at the end of P, with the register link |
| scheduled | Planned, no stage started | P |
| started | Any stage has begun, including waiting for user acceptance and close-out after acceptance | N |
| ended | User accepted and close-out is complete, or user cancelled (label `cancelled`) | E |

Only the authorised register writer may move a task back, recording the reason first. Reflect the verified register state on the board.
A task waiting for user acceptance remains in N with stage `Awaiting acceptance` and also gets a Q acceptance item.
After acceptance, keep the task in N at stage `Close-out` until close-out is complete; then move it to E.
Every Q/N/P/E item carries `[{{requirement_id}}]`, preferably the register's requirement ID; combine IDs as `[R1+R2]` when needed.
Without an ID, use the originating task, such as `[Export review]`.
Unknown origin -> use `[Origin unregistered]`. Record the gap in the register only with current write authority. For any pending register change outside your scope, flag it for the register writer on the board and continue the refresh.

## 3. Q Waiting on you

Collect every real user dependency: decisions, result acceptance and manual operations the agent cannot execute.
Number entries Q1, Q2 and so on, and mark the type `Decision`, `Acceptance` or `Operation`.
Do not manufacture approval requests for work already authorised, or demand acceptance when the task does not require it.
The first line of each decision gives the question, default and consequence of no choice.
Decision items give a recommendation with reasons, real numbered alternatives (1, 2, 3) and an exact choice the user can make by number.
Keep all six decision-basis rows from the template: scope, why now, affected artefacts, verification/recovery, time/resources and consequences.
The user must be able to decide from this page; links provide evidence, not missing reasoning.
Acceptance items give a viewable result entry, pass criteria, verified coverage and limits.
Operation items give the exact action, object and observable result after completion.
After an answer, save the conclusion only if you currently hold write authority for that decision. Remove Q only after reading back the saved conclusion at its formal source.
If you lack write authority and the answer is unrecorded, or saving or verification fails, keep Q marked answered and pending confirmation by the decision writer. Continue the refresh without asking the user again.
After the user reports an operation done, verify its result (for example with read-only commit history) before removing it.
For forwarding, show receiver, purpose and one locating sentence per the project collaboration contract.
Reported sent but entry still pending -> keep Q marked `Forwarded, awaiting reception`; remove only after reception is verified.

## 4. N In progress: stages and commitments

Use columns `Task`, `Stage` and `Executor`. Add `Committed completion` and `Remaining` only where the project tracks commitments.
Stage names follow the project workflow (design, implementation, review, awaiting acceptance, close-out).
Write the executor as `{{responsibility}} · {{tool}}`.
For an agreed deadline, show the absolute date and time in the project's local timezone and calculate remaining time from the clock on refresh.
For stages waiting on the user, link the relevant Q item and omit the countdown.
If a project tracks commitments, show the agreed time and the current forecast separately. Label missing estimates as unknown.
For a likely miss, explain the cause and options. Add a Q entry if the user needs to decide. Follow the project's timing policy.

## 5. P Scheduled and E Ended

List only scheduled tasks with their next stage, executor and dependencies. Include planned starts and estimates where the project tracks them.
When showing planned starts, sort earliest first and mark unknown dates explicitly.
Where used, show estimates as ranges (for example `2–4h`). Never convert an estimate into a commitment. Follow the project's policy for any stage-start agreement.
End P with `{{count}} backlog items: see {{task_register_link}}`; do not list backlog tasks individually.
Each E item is one line: `{{task}} [{{requirement}}] — {{one_sentence_result}}, {{end_date}}, {{archive_or_result_link}}`.
Apply the project's retention rules when a reporting period ends. Verify that results are retained before clearing E.
Do not put hashes, revision rounds or review finding IDs in E.

## 6. Refresh and writing discipline

Refresh on task-state, stage or executor changes, Q answers and reports of completed operations. Where tracked, also refresh on version changes, commitment changes or deadlines.
Ordinary Q&A does not refresh the page.
Rebuild the entire page from current facts; do not append to the old page as a log.
Only the project's currently authorised workbench writer updates the board. The project may assign the board, register and decisions to different writers.
Write a temporary file in the same directory, read back and verify the full page, then rename it over the old page; never truncate the live page.
Save/read-back failure -> retain the previous page and report the incomplete refresh.
Recycle only this run's temporary files under the local resource cleanup rules of `task-implementation`.
Write for the user's judgment: hashes, candidate identities, revision rounds, finding IDs, file-count checks and resource ledgers stay in status or archive.
Link to those details only when useful to the decision.

## 7. Pre-publish self-check

Run this as the final refresh step, before publishing; do not add the check results to the page.

1. All four headings appear in order. If the board tracks a version, verify it against the declared source or mark it unknown.
2. Every item has a requirement label; state and section match the task register.
3. Each open Q is actionable. Answered items stay visibly pending until the formal decision is verified.
4. Every N row has a stage and executor. Check any tracked commitments and overdue actions against project policy.
5. Each E item is one line; the whole page has no hashes, revision rounds or internal check counts.

## Counterexamples

- Appending daily tool results keeps obsolete actions alive. Rebuild Q/N/P/E from verified facts instead.
- Putting a commit hash and several review-round IDs in an E result makes the user read an internal ledger. Keep them in status and give the result link.
- Silently moving an overdue commitment hides the miss. Preserve the agreed time, explain the delay and add Q only if a user decision is needed.
