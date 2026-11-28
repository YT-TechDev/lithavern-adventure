# Lithavern Adventure charter

**Status — Proposed for Human Owner adoption.** A draft PR or a successful evaluation does not adopt this charter.

## Identity and missions

Lithavern Adventure is an open-source, Rust-centered, physics-driven voxel survival sandbox. Its product mission is to build a playable game whose simulation rules players can learn and whose systems contributors can extend. Its research mission is to test how well Autonomous Loop Engineering can plan, implement and evaluate bounded changes under human ownership.

## Scope and non-goals

Product work covers gameplay, simulation and the engineering needed to build, run, test and extend the game. Research work covers bounded development tasks, their evidence, resource use and failure modes. Phase 0A establishes governance only. Engine selection, a final technology stack, gameplay implementation and an autonomous execution platform are outside this phase.

The intended documentation areas are `docs/governance/` for governance, `docs/architecture/` and its `adr/` directory for architecture and decision records, `docs/loop/` for execution design, `docs/verification/` for qualification, and `docs/game/` for game design. Contributors SHOULD add documents when a decision or user need justifies them.

## Product and research decisions

For work serving both missions, the task record MUST distinguish product acceptance criteria from the research question and observations. An unsuccessful experiment MAY yield a publishable finding. Its implementation MUST still meet every applicable product criterion before integration. A working feature alone cannot establish that the development method produced it reliably.

Research MUST preserve product quality, safety, correctness and license compliance. Where objectives conflict, participants MUST protect safety and correctness, stay within human approval boundaries and stop the affected work if those conditions cannot be met together.

## Open-source development

The project distributes its own code under the [repository license](../../LICENSE). Contributors MUST establish the provenance and permitted use of third-party code, assets and data, and preserve applicable notices. Material with unresolved rights MUST stay out of the candidate. Project decisions and reproducible evidence SHOULD be available for public review. Public records MUST exclude credentials, private data and material the project lacks permission to redistribute.

## Success criteria

- **Product.** Each claimed gameplay milestone MUST identify a playable scenario, the expected observable behavior and evidence from the candidate revision. A claim of extensibility MUST demonstrate a concrete change and verify the existing behavior it must preserve.
- **Research.** Each reported loop result MUST identify the question, starting revision, authorization and limits, acceptance criteria, observed outcome, resource use and known limitations. An independent evaluator MUST be able to trace the verdict to retained evidence. Missing observations MUST be marked unverified.
- **Adoption.** A product or research result MAY inform a human decision. Neither result grants permission to integrate or publish.

## Authority of these documents

MUST and MUST NOT express requirements and prohibitions. SHOULD expresses a recommendation. A departure calls for a recorded rationale. MAY expresses an option within existing authorization.

This charter governs mission, precedence and amendment. [AUTHORITY.md](AUTHORITY.md) governs roles, permissions, approvals and loop boundaries. [PRINCIPLES.md](PRINCIPLES.md) governs engineering choices within those boundaries. Precedence is charter, authority, principles, then downstream ADRs, plans and task instructions. A task MAY narrow a permission or impose stricter criteria. If instructions conflict, participants MUST stop the affected action, record the competing provisions and request Human Owner resolution. Precedence cannot supply a missing permission.

## Ownership and amendment

The Human Owner is accountable for governance adoption, authorized product risk and integration decisions. Any contributor MAY propose an amendment in a reviewable change identifying the affected provisions, rationale, evidence, consequences and downstream decisions needing reconsideration. The Human Owner MUST explicitly approve the identified revision and record the decision before it takes effect. Initial adoption follows the same process. Review, adoption and main integration are distinct decisions under [AUTHORITY.md](AUTHORITY.md). Until adoption or amendment, a proposal grants no new authority.
