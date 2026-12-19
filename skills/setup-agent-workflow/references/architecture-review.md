# Architecture review

Place this conditional procedure in the workflow's review section. Link it from specification and standalone planning. Use existing decisions and PR sections for results.

## Before implementation

For material design decisions, identify the required guarantee and who owns it. Check the existing design, platform and dependencies first. Compare the simplest viable alternative against the same guarantees. Before editing, briefly state the choice, trade-off, remaining risk and proof in the existing plan, brief or progress update. Raise unresolved business, trust, cost, data or hard-to-reverse choices before committing to them. Reserve ADRs for consequential, surprising trade-offs that are hard to reverse.

## Against the change

Trace the actual diff through affected callers and boundaries. Compare guarantees with the plan, including design introduced during coding. Apply only relevant questions at either stage.

- **Knowledge and ownership.** Identify the authoritative fact, independent inputs and derivable representations. Could they disagree? Trace who maintains consistency. Show what breaks if a value or safeguard is removed. For compatibility claims, cite a consumer or contract. Treat hypothetical consumers as uncertainty. Snapshots, caches and separate trust boundaries can justify similar representations. Demonstrate a shared reason to change before consolidating. Propose an abstraction only with evidence of stronger invariants, simpler callers or reduced change cost.
- **Lifecycle and failure.** Trace creation, changes, retention and disposal of new state. Examine partial failure, conflicting operations, retries and recovery. Identify the distinct guarantee of each mechanism and reuse fitting infrastructure.
- **Scale.** Explain how cost grows. When practical impact or an added optimization is uncertain, measure a representative baseline before changing it. Compare alternatives and verify correctness as well as cost.
- **Reversibility.** For routine changes, summarize reversibility briefly. For each material decision identify affected consumers, data and operations, what survives a revert, recovery steps and how to verify them. Use one-way or two-way and state any conditions, compatibility window or point of no return. Carry the highest merge danger and distinct material exceptions into PR preparation.

Report decisions and evidenced problems only. Skip empty checklists.
