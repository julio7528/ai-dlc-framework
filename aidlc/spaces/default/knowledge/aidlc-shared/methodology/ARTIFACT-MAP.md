# Where to read and record information

Use the ID to match each row to its objective, input, acceptance, correction and next step in the [roadmap](ROADMAP.md). The table describes **future outputs**. The lead agent prepares or updates the deliverable at the indicated stage, the human domain owner is accountable for content and the project owner decides at approval points. When revising an input, reassess affected successors before reusing the output.

## Paths and authority

- `E` stands for `aidlc/spaces/<espaço>/`. `R` stands for `E/intents/<intent-slug>/`. AI-DLC resolves the actual path. Placeholders are reading conventions.
- **Human inputs** belong in the context map and authorized sources in `E/knowledge/`. The curator updates authorship, date, status and origin when a decision changes. Use `E/knowledge/aidlc-shared/methodology/` for the reusable method. Keep the local assessment alongside the folder, separate from business facts.
- **Private originals** reside in `E/knowledge/documents/private/` under the custodian’s responsibility. Cite only permitted references. `E/knowledge/documentkb/` is derived and managed by the tool. Exclude both from Git. Do not run bulk ingestion or synchronization that includes restricted sources. A methodological work cannot establish demand.
- **Rules** in `E/memory/` follow org → team → project → phase → stage instructions. Apply relevant layers cumulatively. Lasting changes follow approval and learning mechanisms. Do not use memory as a research archive.
- **Tool state** includes `aidlc/active-space`, `E/intents/active-intent`, `R/aidlc-state.md` and `R/audit/`. Consult them through the workflow. Do not independently alter cursors, receipts or diaries.
- **Native records** of decisions, plans, specifications and evidence reside in `R/<fase>/<slug>/`, with phases `ideation`, `inception`, `construction` and `operation`. For per-Unit work in 3.1–3.5 use `R/construction/<unidade>/<slug>/`. Use the record root in 0.x and the space root in 2.1. Keep executable code and tests in the approved workspace, linked to the record. Use workflow-provided destinations for operational records and controlled external evidence.

## Persistent context

The reusable [context tree](../../../../../../context/README.md) contains a central navigation map, custom PRE references, a custom Challenge checkpoint, five phase indexes, and one blank context template per native stage. In a project, keep compact working summaries at the corresponding context paths; the current intent's native state decides which phase and stage are active. This tree never replaces native intent artifacts, specifications, contracts, decisions, approvals, or evidence. Link to canonical sources instead of duplicating them.

Update affected context summaries in the same work unit as material decisions, designs, results, specification changes, blockers, or verification outcomes. `context/decision-log.md` is a concise index of approved decisions and completed changes; native decision logs and audit records remain authoritative. Record no entry before a decision is approved or a change is complete.

## GitHub Projects projection

The per-repository GitHub Project is a visual projection of native stage state, not a parallel workflow record. The [canonical Project guide](PROJECTS-INTEGRATION-GUIDE.md) defines the 33-stage card mapping, safe evidence, one-Project-per-repository and per-intent identity, supported fields and views, synchronization timing, and failure handling. Keep the [blank mapping template](../../../../../../context/github-project-map.template.json) in context; create a populated local mapping only for an authorized project. Link native artifacts as safe references only when the owner has approved their visibility. Never copy full Challenge text, private evidence, internal paths, source code, secrets, or user records into a Project.

## Database documentation

Every project using a database must maintain the applicable views below in `docs/` at the application repository root. Keep one canonical set across intents. Identify each store and revision within the views when several databases coexist. Link the views from the applicable native records and link back to the authoritative specifications, decisions, migrations, and checks. Keep detailed requirements and implementation definitions at their original sources.

For a project without a database, mark **Database documentation — Not applicable** in the existing scope assessment and skip all three files. If the need is undecided, record the open question and revisit it during design. Create each view only when its subject applies.

