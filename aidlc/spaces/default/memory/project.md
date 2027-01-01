# Project-Level Rules

> Project-specific specialisation and corrections. Loaded after `org.md` and
> `team.md` as strict-additive guidance.
> Populated by practices-discovery and the self-learning loop.
>
> Use sparingly: most teams don't need a project layer. Reach for it
> only when this specific project needs stable, durable guidance beyond the
> team practice (for example, package-specific release checks or an additional
> regression suite for a legacy component).

## Way of Working

<!-- Project-specific specialisation. Example: -->
<!-- This monorepo requires package-scoped branch names and a package owner -->
<!-- review in addition to the team's normal merge policy. -->
<!-- A project that merges into another branch than team.md names says so on its own line, read before team.md's: -->
<!-- - **Integration branch**: develop -->

## Walking Skeleton

<!-- Project-specific specialisation. Example: -->
<!-- The walking skeleton must exercise the legacy service adapter as well -->
<!-- as the new service boundary. -->

## Testing Posture

<!-- Project-specific specialisation. -->

## Guard Policy

<!-- Project-specific. Mode: strict, relaxed, or off. Strict here holds for every intent, whatever one person asks in chat; relaxed or off here applies to every intent whose policy came from its scope, unless the person sets another; changing this line changes it. A section under the retired Change Control heading, written by an earlier release, is still read. -->

## Deployment

<!-- Project-specific specialisation. -->

## Code Style

<!-- Project-specific specialisation. -->

## Tech Stack

<!-- Technology choices locked for this project. -->

## Decided

<!-- Decisions made in earlier stages that should not be re-asked. -->
<!-- Format: DECIDED: [decision] (Stage [slug], [date]) -->

## Scope Overrides

<!-- Custom scope rules for this project. -->

## Forbidden

<!-- Populated by practices-discovery affirmation gate. -->
<!-- Format: - NEVER [behavior] (affirmed [date]) -->
<!-- Example: - NEVER throw exceptions across service layer boundaries (affirmed 2026-05-17) -->

## Mandated

<!-- Populated by practices-discovery affirmation gate. -->
<!-- Format: - ALWAYS [behavior] (affirmed [date]) -->
<!-- Example: - ALWAYS use Result<T,E> for fallible operations in service layer (affirmed 2026-05-17) -->

## Corrections

<!-- Project-specific corrections from human feedback. -->
<!-- Format: NEVER/ALWAYS [behavior] (learned [date]) -->

## Persistent context retrieval and maintenance

- Identify the repository, active space, native intent/state, active stage, and authorized task before retrieving project context. Do not create an intent to read context.
- Read the concise shared project context and the repository `context/README.md` navigation map. Load only the relevant phase index, current stage context, necessary upstream/domain context, and authoritative artifacts or evidence; never load the full tree by default.
- When exact or safety-critical facts matter, inspect native records, approved specifications, source, or evidence. Reconstruct only the minimum missing context from authoritative sources and mark uncertainty instead of guessing.
- Update affected compact context summaries in the same work unit as material decisions, design, stage results, specification changes, blockers, or verification outcomes. Link canonical evidence, replace stale summaries, and record the next action.
- Keep the starter tree unpopulated. Do not store secrets, personal data, raw production records, private references, or private reasoning. The context hierarchy and decision index never replace native workflow state, approvals, artifacts, or audit history. For concurrent intents, associate each initiative-specific context file with its native intent ID in a separate linked path such as `context/intents/<native-intent-id>/`; never overwrite another intent's context.

## Bounded agent autonomy

Human-directed project policy, 2027-01-01. Applies within the authorized task and workspace, subject to higher-priority instructions and native AI-DLC gates.

- Agents may create, edit, organize, refactor, review, test and repair project files within scope. Complete routine reversible low-risk work without confirmation; use existing context, record material reversible assumptions, and continue.
- Consolidate necessary questions at one focused checkpoint when feasible. Ask for a high-impact decision, missing critical information, a genuine blocker, or a mandatory gate. Never fabricate approval or evidence.
- Require specific human authorization for business strategy, major scope changes, architecture decisions, irreversible or destructive operations, and release readiness. Preserve all mandatory AI-DLC gates. When Construction offers its native Continue automatically choice, use it only as authorized for that work and record the actual choice through the framework; never manufacture an approval or alter engine state by hand.
- Do not access unrelated personal files, modify external files or global configuration, disclose secrets, upload files, make remote Git changes, deploy to production, make payments, or perform destructive operations without specific human authorization. Do not bypass boundaries using links, junctions, other shells, plugins or external tools. Network execution requires separate authorization.
- Verify changes with checks appropriate to the work, inspect relevant changes, report results and limitations, and use native decision logs and memory for decisions and traceability. Stop at required human gates.

## Specification engineering

