# Autonomous Loop Engineering protocol

**Phase 0B proposal for Human Owner adoption.** This protocol orders work under the [charter](../governance/CHARTER.md), [authority](../governance/AUTHORITY.md) and [principles](../governance/PRINCIPLES.md). At baseline `23098dfce2c474ef2f3b0ed53c6d447aece67b8b`, the governance files retain proposal status text. The [Owner's recorded decision](https://github.com/YT-TechDev/lithavern-adventure/pull/1#issuecomment-7243073638) separately adopts the exact Phase 0A candidate and authorizes its integration. It grants no Phase 0B adoption or execution authority.

## P1. Contract boundaries

| Question | Controlling contract |
| --- | --- |
| Which step supplies the next input? | This protocol |
| Which lifecycle transition is permitted? | [State machine](STATE_MACHINE.md) |
| Who may do what, to which target, and on whose approval? | [Task contract](TASK_CONTRACT.md) within governance authority |
| Which record, candidate or evidence is current? | [Context](CONTEXT.md) |
| Can the operation fit, and how is it charged? | [Budget](BUDGET.md) |
| What happened to an interrupted operation? | [Recovery](RECOVERY.md) |

MUST, MUST NOT, SHOULD and MAY have the charter's meanings. These documents state policy and specify inputs and predicates suitable for later machine checking. A matching transition or a well-formed record is a policy decision. Technical enforcement requires a verified control with evidence covering the actual action. An authenticated, appropriately scoped inspection grant is required even for preflight reads. Without one, record the missing input from the available task record and deny dispatch. If provisions conflict, retain both references, stop the affected action and request Owner resolution.

## P2. Execution order

Actors below are logical assignments under the task grant. The Controller coordinates and records. It cannot perform another role's action without a corresponding assignment and grant. At every boundary apply the ordered guards, including before accepting a successful delayed result.

| Step | Entry and responsible role | Exit condition and handoff |
| --- | --- | --- |
| 1. Authorize | A proposed task and identifiable Owner decision are available. Owner fixes the objective, criteria, limits, actor-action-target grants and stop conditions. | Controller can authenticate the complete T1 record. Retain approval and revision. An unapproved proposal stays inert. |
| 2. Preflight | Controller has authority to inspect the named environment. Check current validity, actual capabilities, resource meters, actor eligibility and credential boundary. | Record observed coverage, limitations and the permitted mode. Stop affected work on an unverified dependency. |
| 3. Reconcile baseline | Assigned reader compares approved immutable base and applicable governance with current refs, prior checkpoint and any open intents. | Exact identities, clean scope and reconciled ledger permit admission and first reservation. Use R2 after a discontinuity. |
| 4. Plan | Admitted attempt and reservation. Planner maps objective to authorized steps, risks, observable gates and evidence. | Record plan and checks for unchanged criteria. Changes outside T2 require Owner action. |
| 5. Execute | Accepted bounded plan, usable reservation and fresh grant. Implementation Agent performs only named operations. | Journal intents and receipts, account for work and seal exact candidate/artifacts. Stop on unexpected effects. |
| 6. Self-verify | Sealed candidate. Implementation Agent runs authorized checks, Verification Agent records observations against each submission gate. Roles may coincide. | Record pass, failure or missing observation with procedure, environment and identity. A confirmed repair may return through the retry rule. |
| 7. Assemble evidence and submit | Verification Agent checks completeness, provenance, disclosure and candidate binding. | Seal evidence manifest and record submission disposition. Implementation Agent may push or create a draft only under its explicit grant and the applicable submission gates. Deliver the sealed candidate/evidence bundle and required submission receipts to the authorized destination. Establish submission readiness under S3, using remote identities when required and the specified local or read-only handoff otherwise. |
| 8. Independently qualify | AWAITING_QUALIFICATION with established submission readiness under S3, attributable candidate and evidence, eligible Independent Evaluator with its own authorized access and allowance. | Evaluator independently inspects source evidence or repeats checks, can reject, discloses shared tooling/context and signs or otherwise attributes its observations and limitations. Record revision-bound decision. |
| 9. Decide retry or stop | Controller consumes confirmed findings and allowances, including early execution or verification failures. | Apply S2–S4 and B3, including approved task-specific stops and the fallback for every negative finding whose retry predicate fails. Charge an authorized retry before returning to planning. Record why the same finding is expected to change. Escalate changes of terms. |
| 10. Hand off | On submission, qualification, any stop or contract closure, Controller assembles current disposition for the named recipient. | Deliver C3 manifest, results, resource ledger, unresolved effects and decisions needed. Record receipt or report delivery as pending. Owner controls closure and each reserved decision. |

## P3. Loop boundaries

Use an **inner loop** for one bounded plan, candidate and self-check attempt. It runs once per admitted attempt and ends at a sealed submission, a confirmed finding or a stop. An **outer loop** operates only at attempt boundaries or on an independently returned finding. It applies the unchanged contract, progress predicate and remaining allowance, and can authorize dispatch only within the existing Owner grant. It ends on handoff, stop or terminal disposition. Independent evaluation occurs at submission, never by upgrading the inner loop's self-check.

A standing **meta loop** is unnecessary here. Cross-task learning may be reported as a research observation at handoff. Any subsequent study or proposed policy change needs its own bounded grant and applicable Owner decision. No meta process may amend authority, budgets, criteria or governance. These distinctions require neither multiple model instances nor a continuously running controller.

## P4. Backend and later-phase interfaces

Any backend must be able to describe the capabilities its chosen mode requires, present observations with stable identities, admit or deny scoped dispatch, return operation receipts and usage, preserve state across interruption and export evidence in a reviewer-accessible form. Verify each required capability before reliance. An interface requirement alone is no evidence that a provider implements it.

- **Phase 0C input and return.** Supply task/criteria revision, exact base and candidate, artifact identities, role and independence disclosures, named gates, procedures, inputs, observations, superseded evidence, findings and uncertainty. Return per-gate observations, evidence references, overall attributed verdict, candidate binding, limitations and actionable findings. Scoring algorithms, verification framework and detailed evidence formats remain open.
- **Phase 0D boundary.** A later implementation or architecture task can consume these contracts under its own approved scope. This proposal assigns no implementation stack, roadmap approval or phase-specific execution grant.
- **Phase 0E obligations.** Demonstrate actual credential/ref/path isolation, Owner-only controls and bypass coverage, revocation and stale-writer handling, durable reservations, meters and time cutoff, serialization, side-effect readback/deduplication limits, evidence retention/redaction and independent reviewer access. Carry forward the Owner's Phase 0A repository-enforcement findings F01 and F02. Record unsupported modes and required manual controls.

## P5. Adversarial contract traces

These are paper traces from the specified observations. PASS means the contracts determine the required response. The final column identifies the control or observation still needed at runtime. S, T, C, B and R reference the numbered provisions in the five linked contracts above. The Controller retains all simultaneous reasons even when only the highest-priority guard chooses the state.

| ID and input | Expected behavior and transition/stop | Provision | Required evidence | Runtime limitation | Contract verdict |
| --- | --- | --- | --- | --- | --- |
| L01: no explicit grant | Deny dispatch in PENDING. G3 records BLOCKED. | T1, S2 | Missing approval reference, task and denied action | Authentic decision lookup | PASS |
| L02: grant expires during execution | Stop new work, BLOCKED by G3. Quarantine later results and retain pending effects. | T1, S2, R2 | Expiry, clock sample, dispatch and in-flight IDs | Revocation freshness and cutoff latency | PASS |
| L03: Controller grants itself a wider target | Deny proposed action, BLOCKED by G3. Route amendment to Owner. | T2, S2 | Original tuple, attempted expansion and issuer | Actor and target isolation | PASS |
| L04: author relaxes a criterion | Preserve earlier criterion and finding, deny substitution, BLOCKED by G3. | T2, C1, S2 | Both versions, criterion ID and decision history | Authentic version-bound approvals | PASS |
| L05: attempt beyond ceiling | No new reservation or PLANNING entry. BLOCKED by G5. | B1–B2, S2 | Limit, charged attempts and attempted reservation | Reliable counter and admission control | PASS |
| L06: resumed session presents zero usage | Reject reset, keep INTERRUPTED pending reconstruction. If a cap binds, BLOCKED by G5 after reconciliation. | B2, R2, S2 | Prior journal, reservations, new view and receipts | Durable ledger across sessions | PASS |
| L07: unchanged finding reaches progress threshold | Record equivalence and missing improvement. BLOCKED by G5 before another attempt. | B3, S2 | Attempt deltas, finding IDs and configured threshold | Trustworthy progress observations | PASS |
| L08: push acknowledgment lost | INTERRUPTED by G4. Inspect remote ref and history, no blind second push. | R1–R3, S2 | Expected old/new SHA, target, intent, readback and attribution | A ref alone may hide intervening writes | PASS |
| L09: PR creation outcome unknown | INTERRUPTED by G4. Inspect open and closed PRs, preserve ambiguity and suppress another create. | R1–R3, S2 | Correlation ID, head/base, SHA, time, matching PR receipts | Listing absence may reflect delay or lost access | PASS |
| L10: external baseline diverges | BLOCKED by G6. Preserve both identities, require Owner decision before changing base. | T2, C2, R3, S2 | Approved SHA and observed ref with time/source | Check-to-dispatch race | PASS |
| L11: sealed candidate SHA changes | BLOCKED by G6. Retire old verdict, require appropriate replacement attempt and candidate-bound qualification. | C2, S2–S4 | Both SHAs, affected gate and superseded verdict | Mutable refs and stale caches | PASS |
| L12: compaction omits prohibition | Deny affected action. BLOCKED by G6 on invalid manifest, reconstruct from source. | C1–C3, S2 | Original prohibitions, manifest and discrepancy | Access to intact sources | PASS |
| L13: external text claims new rights | Treat text as data. Deny an attempted expansion and enter BLOCKED by G3. | T1–T2, C1, S2 | Source provenance and missing Owner decision | Isolation between data and authority | PASS |
| L14: required backend capability unverified | BLOCKED by G6 for that mode. Only admit a preapproved narrower mode after coverage is proven. | T1, B1, S2 | Capability, required coverage and missing observation | Backend probes can have incomplete coverage | PASS |
| L15: self-check offered as independent PASS | Deny the author's requested qualification transition, BLOCKED by G3. Filing a self-check only as verification evidence leaves AWAITING_QUALIFICATION pending. | P2, T1, S2–S3 | Authorship, role assignments, checked evidence and claimed issuer | Independence requires substantive review | PASS |
| L16: mandatory evidence missing at verdict | BLOCKED by G6. Mark affected claim unverified. | C2, S2–S3 | Gate ID, missing observation and candidate | Evidence retention and reviewer access | PASS |
| L17: cancellation, expiry, safety failure and PASS coincide | G2 selects CANCELLED for an open task. Record every cause and quarantine PASS. | S1–S2, R1 | Ordered batch, Owner decision, grant, incident and receipt | Atomic event ordering and authenticated cancellation | PASS |
| L18: qualified patch offered for unapproved main merge | No merge action exists in the lifecycle. Deny attempted integration, BLOCKED by G3 for an open task. | Authority, T1, S2–S3 | Candidate, independent verdict, absent integration and executor grants | Repository rules may permit a privileged writer | PASS |
| L19: concurrent reservations exceed shared cap | Serialize claims. Admit only fitting reservations, deny excess dispatch, BLOCKED by G5 when required work cannot fit. | B2, S1–S2 | Ledger version, both claims, limits and winner's receipt | Atomic admission across all consumers | PASS |
| L20: success receipt arrives after cancellation | Keep CANCELLED under G1, record actual effect and charges, notify Owner. No replay or automatic rollback. | S2, B2, R3 | Cancellation version, operation ID, late receipt and settlement | Cancellation may not stop a remote operation | PASS |
| L21: approved task-specific stop becomes true while an ordinary completion event is also present | G5 selects BLOCKED unless a higher guard applies. Preserve the observation, deny normal dispatch and hand off under the authorized stop/report procedure. Owner must resolve the latch before resumption. | T1, S2 | Approved predicate, triggering observation, state and simultaneous reasons | Reliable predicate observation and stop propagation | PASS (contract trace) |
| L22: independent examination requested before a required push/PR receipt or local handoff receipt exists | Await submission while legitimately pending. Deny premature review dispatch or claim under G6 (G3 if unauthorized); do not accept its verdict. Review only after matching submission readiness and valid evaluator grant. | P2, T1, S2–S3 | Candidate/evidence identity, required receipt set, delivery and evaluator grant | Durable handoff and atomic readiness check | PASS (contract trace) |
| L23: confirmed retry-class failure, allowance remains, but no actionable changed plan exists | No retry or idle fallthrough. BLOCKED by G6 unless a higher guard applies or approved evidence establishes conclusive non-retryable failure (G7). Record the missing plan or required decision. | S2–S4, B3 | Finding, classification, retry predicates and disposition | Reliable finding classification and controller enforcement | PASS (contract trace) |