| Canonical project path | When to create it | Information to maintain |
|---|---|---|
| `docs/database-physical-model.md` | As soon as physical storage design begins | Engine and relevant version, schemas or collections, tables or entities and their purposes, columns or fields, types, primary and foreign keys, nullability, defaults, uniqueness, constraints, indexes, views, procedures, security policies, and reasons for significant physical choices. Identify model-specific equivalents and unresolved details. |
| `docs/database-relationships.md` | When modeling relationships or intentional independence between entities | Entity map, relationship names and direction, cardinality, optionality, ownership, and enforcement by the store or application. Use Mermaid ER diagrams or an equivalent diagram suited to the model, including embedded or referenced data where relevant. |
| `docs/database-mapping.md` | When application code or a designed persistence boundary maps to stored data | Connect objects and fields to application models, repositories, queries, persistence interfaces, and transformations where present. Include read and write direction, conversion or validation rules, and source references. Direct queries also qualify. |

For example, cite requirement IDs from 2.3 `requirements.md` and applicable ADRs from 2.6 `decisions.md` in the proposed model. Link the implemented revision to its Unit in 3.5 and the consistency result to 3.6 `test-results.md`. Use the applicable release record for target-specific observations. Keep shared views current across Units.

### Evidence and status

Use the following labels for each affected object or group. Show concurrent revisions separately when a proposed change differs from the current implementation.

| Status | Evidence and limits |
|---|---|
| **Proposed** | Cite the native requirement, design, or decision and the intended outcome. Mark undecided details explicitly. Check the proposal against its sources and identify any differences from the known baseline. |
| **Implemented** | Cite the actual migration, schema definition, or persistence code and its revision. Distinguish the repository definition from any environment where application of that revision remains unknown. |
| **Verified** | Identify the revision, check, date, target, result, and sanitized evidence link. Limit the claim to what the check demonstrated. A verified source comparison alone cannot establish deployed state. |

Use **Unverified** for a claim lacking sufficient evidence. Give the reason, affected scope, and next check. Never infer structures from naming conventions or fabricate defaults, relationships, or results. Use authorized metadata only, with read-only access for introspection. Exclude personal data, production records, secrets, and sensitive literal values from documentation and evidence.

### Same-work-unit rule

Whenever an agent designs, creates, modifies, renames, or removes a schema, collection, table, entity, column, field, relationship, constraint, index, view, procedure, security policy, migration, or persistence mapping, update every affected view in that same work unit. Record the reason and relevant specification, decision, migration, or schema reference. For renames, trace the old name to the new one. For removals, retire stale references and diagram edges while retaining the historical decision in its native record.

