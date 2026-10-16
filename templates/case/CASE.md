# Case: [name]

| Field | Value |
| --- | --- |
| Problem | [One sentence, without an assumed solution] |
| Current lead | [Human name] |
| Previous leads | [Names and dates, or none] |
| Stage | Replay - awaiting human approval |
| Track | Not yet determined |
| Outcome review date | Not yet agreed; set during Check |

## Where we are

[Three to five lines: what is settled, what is open and what happens next.]

## Gate log

Only record approval after an explicit human decision. An agent must not sign on someone's behalf. Update Stage only after that decision. Preserve earlier entries when a decision is superseded.

| Gate or lead change | Decision | Signed by | Date | Evidence |
| --- | --- | --- | --- | --- |

## Open questions

| Question | Decision owner | Waiting since | Status |
| --- | --- | --- | --- |

## Glossary

| Term | Agreed meaning |
| --- | --- |

## Decision records

Record rejected rungs and criterion trade-offs here. Include the date, decision owner, evidence and rationale. Keep superseded records.

## Handoff

Complete after Check and explicit human agreement of the target.

| Qualifier | Value |
| --- | --- |
| Selected target | [Process owner, configuration runbook, data team, build tool or external team] |
| Build or change owner | [Named person or team accepting the brief; required] |
| Tool in use | [Confirm whether the owner actually uses the target tool, or explicitly record no tool is needed; required] |
| Existing or new system | [Context and what must not break; or to confirm] |
| Tool version | [Version, not applicable, or to confirm] |
| Delivery location | [Repository, tracker or folder; or to confirm] |
| Acceptance owner | [Who checks the result against the lens; or to confirm] |
| Default target override | [Reason if overriding a standing default; or not applicable] |
| Readiness | [Not assessed, ready, ready with gaps, or blocked] |
| Gaps or blockers | [Missing information and who will resolve it] |
| Accepted brief | [Link to the brief, approved case sections and saved-time hypothesis] |

Handoff is blocked if the build/change owner or tool-in-use confirmation is missing, or required decisions are unsigned. Other qualifiers may be "to confirm", but must be visible as gaps rather than silently omitted.

Check whether the approved lens changed after Ladder or Check. If it did, obtain renewed human approval of affected decisions before handoff.

## Lead handover

[Record the outgoing and incoming leads, date, settled decisions, decisions still open, and outstanding questionnaires. Refresh "Where we are" and record the lead change in the gate log.]

## Outcome status

[Not yet due, due, overdue, or reviewed. Maintain manually in this version; a passed review date without a recorded outcome is overdue.]
