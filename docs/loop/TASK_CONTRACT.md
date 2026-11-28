# Task authorization contract

**Phase 0B proposal for Human Owner adoption.** This document owns the inputs to admission. The [charter](../governance/CHARTER.md), [authority](../governance/AUTHORITY.md) and [principles](../governance/PRINCIPLES.md) govern their interpretation.

## T1. Admission record

Each row is a named field or field group. R means every named item is required. C means the item is required when its stated condition holds. An explicit empty set or inapplicability with a reason is valid only where the row permits it. Missing, ambiguous, stale, unverifiable or contradictory required values MUST deny admission or stop the affected work. Missing optional authority always denies the operation. The Controller MUST validate the whole record before admitting work. A draft, template, credential, PR, previous grant or actor's assertion cannot supply an approval.

| Field | Need | Meaning and validity test |
| --- | --- | --- |
| Task ID / contract revision | R | Stable unique task key and immutable revision. Resolve both to the approved content, including all referenced policies. |
| Parent task or phase | R | Identify lineage and phase, or explicitly record a root. A parent contributes no inherited grant. |
| Repository / starting revision | R | Canonical repository identity, target ref and full immutable base identity. Verify the expected relationship with the observed ref. |
| Governance revision | R | Exact adopted sources and adoption evidence. Resolve any applicable accepted decisions by revision. |
| Owner approval | R | Attributable, retrievable decision binding this revision, actors, operations, targets and limits. Verify issuer, effective time, expiry and current revocation status. |
| Actors / roles | R | Identify accountable principals, each assigned governance role, candidate authorship and evaluator eligibility. Pending assignment denies that role's actions. |
| Allowed actions / targets / paths | R | Enumerate actor-action-target tuples with environment, repository, refs and path bounds. Resolve real destinations before acting. Empty sets authorize no matching action. |
| Prohibited operations | R | Enumerate task exclusions and retain inherited prohibitions. A denial takes precedence over a matching allowance. |
| Credential use | R | Name identity, purpose, operation and resource boundary or explicitly require none. Authenticated use gives no right to inspect or export credential material. |
| External services | R | Name service, target, actor and read/write effects or specify none. Account access grants no implied service operation. |
| Grant validity | R | Identifiable activation and expiry, revocation source, clock and means of freshness checking. Check at admission, dispatch, recovery and acceptance of a result. |
| Objective / scope / non-goals | R | Observable outcome, bounded work and explicit exclusions. These MUST agree with the action table. |
| Expected outputs | R | Named artifacts or observations, destination and expected identity scheme. Allow an explicitly read-only outcome. |
| Product acceptance criteria | R | Stable IDs, observable behaviors and pass conditions for all applicable product requirements. For non-product work state why and specify deliverable criteria instead. |
| Research question | C | For research, state a separately answerable question and observations. Otherwise mark non-research. An informative failure cannot waive a product criterion. |
| Required evidence / gates | R | For each mandatory criterion give the procedure, expected observation, admissible evidence and submission or qualification gate. Identify environment and variability where relevant. |
| Independence | R | Specify author/evaluator separation, ability to reject, direct checks, disclosure and handoff. A self-check cannot fill this requirement. |
| Iterations / retries | R | Finite attempt ceiling including the first attempt, retry ceiling, eligible classes and progress rule. Zero retries is valid. Follow [accounting](BUDGET.md). |
| Resource / time limits | R | Finite resource envelope and elapsed deadline with units, meter, reservation policy and coverage. Justify conditional dimensions and specify how in-flight work stops. |
| Stop conditions | R | Observable task-specific stop and stagnation predicates supplement the [transition contract](STATE_MACHINE.md). For each task-specific stop identify the observation, triggering condition and evidence; classify it as a global stop on normal dispatch under S2. Distinguish ordinary successful stage-exit events and the explicitly allowed subsequent checks from global stops. Identify permitted stop/report operations and their allowances. Define how retryability is decided before work. |
| Required backend capabilities | R | Operation-specific capabilities, required evidence of coverage and any preapproved narrower mode. Unproven mandatory coverage blocks that mode. |
| Final report | R | Required claims, disposition, evidence, actual usage, gaps and pending effects. Preserve failed outcomes. |
| Artifact / candidate identity | R | Specify immutable identity fields for artifacts and exact Git candidate SHA where applicable. The actual values MUST be recorded as produced, before checks can attach. |
| Handoff destination | R | Authorized recipient, channel, permitted disclosure and checkpoint at which this actor's work ends. Specify required submission operations, matching immutable candidate/evidence identities and the receipt proving delivery to that destination for S3 readiness. For local/read-only work explicitly identify the applicable artifact/observation and receipt instead of remote operations. |
| Completion / remaining obligations | R | Observable closure conditions, outstanding decisions, their owners and reporting on incomplete work. Explicitly record none when there are no outstanding items. |