Use the applicable [roadmap steps](ROADMAP.md#database-modeling-and-delivery) and [H5 consistency check](HARNESS-GUIDE.md#database-consistency-check). Routine synchronization proceeds autonomously under existing permissions. Material design decisions and destructive actions retain their existing approval requirements.

## Challenge traceability

The approved root [CHALLENGE.md](../../../../../../CHALLENGE.md) is the initial authoritative statement of the owner's intent. Keep the original wording intact. Cite its heading and the relevant goal or bullet, with a revision reference when available. Reference the owner's approval in the first applicable native record. Use existing decision history and traceability fields without introducing another status register.

| Destination when applicable | What to carry forward |
|---|---|
| 1.1 Intent Capture & Framing | Link Overview and The Task to the problem, stakeholders, and desired outcomes in `intent-statement.md`. |
| 1.2–1.7 Discovery and scope | Connect assumptions to Test Cards, dated observations, Learning Cards, and scope decisions. Preserve contradictory evidence. Owner approval establishes intent. Validation depends on observed evidence. |
| 2.3 Requirements Analysis and 2.4 User Stories | Link Core Requirements and What We're Looking For to approved FR, NFR, story, and acceptance criterion IDs in `requirements.md`, `stories.md`, and applicable `traceability.json` records. Define detailed specifications here. |
| 2.6 Domain Design and 2.8 Contract Design | Link requirements to ADRs in `decisions.md` and applicable contracts. Architecture may revise provisional language and framework preferences. Changing an explicit mandate requires owner approval. |
| 3.5 Code Generation and 3.6 Build and Test | Connect acceptance criteria to code, actual results in `test-results.md`, cross-Unit traceability, and the applicable human acceptance decision. |
| 4.7 Feedback & Optimization | Compare observed outcomes with the original success expectations and link findings to the owner's next decision. |

When a stage is omitted, cite the relevant approved input in the next applicable artifact. Record later approved changes separately in the applicable native decision record. Include the original section, prior and revised outcomes or constraints, rationale, owner, date, approval reference, and affected IDs. Link superseding decisions and revalidate affected downstream artifacts.

## Conditional integration evidence

For procedural expertise, keep one [project skill record](INTEGRATION-GUIDE.md#project-skill-record) per additional skill in an approved project location. Keep availability observations in the PRE baseline. Link the need to a discovery hypothesis or requirement, the selection to the applicable design or stage decision, and the result to test evidence or operational feedback. Record gaps where the affected work is tracked. The team capacity matrix in 1.5 serves a different purpose.

For a skill that uses an MCP server, cross-reference the server entry rather than copying access details. A skill’s installation status cannot establish server availability or permission.

Keep the [project integration inventory](INTEGRATION-GUIDE.md#project-integration-inventory) in an approved project location. Use a stable integration ID and reference it in compatible sections of existing artifacts. Preserve native schemas. The inventory tracks capabilities and evidence, while the native decision record remains authoritative for approvals.

| Point in the plan | Where to reference the integration, when applicable |
|---|---|
| PRE and Initialization | Local readiness assessment for baseline tools, access limits, or the reason no MCP is needed. Carry forward only relevant references. |
| Ideation | Research findings and evidence references for sources, `constraint-register.md` for gaps, and `scope-document.md` for dependencies. |
| Inception | `requirements.md` for the need, `decisions.md` for alternatives and selection, and `contract-summary.md` for the boundary and failure behavior. |
| Construction | Unit design or `code-summary.md` for supported configuration references and `test-results.md` for sanitized capability, denial, and fallback results. |
| Operation | `validation-report.md` for environment checks, `runbooks.md` for recovery, and `feedback-loop.md` for cost, access reviews, and retirement findings. |

Use only artifacts produced by the active plan. Keep credentials and raw private evidence outside the inventory and shared records.

## Codex 2.12.0 distribution matrix

Local sources relative to the root include `.codex/tools/data/stage-graph.json` (IDs, `requires_stage`, lead), `scope-grid.json` in the same folder (participation), `.codex/scopes/` (policies) and `.codex/aidlc-common/stages/<fase>/<slug>.md` (contracts). The deliverables list highlights primary destinations. Follow conditional outputs, Unit types, questions and reviews specified at runtime.

**Scope profiles** — 1 `bugfix` · 2 `classic` · 3 `enterprise` · 4 `express` · 5 `feature` · 6 `infra` · 7 `mvp` · 8 `poc` · 9 `refactor` · 10 `security-patch` · 11 `workshop`.

**M** means mandatory when included and **C** conditional according to the definition and plan. Numbers identify scope profiles marked `EXECUTE`. For unlisted profiles the matrix indicates `SKIP`. “Deps.” reproduces declared dependencies without requiring excluded stages to run. A dash indicates an empty list. Confirm available inputs in the effective plan.

| ID | Slug | Lead | Deps. | Type · scope profiles | Main deliverables |
|---|---|---|---|---|---|
| 0.1 | `workspace-scaffold` | Coordination | — | M · all | Record tree and folders for phases in scope |
| 0.2 | `workspace-detection` | Coordination | 0.1 | M · all | Classification and technologies detected by the workflow |
| 0.3 | `state-init` | Coordination | 0.2 | M · all | `aidlc-state.md`, audit/ |
| 1.1 | `intent-capture` | Product | — | M · 3, 5, 7, 8 | `intent-statement.md`, `stakeholder-map.md`, `intent-capture-questions.md` |
| 1.2 | `market-research` | Product | 1.1 | C · 3, 5 | `competitive-analysis.md`, `market-trends.md`, `build-vs-buy.md`, `market-research-questions.md` |
| 1.3 | `feasibility` | Architecture | 1.1, 1.2 | C · 3, 5, 7 | `feasibility-assessment.md`, `constraint-register.md`, `raid-log.md`, `feasibility-questions.md` |
| 1.4 | `scope-definition` | Product | 1.1, 1.3 | M · 3, 5, 7 | `scope-document.md`, `intent-backlog.md`, `scope-definition-questions.md` |
| 1.5 | `team-formation` | Delivery | 1.4 | C · 3, 5 | `team-assessment.md`, `skill-matrix.md`, `mob-composition.md`, `team-formation-questions.md` |
| 1.6 | `rough-mockups` | Design | 1.4, 1.5 | C · 3, 5, 7 | `wireframes.md`, `user-flow.md`, `rough-mockups-questions.md` |
| 1.7 | `approval-handoff` | Delivery | 1.1, 1.3, 1.4, 1.5, 1.6 | M · 3, 5 | `initiative-brief.md`, `decision-log.md`, `approval-handoff-questions.md` |
| 2.1 | `reverse-engineering` | Development | 0.3 | C · 1, 2, 3, 4, 5, 7, 8, 9, 10, 11 | codekb/<repo>/ (in the space) |
| 2.2 | `practices-discovery` | Technical delivery | 0.3, 2.1 | C · 2, 3, 5, 6, 7, 11 | `team-practices.md`, `discovered-rules.md`, `evidence.md`, `practices-discovery-timestamp.md`, contributions/ |
| 2.3 | `requirements-analysis` | Product | 1.7, 2.1 | M · all | `requirements.md`, `requirements-analysis-questions.md`, `traceability.json` |
| 2.4 | `user-stories` | Product | 2.3 | C · 2, 3, 5, 7, 11 | `stories.md`, `personas.md`, `user-stories-assessment.md`, `traceability.json` |
| 2.5 | `refined-mockups` | Design | 2.4 | C · 2, 3, 5, 7, 11 | `mockups.md`, `interaction-spec.md`, `design-system-mapping.md`, `accessibility-checklist.md`, `refined-mockups-questions.md` |
| 2.6 | `domain-design` | Architecture | 2.3, 2.5 | C · 2, 3, 5, 7, 11 | `components.md`, `decisions.md`, `traceability.json` |
| 2.7 | `units-generation` | Architecture | 2.6 | M · 2, 3, 5, 7, 11 | `unit-of-work.md`, `unit-of-work-dependency.md`, `unit-of-work-story-map.md`, `traceability.json` |
| 2.8 | `contract-design` | Architecture | 2.7 | C · 2, 3, 5, 7, 11 | `contract-summary.md` |
| 2.9 | `delivery-planning` | Delivery | 2.7 | M · 2, 3, 5, 7, 11 | `bolt-plan.md`, `team-allocation.md`, `risk-and-sequencing-rationale.md`, `external-dependency-map.md`, `delivery-planning-questions.md` |
| 3.1 | `functional-design` | Architecture | 2.7, 2.8 | C · 2, 3, 5, 7, 9, 11 | `entities.md`, `rules.md`, `functional-spec.md`, `traceability.json`, if applicable, `frontend-components.md` |
| 3.2 | `nfr-requirements` | Architecture | 2.7, 3.1 | C · 2, 3, 5, 6, 7, 10, 11 | `performance-requirements.md`, `security-requirements.md`, `scalability-requirements.md`, `reliability-requirements.md`, `observability-requirements.md`, `tech-stack-decisions.md`, `traceability.json` |
| 3.3 | `nfr-design` | Architecture | 2.7, 3.2 | C · 2, 3, 5, 6, 7, 11 | `performance-design.md`, `security-design.md`, `scalability-design.md`, `reliability-design.md`, `observability-design.md`, `logical-components.md`, `traceability.json` |
| 3.4 | `infrastructure-design` | Platform | 2.7, 3.3 | C · 2, 3, 5, 6, 7, 11 | `infrastructure-specification.md`, `monitoring-design.md`, `cicd-pipeline.md`, `traceability.json` |
| 3.5 | `code-generation` | Development | 2.7, 3.1, 3.2, 3.3, 3.4 | M · all | `code-generation-plan.md`, `code-generation-questions.md`, `unit-test-instructions.md`, `code-summary.md`, `traceability.json`, `source-manifest.json` (per Unit) |
| 3.6 | `build-and-test` | Quality | 3.5 | M · all | `build-instructions.md`, `build-and-test-summary.md`, `test-results.md`, `cross-unit-traceability.md`, instructions according to strategy |
| 3.7 | `ci-pipeline` | Technical delivery | 3.6 | C · 3, 5, 6, 7, 11 | `ci-config.md`, `quality-gates.md`, `ci-pipeline-questions.md` |
| 4.1 | `deployment-pipeline` | Technical delivery | 3.7, 3.4 | C · 1, 3, 4, 5, 6, 9, 10, 11 | `cd-config.md`, `deployment-strategy.md`, `rollback-runbook.md`, `deployment-pipeline-questions.md` |
| 4.2 | `environment-provisioning` | Platform | 3.4, 4.1 | C · 3, 5, 6, 11 | `environment-inventory.md`, `validation-report.md`, `environment-provisioning-questions.md` |
| 4.3 | `deployment-execution` | Technical delivery | 4.1, 4.2 | C · 1, 3, 4, 5, 6, 9, 10, 11 | `deployment-log.md`, `smoke-test-results.md`, `health-check-report.md`, `deployment-execution-questions.md` |
| 4.4 | `observability-setup` | Operations | 3.3, 3.4, 4.3 | C · 3, 4, 5, 6, 11 | `dashboards.md`, `alarms.md`, `slo-config.md`, `log-queries.md`, `tracing-config.md`, `anomaly-config.md`, `observability-setup-questions.md` |
| 4.5 | `incident-response` | Operations | 4.4 | C · 3, 5, 11 | `runbooks.md`, `incident-plan.md`, `escalation-matrix.md`, `incident-response-questions.md` |
| 4.6 | `performance-validation` | Quality | 3.2, 3.3, 4.4 | C · 3, 5, 11 | `load-test-plan.md`, `test-results.md`, `nfr-validation-matrix.md`, `performance-validation-questions.md` |
| 4.7 | `feedback-optimization` | Operations | 4.4, 4.3, 4.5, 4.6 | C · 3, 5, 11 | `slo-report.md`, `cost-analysis.md`, `drift-report.md`, `feedback-loop.md`, `feedback-optimization-questions.md` |

## Preserving the evidence chain

1. Assign the source an owner, date, version, access and status. Use the intent ID to disambiguate IDs across initiatives. Preserve native spelling for FR, NFR, US, AC, ADR and U. Maintain links in compatible artifacts without extending generated schemas.
2. When changing a requirement, compare evidence and impact. Correct divergent behavior or obtain an explicit decision to change the specification. Link the previous revision, explain replacements, update contracts, tests and documentation and repeat affected checks and reviews.
3. Track gaps in `traceability.json` under each stage’s contract and check the summary in `cross-unit-traceability.md`. Decisions and receipts remain in the native workflow. Any dashboard or Google Drive must present only a dated, derived view with authorized access and a reference to the source. Do not maintain editable progress in parallel.
