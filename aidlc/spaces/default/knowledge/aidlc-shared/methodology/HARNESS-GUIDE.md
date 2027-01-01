# Harness Engineering · Lifecycle controls

H1–H7 are cross-cutting disciplines proposed for applying Harness Engineering principles. They are neither AWS stages nor an official OpenAI classification. The project owner is accountable for authorizations. The roles below operate controls and present evidence according to the [roadmap](ROADMAP.md). E and R paths follow the [catalog](ARTIFACT-MAP.md).

## Applying H1–H7 to project skills

Use the [project skill record](INTEGRATION-GUIDE.md#project-skill-record) during the applicable [roadmap steps](ROADMAP.md#project-skills-across-phases). H1–H2 establish official provenance, revision, project scope, and minimum access. H3–H4 connect the intended procedure to approved criteria and architecture boundaries. H5 checks actual results on a representative task. H6–H7 capture failures, improvements, and changes in effectiveness. Reuse existing evidence and decisions.

## How to assess maturity

For each control and environment, record the highest demonstrated level with source, owner, date and limitation. Separate components supported by different evidence.

| Status | Minimum evidence |
|---|---|
| Pending | Need identified, no applicable rule |
| Documented policy | Current rule and owner can be located |
| Implemented/configured | Inspectable configuration or mechanism |
| Independently verified | A third party or reproducible independent check confirms the effect and limits in the version examined |
| Operational and maintained | History of use, reviews and corrections demonstrates continuity |
| N.A. | Scope-based justification and condition for reassessment |

## H1 · Context Engineering

**Curator · PRE, Initialization and all changes.** Use decisions, rules and sources to produce concise navigation in `AGENTS.md` and a map in `E/knowledge/aidlc-shared/`. Use stable names, owner, version and date. Consult only the relevant passage. Confirm links, precedence in the [entry guide](README.md) and exclusions through [PRE.6](SETUP-CHECKLIST.md). In a conflict, show the versions to the owner, correct the reference after the decision and preserve the history.

## Context retrieval and update invariant

Use the repository [phase and stage context hierarchy](../../../../../../context/README.md) only as a navigation and compact-memory layer. Identify native intent and stage state first, then load the active phase and stage summaries, necessary upstream context, and authoritative evidence. Never concatenate the complete tree. Update affected summaries in the same work unit as material decisions, designs, stage results, specification changes, blockers, or verification outcomes. Keep native state, artifacts, approvals, and audit history authoritative; keep sensitive data out of context.

## H2 · Governance Engineering

**Owner and maintainer · PRE, Initialization and each gate.** Compare scope with `E/memory/project.md`, effective permissions, hooks and `R/audit/`. Limit agents to authorized, reversible, local actions. Restrict data and secrets. Require specific authorization for network use, destructive operations, spending, remote changes, merges and production. Do not circumvent blocks by other means.

Compare the session with the declared configuration. Check decision and review receipts against the current artifact. If protection cannot be demonstrated, record the gap, contain exposure and request resolution. Revalidate after changes to scope profile, permissions or environment.

For per-repository GitHub Projects, follow the [canonical Project guide](PROJECTS-INTEGRATION-GUIDE.md). The first private repo-linked Project is a custom prerequisite after Challenge approval and before native 0.1. Check the current official MCP schema and runtime permission; one-time authorization is limited to the named repository and routine stage synchronization. Unsupported or uncertain writes remain pending and are never bypassed.

## H3 · Specification Engineering

**Product and quality · Ideation, Inception and subsequent reviews.** Link hypothesis, evidence and decision to permanent IDs for requirements, stories, criteria, applicable ADR or contract, Unit, code, test and acceptance. In `R/inception/` and `R/construction/`, check completeness, clarity, owner, scope, observable test and open assumptions. Examine sensor results and `traceability.json` targets in both directions. Correct behavioral deviations or submit a specification change for approval and verify again.

## H4 · Architecture Guardrails

**Architecture and security · Inception through Operation.** Translate risks and NFRs into limits on modules, data, dependencies, privacy, validation, tenant and environment isolation, secrets and least privilege. In `R/inception/domain-design/decisions.md` use ADR-NNN with Context, Decision, Consequences and Alternatives Rejected. Compare alternatives, costs and impacts. Distinguish security obligations from implementation preferences.

After technical approval, link rules to static analysis, lint and architecture tests in continuous integration. Demonstrate rejection of a prohibited dependency and acceptance of permitted use in an authorized environment. For deviations, correct the source or request a bounded exception with owner, risk, compensating control, approval, validity period and removal plan. Review when the contract changes or the exception expires.

## H5 · Verification Engineering

**Quality and independent reviewer · plan in Inception, execute in Construction and Operation.** For each risk and AC, identify scenario, setup, input, expected result and actual evidence. Cover success, errors, boundaries and dependency failures. Combine unit, integration, end-to-end, security, accessibility, responsive layout, performance and cost tests according to exposure and native minimums.

Run the authorized command and retain version, environment and results in `R/construction/build-and-test/test-results.md` and controlled references. Complete only with demonstrated criteria, passing applicable checks, current documentation and independent review with no open critical findings. A sensor recommendation does not block progress. Never report a missing or blocked test as successful. Reopen affected evidence after changes.

### Database consistency check

For projects using a database, apply the [same-work-unit rule](ARTIFACT-MAP.md#same-work-unit-rule) to every affected change. For projects without a database, record **Not applicable** in the existing assessment.

1. Identify changed objects from the design, migration, schema, and persistence diff. Check that each affected view includes the reason, source revision, and status. For proposals, verify consistency with the native specification and keep implementation claims open.
2. Compare the documented physical model against the implementation using a schema diff, migration inspection, targeted tests, or authorized read-only metadata introspection as appropriate. Check keys, types, constraints, indexes, and access rules where applicable. Confirm that renamed or removed objects have no stale references.
3. Compare diagram edges and cardinalities with actual storage and application rules. Trace mapped fields in both directions through queries and transformations. Use synthetic fixtures for behavior checks, including applicable denial and failure cases.
4. Record expected and observed results, method, revision, target, date, and sanitized evidence in the existing verification results. Flag any unverified state and its impact. Keep the database change incomplete until the affected documentation is current and consistency is verified. Correct discrepancies and rerun affected checks.

## H6 · Feedback Loops

**Implementer and separate reviewer · every execution, especially Construction.** Understand the requirement, plan, execute and verify. Reproduce failures, diagnose, correct within scope, repeat checks and regression tests, submit for review and deliver evidence. Respect workflow stops and the attempt limit in `E/memory/project.md`. If no limit exists, agree on one with the owner before repeating indefinitely. Escalate security risk, material change, missing critical information or exhaustion of the limit with reproduction steps, attempts and a proposed solution.

In native results, collect the failure, confirmed or unknown cause, correction, checks, residual risk and suggested improvement. Use the AI-DLC diary when enabled. For recurring issues, propose a verifiable change to an instruction, test or tool. Apply learning admission and conflict checks before promoting approved practices to memory. Confirm effectiveness at the next occurrence.

## H7 · Continuous Governance

**Delivery, product and operations · from PRE onward, at each review, release and incident.** Compare decision, requirement, contract, behavior, test and documentation. Investigate behavior with no source, obsolete requirements, missing tests or architectural drift. Initiate correction in the applicable workflow, preserve decisions and update source, date and owner. Reassess exceptions and documents after changes or incidents and at the frequency approved by the owner.

Apply the [Project synchronization contract](PROJECTS-INTEGRATION-GUIDE.md#synchronization-contract) after native state and evidence are recorded. The Project is a projection: verify updates by read-back and never treat a card move as native approval or completion.

When infrastructure exists, check build integrity, tests, dependencies, security, architecture and traceability in CI and during promotion. A failed mandatory check or missing evidence blocks release. Require an identifiable version, review, human authorization, rollback, monitoring and support. Do not assume permission to merge or deploy automatically.

At each applicable review, release, recovery, or incident, compare the database revision and changes with all affected documentation and [H5 evidence](#database-consistency-check). Include the consistency check in existing project automation where available. Inspect omissions and stale diagrams or mappings during review. Record drift, owner, and corrective action in the existing record. Require fresh evidence after correction before closing the change or claiming release readiness.

### Measure without estimating nonexistent results

Use `R/audit/` records, reviews, defects, tests and native usage summaries when available. Define cohort, window, unique task, unit, coverage and owner before comparing periods. Count each task once, including after revisions. A zero denominator, absent telemetry or incomplete attribution requires marking data as unavailable or partial.

| Measure | Calculation and source |
|---|---|
| Acceptance | Tasks accepted among those submitted for review in the same cohort, according to decisions |
| Escaped defects | Defects discovered after acceptance divided by all defects found for the same tasks by the cutoff date |
| Rework | Corrective effort after review divided by total measured effort |
| Elapsed time | Start to acceptance per task, indicating waits and tasks still open |
| Tokens and cost per acceptance | Report total consumption and divide tokens and costs attributable to the cohort, including attempts, by the number of accepted tasks. Use actual consumption and billing. |
| Gaps | Count of distinct specification or linkage issues unresolved at review |

In `R/operation/`, associate version and period with adoption, activation, conversion, retention, satisfaction, revenue, infrastructure costs, reliability, abuse and security and isolation incidents. Using actual data and risk assessment, owners approve objectives, window, alert thresholds, severity, contacts and response deadline. When a breach is detected, activate the authorized procedure, protect data, confirm recovery and review causes and controls. Escalate serious security concerns immediately, even without historical data.