- Use native intent artifacts: requirements-analysis/requirements.md and traceability.json; user-stories/stories.md; domain-design/decisions.md; contract-design/contract-summary.md; units-generation mappings; and Construction design and test results. These paths are relative to the relevant intent's inception or construction directory and exist only when their stages run. Do not maintain a parallel registry.
- Preserve native permanent FR and NFR identifiers, US story identifiers, ACx.y.z acceptance identifiers, U unit identifiers and ADR-NNN identifiers. Within the native source record, give each requirement a named human owner, status and source link. Identify business hypotheses and customer evidence with stable identifiers or durable source links, owner, date and validation status; do not call an assumption validated without evidence. Link hypothesis and evidence to requirements, stories and criteria, relevant ADRs and contracts, implementing units and verification results. Mark missing links and justified non-applicability explicitly; preserve identifiers and supersession history when items change.
- Before submitting specifications for the applicable native approval gate, check completeness, unambiguous language, testability, scope consistency, source evidence, ownership, and unresolved assumptions. An unvalidated hypothesis is not evidence; record its risk and required validation. Resolve material gaps or present them to the human at the gate.
- When behavior differs from an approved specification, document the discrepancy and evidence in the native record. Correct the implementation or obtain explicit approval for a specification change through the applicable native gate, then update traceability and verification. Never silently alter a specification or weaken a test to obtain a pass.

## Architecture guardrails

- Mandatory security outcomes: define module responsibilities and permitted dependencies, assign data ownership, enforce tenant isolation and least privilege, validate untrusted input at boundaries, protect secrets and separate environments. Establish and verify concrete controls appropriate to the approved architecture and threat model; do not expose secrets in artifacts or logs.
- Record significant decisions in the native inception/domain-design/decisions.md as sequential ADR-NNN entries with Context, Decision, Consequences and Alternatives Rejected. Add decision owner, status, date, evidence, affected requirement IDs and links to superseding decisions. Human approval is required for architecture decisions under the autonomy policy.
- Prefer simple solutions with clear responsibilities; abstraction style and implementation mechanisms remain flexible until justified. Do not select a stack or create speculative infrastructure.
- Once architecture and stack are approved, translate dependency boundaries, prohibited patterns and security constraints into executable checks in the native sensor and CI workflow. Name an owner, a verification command and failure response for each rule. Document any exception with rationale, scope, accountable owner, risk, expiry and human approval where required; track remediation and remove it when resolved. Never suppress a failing check without an approved, traceable exception.
- Open decisions requiring evidence: tenant and data boundaries (customer needs, data flows and threat model); component boundaries and contracts (approved requirements and interaction scenarios); deployment environments and secret handling (security and operational needs); stack (approved constraints, alternatives and trade-offs); performance and cost targets (usage evidence and business constraints). No choice or evidence is implied here.

## Continuous database documentation

