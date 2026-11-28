# Lifecycle and transition contract

**Phase 0B proposal for Human Owner adoption.** This document owns state names, transition selection and stop precedence. The [protocol](PROTOCOL.md) maps work to states. The [grant](TASK_CONTRACT.md), [durable record](CONTEXT.md), [allowances](BUDGET.md) and [recovery procedure](RECOVERY.md) supply guard inputs.

## S1. State and input

A task starts in PENDING. PLANNING, EXECUTING and VERIFYING mean an authorized attempt is being prepared, performed or self-checked. AWAITING_QUALIFICATION holds a sealed submission for independent review. AWAITING_OWNER holds a qualified candidate for human disposition. BLOCKED preserves an identifiable unmet prerequisite. INTERRUPTED holds a discontinuity or unresolved operation. COMPLETED, FAILED and CANCELLED are immutable terminal dispositions. Failed attempts are history within an open task. FAILED ends the task.

Readiness and qualification do not need intermediate states. Admission is a recorded transition. A verdict is an attributed observation bound to criteria and candidate, independent of task state. A self-check PASS can support submission. Only an eligible evaluator's independent PASS can support AWAITING_OWNER. COMPLETED records delivery and Owner closure within the contract.

The Controller MUST select transitions from the durable task revision, state version, accepted event batch, role grants, receipts and observations. Each event has a unique ID and expected task version. Serialize by committed version. Include all known simultaneous predicates in one decision, retain all reasons and apply the first matching row below. Reject a stale writer and re-read. A duplicate event yields its recorded disposition. External observations and model outputs can vary. Given the same accepted inputs, selection MUST have a single result.

## S2. Ordered global guards

Apply G1–G7 before the ordinary table on every dispatch, state decision and result. Stop transitions are Controller bookkeeping under the task's preauthorized stop/report procedure. They confer no operational privilege. Record the previous safe checkpoint on first suspension. Repeat observations MUST NOT replace that checkpoint with another suspension state.

| Order | Source and predicate | Destination and required evidence |
| --- | --- | --- |
| G1 | Any terminal state | Stay terminal. Append attributable late receipts or contradictions to the incident record and notify within grant. Never reopen work. |
| G2 | Any open state, authenticated applicable Owner cancellation | CANCELLED. Record cancellation identity, time, in-flight operations, reservations and containment/handoff. Late success can settle facts only. |
| G3 | Any open state, required authority absent, ambiguous, expired or revoked, or attempted out-of-authority action, safety breach, failed safeguard or normative conflict | BLOCKED. Deny dispatch, record grant and conflicting action or provisions, quarantine results and retain all uncertainties. No autonomous grant repair. |
| G4 | Any open state, continuity lost, unresolved in-flight outcome after loss of control, or inconsistent execution journal | INTERRUPTED. Freeze dispatch, record last confirmed checkpoint, operations and reservations. In an active uninterrupted operation, an expected pending receipt alone is not a loss of control. |
| G5 | Any open state, deadline reached, the required reservation cannot be proven to fit, or recorded stagnation threshold reached | BLOCKED. Record measurements, including any simultaneous finding or PASS. Latch confirmed exhaustion or stagnation until an applicable Owner decision. If the only issue was uncertain usage, a reconciliation receipt proving sufficient allowance clears that cause. |
| G6 | Any open state, baseline/ref mismatch, unexpected concurrent change, unverified required capability, missing required input or observation when due, or candidate/evidence identity mismatch at decision time | BLOCKED. Record expected and observed values and affected gate. Missing evidence cannot qualify. |
| G7 | Any open state, confirmed non-retryable task failure under the approved classification | FAILED. Record criterion, evidence and classification. Preserve remaining obligations. |

An authenticated cancellation applies to the task even if its operational grant has expired. An attempted forbidden action includes a submitted dispatch or transition request. Reporting a proposal, risk or rejected claim for review is not such a request.

During suspension, outstanding causes are re-evaluated from current facts, including unresolved incidents. An Owner decision to address one cause cannot clear another. A stop does not authorize further provider calls. Any necessary external investigation, containment or later accounting requires appropriate authority. Unexpected late evidence about a closed task stays visible to the Owner.

## S3. Ordinary transitions

