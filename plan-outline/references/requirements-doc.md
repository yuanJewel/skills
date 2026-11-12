# Requirements document

## 1. Purpose

The decider starts with this document and follows its evidence links when needed. It holds the problem, scope, direction, external agreements, acceptance, decisions and verbatim requirement.
Start from the [requirements template](../assets/requirements.md).

## 2. Decision format

Section 1 opens with the count, how to reply (`Q1:1`), that defaults are already written in, and the order with its reason.
Use `### Qn title (default: k)` for each decision.
Give **Overview** in one sentence and **Detail** with the facts and why it matters.
Give numbered **Options**, each with **Analysis** for the trade-off and **Consequence** for what changes where, including documents and checks.
Order by what each decision blocks; state dependencies.
End with `Good to know, no decision needed` for facts the decider should see.
No open decision → write `None` and the one-sentence conclusion.
After an answer, preserve the decider's words, source and time in the proposal's settled-decision record; section 1 keeps only open decisions.
A detailed design references that record rather than keeping a second approval original.
Written defaults do not grant approval where the project requires an explicit decision.

## 3. Structure section

Show the result after the change as a tree or components. Name the document set and tier with its reason.

## 4. Outline section

Give numbered direction and boundary points, with their requirement basis and reason.
Record external agreements: inputs and outputs, authority, failure meaning, relevant compatibility and recovery obligations.
Map requirements to acceptance points with observable success and failure signals.
Give an execution outline with stage, responsibility, outcome and exit condition.
Use responsibility names supplied by the project, not a fixed organisation or tool hierarchy.
Leave exact files, signatures, implementation steps and final wording to `plan-design` or the authorised implementer.
No line limit applies; keep enough detail to decide scope and direction without writing the implementation.

## 5. Requirement details and evidence

Quote the requester's text verbatim with source and time; never paraphrase.
Later instructions are appended verbatim with their own time.
Keep the author's interpretation separate from these quotations.
List verified facts with source and version; mark assumptions and missing evidence explicitly.
If a required decision depends on missing evidence, name the blocked scope and preserve the remaining usable proposal.

## 6. Why decisions lead

BLUF and the Minto pyramid put the point the reader needs first.
Numbered options with analysis and consequence let the decider answer in one token.
Defaults make the proposed choice visible; work continues only under existing authorisation.
Design-doc and RFC formats often keep open questions last; this format moves them first.

## 7. Synthetic example: Cedar

### Q1 Output format (default: 1)

**Overview:** Choose the output format for Cedar's synthetic inventory.

**Detail:** Both formats represent the same fields; the consumer determines which one is useful. No other decision depends on this choice.

**Options**

1. JSON.
   - Analysis: Directly readable by the existing synthetic client.
   - Consequence: The technical output contract and V1 check JSON fields.
2. CSV.
   - Analysis: Easy to inspect in a spreadsheet; needs a client adapter.
   - Consequence: The technical output contract and V1 check CSV columns.

Resulting structure:

```text
Cedar
  inventory input
  inventory output
```

| Stage | Who | Does | Exit condition | Detail |
| --- | --- | --- | --- | --- |
| Build | Implementer | Encode the chosen output | V1 matches the chosen fields | Detailed-design task |
| Test | Tester | Compare synthetic output | Literal fields match V1 | Acceptance point V1 |
