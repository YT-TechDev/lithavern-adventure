# Resource accounting and termination

**Phase 0B proposal for Human Owner adoption.** This document owns allowances, progress measurement and charging. The [task contract](TASK_CONTRACT.md) sets values. The [state machine](STATE_MACHINE.md) selects the stop disposition.

## B1. Admission and meters

Every execution mode MUST have finite total attempts, retries, elapsed duration, concurrency and a finite work allowance in units that bound its actual operations. Include the initial attempt, planning, checks, review and handoff within the applicable grants. A grant ending at submission MUST identify later review as a separately authorized obligation. Session change, waiting, replanning and provider change MUST NOT reset a clock or ledger. Record counter units, source, scope, observation lag, reservation method, and the evidence for each required bound.

| Dimension | Contract and coverage |
| --- | --- |
| Attempts / retries | Both mandatory. Count the first attempt once. Count every replacement attempt against the total, including after suspension or contract revision. A replacement after failure also consumes one retry, including a changed approach. Reserve both together. |
| Elapsed time | Mandatory. Set an absolute end and a reliable elapsed-time basis including suspension. Use the earlier applicable expiry. Require a proven bound on in-flight duration or independently verified expiry/cutoff for a hard deadline. |
| Parallel execution | Mandatory maximum simultaneous operations, including child work and independent reviewers drawing on the task. Set one for serial operation. Account for internal fan-out or disallow the backend mode. |
| Tool executions | Count dispatches, including failed calls, probes and child calls. Specify finite caps where calls are the work unit or a required constraint. |
| Models and tokens | If used, identify permitted models/classes, call units and any mandatory input/output/total limits. Estimated tokens or delayed telemetry are observations. They establish a hard bound only with verified worst-case coverage. |
| Credits / financial cost | Specify permitted spend, currency or credit unit, pricing basis and funding boundary where applicable. Paid use requires explicit authorization. A no-purchase grant supplies no permission to top up credits. |
| External services | If used, specify service, operations and any quotas, fees, outstanding requests and rate windows that affect the grant. Provider quotas may cover a different population or interval. |
| Reviewer effort | Bound authorized review work in time, passes or operations where assigned. Record human effort as observed or unknown. A time estimate cannot enforce a human time cap. |

For each conditional dimension, record applicability, whether it is a mandatory cap or reporting-only, and why. An unavailable meter MUST be labeled unavailable. A direct counter, a conservative verified upper bound, and an estimate MUST be distinguishable. For a required cap, admission needs evidence that the mode can prevent overshoot, including concurrent and in-flight use. Otherwise select only an independently verified, already authorized narrower mode, or block. Project-wide default numerical allowances are outside this proposal.

## B2. Shared ledger

For each additive dimension keep the approved limit L, settled consumption C and outstanding upper-bound reservations R. Spendable allowance is L minus C minus R. Values in different units MUST NOT be added. Also track deadlines and simultaneously held slots. Index ledger entries by task, contract revision, attempt and operation. The history spans all revisions of the same task.

1. **Reserve before dispatch.** Check current grant, expected ledger version, remaining deadline and worst-case incremental use including cleanup and required verification. Atomically reserve all affected dimensions and a slot, or reserve none. Concurrent actors MUST use the same authoritative ledger. If atomic shared reservation cannot be verified, serialize with a verified single writer or block.
2. **Charge what started.** Commit the attempt at its first admitted planning step. Charge a tool dispatch even when the call fails or times out. Reserve retry and attempt counts before starting a retry. A plan refinement inside an attempt still consumes its actual work units. Dispatch IDs prevent repeated receipt accounting.
3. **Settle once.** Convert the observed use for each reservation to settled consumption, release only proven unused amounts and free slots only after confirmed completion or cessation. If a reservation is held for later mandatory checks it cannot fund extra execution. A measured overrun is a failed safeguard: stop, preserve the true usage and notify the Owner.
4. **Stop at the boundary.** Deny any operation whose required reservation cannot fit. An attempt cap prohibits opening another attempt. Already reserved checks in the final attempt may finish while other guards hold. The elapsed deadline or loss of authority stops further dispatch immediately. Quiesce or cancel in-flight work only through authorized controls, record anything still running and retain its reservation.
5. **Reconcile uncertainty.** Retain the full outstanding worst-case reservation until evidence resolves ambiguous use. If no trustworthy upper bound exists, freeze the affected mode and mark consumption unknown. The Controller distinguishes an unproven balance from confirmed exhaustion. Reconciled evidence can resolve the former. Only an Owner decision can lift a stop for the latter. Recovery MUST reconcile operation and ledger receipts together before permitting any dispatch. A late receipt after cancellation can settle a charge without reopening the task.
6. **Extend by decision.** Only a recorded Owner decision for the task, dimensions, increment, validity and revised limit permits an extension. Preserve original limits, consumption, pending reservations and stop reason. Validate the revised contract before use. A fresh session or another actor cannot issue an extension.

## B3. Progress and stagnation

Before execution specify a progress observable, equivalence rule for recurring findings and a finite no-improvement threshold. For example, compare the set of unsatisfied mandatory criterion IDs and normalized failure observations over a fixed number of charged attempts. Preserve negative evidence, new regressions and residual risks. A different candidate hash, longer output or repeated assertion alone is insufficient.

At each attempt boundary record the starting and ending observations, evidence for the delta, outstanding findings and a testable change for any retry. Reaching the threshold stops further attempts under G5 even with money or time remaining. Missing information for a progress decision stops the decision under G6. Resumption after stagnation requires an Owner decision and a bounded revised plan. Detailed scoring belongs to Phase 0C. Phase 0E must qualify the meters, reservations, cutoff and concurrency controls used by a proposed backend.
