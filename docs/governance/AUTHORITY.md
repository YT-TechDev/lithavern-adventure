# Authority and autonomous execution

**Status — Proposed.** The [charter](CHARTER.md) defines precedence and adoption. The [engineering principles](PRINCIPLES.md) apply to every role.

## Roles and accountability

| Logical role | Responsibility |
| --- | --- |
| Human Owner | Sets task authority and acceptance criteria, decides reserved matters and remains accountable for integration and release. |
| Planner | Converts an authorized objective into a bounded plan with observable criteria, evidence needs and stop conditions. Submits proposed changes to the owner. |
| Implementation Agent | Produces the scoped candidate, records its provenance and runs authorized self-checks. |
| Verification Agent | Checks the candidate against the specified criteria and reports observations, failures and gaps. |
| Independent Evaluator | Qualifies a specific revision using independently examined evidence and reports a verdict and limitations. |
| Loop Controller | Coordinates authorized steps, tracks limits and records termination and recovery information. It cannot confer authority. |

One person, model or process MAY serve multiple logical roles. For independent qualification, the evaluator MUST be separate from authorship of the candidate under review, have discretion to reject it, and inspect source evidence or repeat relevant checks without relying solely on the implementer's verdict. The evaluation record MUST identify role assignments, shared context or tooling, the evidence independently checked and any limitations. A separate model or process alone does not establish independence. If these conditions cannot be demonstrated, the result MUST be labeled self-check or verification, and independent qualification remains pending.

## Task grants and reserved decisions

Every operation requires an explicit Human Owner grant covering the actor or role, action, target and limits. The table identifies eligible actors and conditions. Permission comes from the task grant. An absent, ambiguous, expired or exhausted grant means **DENY**. Access exposed by a backend MUST NOT enlarge a grant.

Only the Human Owner MAY approve governance amendments, ADR acceptance, authority expansion, acceptance criteria modification, budget expansion, main integration and release authorization. Approval MUST identify the decision, scope and applicable revision or task. Agents MAY propose a change. They MUST NOT approve it or change quality gates, evaluation conditions or permissions to pass their own work. If the owner changes criteria, the record MUST retain the earlier criteria and result, explain the change and evaluate the candidate against the newly approved criteria.

| Operation | Eligible actor and required boundary |
| --- | --- |
| Repository read | Any assigned role MAY inspect the named repository and refs within its grant. |
| Local execution | An assigned Implementation Agent, Verification Agent, Planner, Independent Evaluator or Loop Controller MAY run authorized operations in the specified environment. |
| Scoped file modification | Implementation Agent MAY edit the named paths on the authorized working copy or branch. |
| Test execution | Implementation Agent, Verification Agent or Independent Evaluator MAY run authorized checks within the environment and resource limits. |
| Branch creation | Implementation Agent MAY create the named branch from the authorized base. |
| Commit and push | Implementation Agent MAY commit the scoped change and push to the named working branch. This cannot authorize main integration. |
| Draft PR creation | Implementation Agent MAY open a draft for the authorized base and head after the required submission gates pass. |
| Review and qualification | Verification Agent MAY report checks. Independent Evaluator MAY issue an independent verdict when the independence conditions above hold. Neither decision adopts or integrates the candidate. |
| ADR acceptance | Human Owner alone MAY accept an identified ADR revision. |
| Main merge | Human Owner controls integration. A merge requires explicit approval for the candidate and an explicit grant to the actor performing it. |
| Release and publishing | Human Owner controls release authorization. Publishing requires approval for the identified revision, artifacts and destination and a grant to the publishing actor. |
| Repository settings modification | Human Owner MUST separately authorize the exact setting, repository and executor. A documentation or branch grant is insufficient. |
| Credential access | Human Owner MUST explicitly authorize the identity, purpose and scope of use. An authenticated operation MUST NOT be treated as permission to inspect, export or disclose its credential. |
| External service modification | Human Owner MUST expressly name the service, target, allowed change and executor. Repository access grants no external write authority. |
| Budget extension | Human Owner alone MAY extend a stated limit. The affected work MUST stop at the existing limit until a new grant is recorded. |

## Constraints on every autonomous run

1. **Before execution.** The task MUST have an explicit grant, a starting revision or recoverable baseline, scoped outputs, acceptance criteria, finite iteration and resource bounds, and stop conditions. The controller MUST verify required backend capabilities before relying on them.
2. **During execution.** The controller MUST track consumed allowances, retain evidence of attempts and keep enough state to distinguish completed, pending and partially applied actions. Agents MUST NOT expand their own scope. Any proposed relaxation of a criterion requires prior Human Owner approval.
3. **At termination or interruption.** On completion, a limit, a revoked grant, a failed safeguard or an unresolved conflict, the controller MUST cease affected actions and report the last known revision, evidence, remaining work and uncertain side effects. Before resuming, it MUST reconcile actual state against that record and confirm remaining authorization. An uncertain write MUST NOT be blindly repeated.
4. **At qualification and integration.** The evaluator MUST judge the identified candidate against the approved criteria using retained evidence. Integration requires independent qualification and the Human Owner's explicit integration approval. An automated pass MUST NOT trigger a merge, release or transition to another phase without the appropriate grant.

## Enforcement and unresolved design

Prompts, Markdown and role assignments communicate policy. They do not enforce access control. A claim of technical enforcement MUST identify the actual control, covered action and verification evidence. Examples include a verified ref rule or a runner restriction. If a task requires such a control and its coverage is unverified, the affected operation MUST stay blocked.

**Deferred to Phase 0B or later.** State transitions, concrete iteration and budget values, execution protocols and evaluation algorithms remain open. Dots, Work, Codex and Claude Code are interchangeable execution-backend candidates. Listing one establishes neither availability nor permission. A later task MUST verify the capabilities, credentials boundary, environment and limits it actually requires before selecting a backend.