- Apply the [database documentation policy](../knowledge/aidlc-shared/methodology/ARTIFACT-MAP.md#database-documentation) whenever the project uses a database. Otherwise mark it **Not applicable** in the existing scope assessment and skip database files. Reassess when persistence needs change.
- Every agent that designs, creates, modifies, renames, or removes a schema, collection, table, entity, column, field, relationship, constraint, index, view, procedure, security policy, migration, or persistence mapping must update the affected physical model, diagrams, and applicable mappings in the same work unit. Record the reason and link relevant native specifications and migration or schema revisions. Maintain routine updates autonomously under existing authority. Preserve material design and destructive-change gates.
- Distinguish proposed, implemented, and verified state by revision and target. Use only supported evidence and authorized read-only metadata access. Exclude personal data, production records, and secrets. Keep database changes open until the affected views match implementation and verification passes. Report any missing, failed, blocked, or unverified coverage.

## Verification engineering

- Choose verification depth by impact, likelihood and approved scope. Plan unit checks for local logic and boundaries; integration checks for contracts, data and dependency failures; end-to-end checks for critical user journeys; security checks for tenant isolation, authorization, validation and secrets; accessibility and responsive checks for supported interfaces; performance and cost checks against approved targets and representative workload. Document applicability, risks and reasons for omissions; no target is assumed before approval.
- In native test instructions and results, identify each case and link it to approved AC or applicable requirement, owner, setup, input, expected outcome, actual result and evidence. Cover positive, negative, boundary and failure scenarios as relevant. Record not run, blocked and failed honestly; do not report unexecuted checks as passing.
- Done requires applicable checks passing, each approved acceptance criterion demonstrated with evidence, current documentation and traceability, and independent review with no unresolved critical findings. A failed, blocked or unrun required check prevents completion; any exception requires explicit human approval and does not turn it into a pass. Native gates and stricter requirements remain in force.
- For a failure: reproduce and record it, diagnose root cause, apply a scoped correction, rerun affected checks, then run appropriate regression checks. Never weaken tests or fabricate results to claim completion.
- When the application and stack exist, implement approved checks through native AI-DLC stage gates, sensors and CI/CD, with reproducible commands, ownership and evidence recorded in native build-and-test artifacts. The framework traceability sensor is advisory by default; review its gaps and enforce approved project gates explicitly. No placeholder product tests are evidence.

## Feedback loops

- Within the approved scope and native stage rules: understand the requirement and evidence, plan, implement, verify, diagnose failures, make scoped corrections, rerun checks, obtain independent review and deliver evidence. Respect native gates and the existing verification policy.
- Attempt reversible, low-risk corrections independently. After two unsuccessful scoped correction attempts for the same failure, stop retrying and escalate with reproduction, attempts, results, risk and a proposed resolution. Escalate immediately for a security risk, material scope change, missing critical information, unsafe correction or mandatory gate. Framework limits or stricter controls take precedence; do not bypass a required gate to use these attempts.
- Independent reviewers must compare work with approved specifications and acceptance criteria, examine regression risks and verification evidence, cite findings and reject unsupported completion claims. Use native reviewer dispatch and records where available; do not represent the implementer's own review as independent.
- For a material failure, record a concise feedback report in the relevant native stage results or diary: failure and reproduction; root cause or explicitly unknown cause; correction; checks and actual results; unresolved risks; and recommended improvement with supporting evidence. Link existing records rather than creating a duplicate log.
- For recurring failures, propose an improvement to instructions, checks or tools with evidence and ownership. Use the native learning and admission process to retain human-approved, verified lessons in project or team memory; keep unverified hypotheses as such and never promote them as established rules.

## Continuous governance

- At applicable reviews and releases, check database changes against the canonical documentation and verification evidence. Reopen affected checks after migration changes, rollback, or detected drift. Record discrepancies, owners, and resolution in existing native records.

- At applicable native review and approval gates, compare approved business decisions and evidence with requirements, ADRs, contracts, implementation, tests and documentation. Identify undocumented behavior, obsolete or conflicting requirements, missing test coverage and architectural drift; record evidence and owners in native artifacts, and resolve or escalate under specification change control. Do not claim complete automated coverage from advisory sensors.
- Once application and pipeline exist, use native gates, sensors and CI/CD to enforce approved build integrity, applicable tests, security and dependency checks, architecture rules and specification traceability. A mandatory failing, blocked or missing check blocks release readiness; document approved exceptions and their risk without relabeling failures as passes.
- Release readiness requires independent review, traceable evidence, a versioning decision, rollback strategy, monitoring and incident response. Require explicit human authorization for production deployment and for any merge; never auto-merge or auto-deploy without authorization. Preserve native approval gates.
- When source decisions or implementation change, check affected documentation for stale or contradictory statements. Propose evidence-linked corrections, maintain owner, status, review date and source references, and route changes to approved decisions through the appropriate human gate. Approved decisions retain authority over derived documentation.
- Measure only from real records: accepted task rate = accepted tasks / tasks submitted for review; defect escape rate = defects discovered after acceptance / all defects discovered for those tasks; rework = corrective effort after review / total task effort; execution time = elapsed task start to acceptance; cost per accepted task = recorded attributable cost / accepted tasks; outstanding specification gaps = count of unresolved traceability or specification gaps. Record token usage from available runtime records. Specify period, source, owner, units and missing data; report undefined denominators and incomplete attribution, never invented baselines. Use native audit and runtime summaries when available.
- For future product metrics, infrastructure cost, security incidents, tenant isolation, abuse and reliability, assign an accountable owner, collect trustworthy observations, agree human-approved thresholds and review intervals from real usage and risk, and define severity, escalation contacts and response procedures. Until data and controls exist, targets and alerts are undecided; no incident or operational readiness is implied.

## GitHub Projects stage projection

- Follow the canonical [per-repository GitHub Projects guide](../knowledge/aidlc-shared/methodology/PROJECTS-INTEGRATION-GUIDE.md). This cross-cutting rule applies to every native phase. Project bootstrap is a custom first-project checkpoint after owner approval of CHALLENGE.md and before native 0.1; it is not a native stage.
- Keep native AI-DLC plans, state, decisions, approvals, and verified artifacts authoritative. GitHub Projects is a visual projection only. Maintain one Project mapping per verified repository identity, separate intents by native intent ID, and match each stage card by repository/intent/stage stable key plus mapped item ID.
- After recording each actual native stage start, blocker, awaiting-review/approval state, completion, approved omission, reopen, or approved target-date change, update only the mapped item and changed fields through the authorized official GitHub Projects MCP. Read back the item before claiming success and before reporting the outcome to the owner. Do not mark Done until native completion criteria and required approval are satisfied. Manual Project edits never change native state or scope.
- Keep PRE and Challenge out of the native stage-card count. Until the approved plan is known, applicability is not assessed and cards remain Not Started. After plan approval, omitted conditional stages become Not Applicable with a reason, never Done.
- Do not publish internal paths, source code, secrets, customer/user records, full Challenge text, or private evidence. Keep dates blank unless backed by an approved plan or a verified native event. Preserve unrelated owner-managed fields and never delete/archive cards without separate approval.
- On denied, failed, or uncertain writes, read back before retry; record item ID, reason, and timestamp in the local mapping; retry only at the next authorized transition or session resume. Continue permitted native work after Project identity is established, report persistent blockers, and never invent a capability, bypass the official MCP, create an issue without explicit permission, or claim background synchronization.