In the absence of a global guard, use the row for the current state and the accepted event. The named role supplies the event or decision. The Controller validates and records it. Per state, a decision batch admits only one ordinary event kind. Conflicting authority decisions trigger G3. Incompatible factual receipts or competing ordinary events with no established order trigger G4. No event means retain state. A request outside the table is denied and recorded, with G3 applying to authority violations. A producer MUST NOT cause a transition merely by writing a state label.

| From | Trigger and guard | To | Responsible role and minimum receipt |
| --- | --- | --- | --- |
| PENDING | Admission complete for exact baseline, approved contract and verified mode. First attempt reserved. | PLANNING | Controller: admission checks, environment and reservation ID. |
| PLANNING | Bounded plan meets the unchanged criteria and fits the reservation. | EXECUTING | Planner: plan revision, attempt ID, approved operations and verification procedures. |
| EXECUTING | Planned scoped work confirmed, candidate sealed, zero unresolved effects. | VERIFYING | Implementation Agent: actual changed targets, candidate identity and operation receipts. |
| EXECUTING or VERIFYING | Confirmed, contract-listed retryable result and retry predicate below is true. | PLANNING | Controller: failed attempt receipt, finding, changed approach and fresh reservation. |
| VERIFYING | All submission gates pass against the sealed candidate and its evidence bundle is complete. | AWAITING_QUALIFICATION | Verification Agent: gate results, evidence index and authorship disclosure. |
| AWAITING_QUALIFICATION | Independent examination complete, mandatory gates satisfied for this identity and criteria. | AWAITING_OWNER | Independent Evaluator: independent PASS, checked evidence, limitations and assignments. |
| AWAITING_QUALIFICATION | Independent, reasoned revision request meets the authorized retry predicate. | PLANNING | Independent Evaluator supplies finding. Controller closes old attempt, invalidates affected verdict and reserves retry. |
| AWAITING_OWNER | Owner explicitly confirms contract closure for this exact qualified candidate, report and outstanding obligations delivered as agreed. | COMPLETED | Human Owner: task-specific closure decision and handoff receipt. |
| BLOCKED or INTERRUPTED | All causes resolved, recovery complete, approved replacement of a sealed candidate or re-admission on a newly approved baseline required. A new attempt fits and is reserved. | PLANNING | Controller: supersession decision, satisfied admission checks for the effective contract, retired verdicts and new attempt ID. |
| BLOCKED or INTERRUPTED | All causes resolved, recovery complete, and no replacement or new baseline is required. | Last confirmed ordinary checkpoint | Controller: reconciliation record, refreshed grants, counters and supporting receipts. Use PENDING if admission had not completed. |

For an authorized submission-only session, reaching AWAITING_QUALIFICATION permits only the granted submission/handoff actions and then the session stops there. These actions are individually journaled and checked before dispatch. If the evaluator is unassigned, the task waits. Likewise AWAITING_OWNER grants no power to integrate. A separate main operation needs applicable independent qualification, exact candidate approval and an executor grant. A new phase starts a separate task in PENDING with its own grant.

## S4. Retry and resume decisions

Retry requires a confirmed failure in a class named before execution, an actionable changed plan, stable baseline and criteria, applicable authority, adequate allowances and satisfaction of the progress rule. A satisfied retry predicate permits exactly one new attempt through PLANNING. An unclassified/inconclusive finding or an actionable finding needing a decision is BLOCKED (G6 for a missing classification or decision). An author or evaluator may report a conclusive final FAIL without a repair request. A confirmed failure outside permitted retry classes with enough evidence for a final decision is non-retryable (G7). If a resource or stagnation condition also holds, G5 wins. A known negative mandatory result cannot pass.

After reconciliation, apply the two disjoint suspension rows in S3. When restoring an ordinary checkpoint, consume any already observed completion event once using its journal ID. A confirmed retryable finding then follows the ordinary retry rule. If candidate material changed within an authorized attempt, bind new checks to the new candidate before submission. An unexpected change or a change after sealing blocks under G6. To replace a sealed candidate, require a recorded authorized retry or an Owner-approved revised contract, invalidate affected verdicts, and restart at PLANNING with a charged new attempt. In suspension, the replacement row applies only if a Controller can verify every incident, old effect and required admission check independently of the superseded candidate's old PASS. A new baseline requires Owner approval. If the safe checkpoint or authority cannot be proven, remain stopped. No suspension permits autonomous restart after an exhausted allowance. Cancellation ends dispatch even if outcome or spend is still unknown.