## T2. Changes

An assigned Planner MAY reorder allowed steps, refine a method or choose an already approved narrower mode when targets, rights, criteria, evidence, safeguards, identity bindings and remaining allowances still hold. Record the plan delta, reason and charged attempt before dispatch. A new proposal that needs different terms MUST stop for an explicit, version-bound Owner grant. Examples include changing the baseline, actors, phase, deliverable, quality gate, paid use or limit. Preserve prior terms, results and consumed allowance. Re-evaluate affected evidence under the new terms. No actor can approve its own exception to a reserved decision.

## T3. Filled example (fictional and inert)

All identities and observations below are illustrative. The fixture's approval reference cannot authenticate a Human Owner. This example MUST fail admission in a real environment.

| Field group | Example value |
| --- | --- |
| Identity and lineage | Task FIX-17, revision 1, root documentation exercise. Repository fixture/docs in a disconnected disposable copy. Base ref main at `1111111111111111111111111111111111111111`. Governance fixture G1 at that base, fictional adoption record D1. No applicable ADR. |
| Approval and validity | Fictional Owner O, decision D2 approving precisely FIX-17/r1. Valid 2030-01-01 10:00–10:30 UTC, subject to earlier revocation in the fixture decision register. Read register on each validity check. Require reliable UTC and elapsed clocks. |
| Assignments and grants | O issues decisions. A is Planner, Implementation Agent, Verification Agent and Controller. A may inspect the baseline, plan, edit only manual/start.md, make one or more bounded local candidate commits on pre-existing branch fixture/start, perform the listed checks and maintain private task evidence in the disposable environment. B is a non-author Independent Evaluator with read-only access to the candidate and source evidence. B may repeat the two checks, reject the candidate and append its own decision to the private task record. All three may read the local grant register and append their assigned receipts to the task record. O may receive the report and record closure locally. |
| Exclusions and access | No network, credentials, external service, branch creation, remote write, integration, publication, agent spawning or other repository path edit. No paid resources. |
| Objective, outputs and boundaries | Clarify a single startup instruction in manual/start.md. Produce a local Git candidate, its document blob identity and a private check report. Preserve command bytes, runtime and all other manual content. This documentation-only exercise has no gameplay acceptance criteria or research question. |
| Criteria and procedures | D-C1: show the existing command as one fenced line. Inspect the rendered block and compare that line byte-for-byte with the command in the base. D-C2: compare base and candidate trees and require the changed path set to equal {manual/start.md}. Both gates are mandatory for submission and B's qualification. Identical local inputs, no random steps. |
| Evidence and independence | Retain base, candidate SHA and blob ID, commands, rendered excerpt, tree diff, check observations and role disclosures. B independently reads both trees and repeats both checks with authority to reject. Record shared checkout tooling. |
| Limits | Two total attempts, one retry solely for a localized D-C1 formatting finding with a new repair hypothesis. Stop on recurrence without a newly satisfied criterion (stagnation under G5). A successful formatting check is an ordinary stage-exit observation, not a global stop; only the listed checks and handoff may follow. Maximum 30 elapsed minutes including waits, one active operation, 24 local tool calls across all actors, B's review limited to five minutes, zero model calls, financial spend and service calls. Reserve worst-case calls and time including review before dispatch. |
| Capability conditions | Require verified path isolation, local-only operation, reliable clock and enforced deadline, shared atomic call reservation, durable receipts, bounded review and independent read access. No alternative mode. Missing proof, expired grant, conflict, missing evidence or cap preventing the next required operation triggers the applicable stop rule. |
| Handoff and closure | After both self-checks pass, A delivers the exact candidate and report to B through the authorized local record, with a recorded delivery receipt binding the candidate SHA, blob and report identity; no remote submission is required. B begins independent examination only after that readiness is established and records criterion results, evidence and limitations for O. O closes the task only after independent PASS and receipt of the report. Final report includes attempts, consumed/reserved/remaining resources, uncertainties and outstanding findings. No integration requested. Record any unresolved decision with O. |
