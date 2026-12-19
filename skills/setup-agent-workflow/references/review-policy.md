# Risk-based review

Use the following procedure in the existing review section. Link to it from planning, implementation, manual review and PR preparation. Keep project commands and stricter obligations in their existing homes.

## Depth

Before the first implementation edit, estimate risk from impact, likelihood and uncertainty. For material design choices, apply the architecture check now, including for standalone tasks. Reassess against the merge-base diff, affected callers and any staged, unstaged or untracked work in scope. Explain changes in level. Escalate material unknowns, lower depth only with evidence. Use the highest applicable level on the affected boundary regardless of priority or diff size.

- **L1 Routine** — localized, understood and easily recovered. Inspect and verify the affected behavior directly.
- **L2 Behavioral** — changed behavior within known boundaries. Check standards and spec separately, including failure cases and applicable guards.
- **L3 Architectural** — changed ownership, shared contracts, persistence, concurrency or meaningful scale. Challenge design before coding and again against the implementation. Require independent scrutiny of material decisions and verify affected integrations.
- **L4 Critical** — credible severe harm or hard recovery. Add independent review, failure analysis, integration evidence and a demonstrated recovery path or explicit decision on irreversible effects.

## Review and closure

Preserve required checks, permissions and provider contracts at every level. Choose one primary provider per concern. Keep standards and spec reports separate. Use specialists for relevant code, tests, docs and security. Cover missing capabilities manually and disclose gaps. Require explicit permission before sending code to external reviewers. When a required provider is missing, a manual pass cannot satisfy that requirement. Use an authorized independent reviewer for required scrutiny. If unavailable, disclose the pending review. Optional second opinions need a distinct risk or unresolved question. Depth never grants permission to delegate, publish or mark work ready.

Validate reachable behavior against the requirement. For every confirmed material finding, retain its source and location and assign both a normalized S0–S2 severity based on impact and a disposition (open, reopened, pending verification, verified fixed, or explicitly accepted S2). A confirmed contract change can matter even when downstream harm is uncertain. Keep unverified assumptions separate and state what would resolve them. Omit incidental tool noise unless it affects a required check.

- **S0 Critical** — catastrophic loss or exposure. Block and escalate immediately.
- **S1 High** — material failure of an essential guarantee. Block until resolved.
- **S2 Significant** — demonstrated reliability, design, cost or maintenance problem. Fix or obtain explicit acceptance of the residual risk.
- **S3 Improvement** — useful, optional. **S4 Observation** — informational, usually omit.

For S0–S2 trace the cause across related paths, inverse conditions and recovery where relevant. Record the correction and regression proof. Someone other than the fixer must verify closure of S0/S1 and material behavioral or architectural S2 fixes. For other S2 fixes check focused evidence. If independence is unavailable, report the pending requirement. Keep accepted risks distinct from fixes. Reopen a finding if proof fails. Recheck affected paths and new risks only, broadening when scope changes. Revisit design if the same cause recurs.

## Verification

Implementers run focused checks. Reviewers reproduce findings. One integration owner coordinates expensive checks and records command, scope, revision, owner and result against the final state. Serialize checks sharing mutable resources. Reuse independently inspectable local or CI evidence only when the revision, working content, inputs, environment and scope match and fresh execution is not required. Rerun invalidated checks. Report blockers, accepted risks and outstanding verification before landing.
