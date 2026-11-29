# Interruption and side-effect recovery

**Phase 0B proposal for Human Owner adoption.** This document owns operation outcomes and reconciliation. The [state machine](STATE_MACHINE.md) selects the lifecycle state, including when cancellation and interruption coincide.

## R1. Write intent and outcome

Before an effectful operation, persist its unique operation ID, task and contract revision, actor, attempt, exact target, expected prior identity, requested effect, authorization reference, reservation and correlation evidence to seek. Mark dispatch in progress durably before handing control to the backend. A crash in the gap between marking and delivery can leave the outcome unknown. Concurrency protection, provider idempotency and their scope MUST be verified if relied upon. This protocol makes no exactly-once delivery guarantee.

| Operation outcome | Evidence required | Permitted handling |
| --- | --- | --- |
| Not started | Durable intent and proof dispatch was never enabled or handed off | Revalidate all guards before first dispatch. |
| In progress | Dispatch recorded, operation still attributable and outstanding | Retain reservation, observe only as authorized, prohibit duplicate dispatch. |
| Confirmed applied | Attributable durable result matching operation, target and intended effect | Record receipt and resulting identity. Advance only when lifecycle guards permit. |
| Confirmed not applied | Authoritative evidence excludes both application and later delivery of the old request | A new charged dispatch requires the retry policy, authority and allowance. |
| Outcome unknown | Timeout, lost acknowledgment, crash or conflicting observations leave application or future delivery possible | Freeze normal dispatch for the task. Retain full reservation and reconcile or hand off to the Owner. |

A partial multi-step result MUST be broken into its confirmed and uncertain effects. Preserve partial artifacts and their identity. Never equate an error response, missing local record, absent search result or quiet network with proof of non-application.

## R2. Interruption checkpoint and restart

Persist task and contract IDs, last confirmed state/version and checkpoint, baseline and candidate, completed and pending actions, outstanding intents and uncertain effects, consumed/reserved/remaining allowances, remaining grant and expiry, evidence, risks and unresolved findings. Keep the record in a recoverable location independent of the session. A terminating process may be unable to write a final note. The last durable checkpoint and pre-dispatch intents must then suffice to identify uncertainty.

1. Freeze normal dispatch. Reacquire actual local and external state using only currently permitted observation. If the grant expired, obtain appropriate read authority or escalate without probing.
2. Compare actual state with the last confirmed checkpoint, expected predecessor, branch/ref, operations and artifacts. Record discrepancies and any interleaving writer.
3. Resolve each uncertain operation from attributable source evidence. If a write may still complete, keep it pending or unknown. Escalate where observation cannot distinguish histories.
4. Reconfirm the original or newly approved grant's issuer, contract revision, actor, action, target, expiry and withdrawal status. Check whether the time window survived interruption.
5. Reconcile settled and reserved consumption across all actors and sessions under [budget accounting](BUDGET.md). No autonomous restart at an exhausted limit.
6. Match candidate SHA, artifact identities, criteria, role assignments and evidence. Retire stale qualification. Reacquire or repeat lost evidence only when authorized and affordable.
7. Record findings and the uniquely supported checkpoint. Apply the full ordered guards before resume. If any material condition is unresolved, keep the stop and hand off. Owner adjudication may close or cancel a task, arrange a new investigation or grant a different operation. It cannot turn an unobserved outcome into observed fact.

## R3. Failure-specific evidence

| Failure or operation | Reconciliation and stop boundary |
| --- | --- |
| Session interruption / process termination | Reopen the journal, inspect local durable artifacts and resolve every open dispatch. A missing process is insufficient evidence of its remote outcome. |
| Credit exhaustion | Stop affected dispatch. Reconcile actual charges and outstanding reservations, clock and validity. Additional paid use or an extension needs a new Owner decision. |
| Tool timeout / network loss / unknown remote result | Preserve request ID, expected target and bounded observations. Use authorized readback. Prevent redelivery until the original is settled or an authorized, verified idempotent reconciliation can establish the same operation's outcome. |
| Local commit | Inspect expected parent, branch history, tree and operation correlation. If the exact commit already exists and is attributable, record its SHA even if HEAD moved. A matching message alone cannot settle the operation. Do not create a second commit to discover the first. |
| Push | Record expected old remote ref, intended new SHA and branch before dispatch. Inspect the authoritative remote ref and available event/history proof. A matching ref can establish the desired postcondition. Attribute application separately. A different tip can mean another writer acted after success. Never blindly push again or force-push to reconcile. |
| Draft PR creation | Inspect all accessible open and closed PRs, matching repository, base, head branch, submitted SHA, correlation marker and operation window. Refresh a unique match by PR identity. Reuse its receipt only if attribution holds. Absence or multiple plausible matches leaves uncertainty. Never open a second PR to test for success. |
| Stale authorization / baseline divergence | Stop. Resolve applicable decisions and compare exact authorized base with observed ref. Separate grant required for a new base. No silent rebase. |
| Concurrent modification / partial artifacts | Inspect predecessor versions, changed paths, artifact digests and writer evidence. Preserve confirmed pieces. Freeze on mismatch. Overwrite, deletion, rollback and external repair each require an explicit suitable grant. |
| Lost or incomplete evidence | Identify affected criteria and original inputs. Recover verifiable originals or run permitted checks against the correct candidate. Keep those gates unverified until sufficient evidence exists. |

A safe repeat requires positive evidence of non-application and no remaining old delivery, or separately demonstrated operation-specific idempotency covering this exact request, target, deduplication window and outstanding deliveries. Even an idempotent reconciliation requires explicit authority and budget and cannot advance normal work while the effect is unknown. A new key, generic retry flag or controller-generated correlation marker alone provides no deduplication. Record late receipts against their original operation, settle the ledger and report any residual effect after cancellation. The terminal disposition still holds.
