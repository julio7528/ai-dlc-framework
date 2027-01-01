# Project context navigation

Persistent project memory helps future sessions retrieve relevant facts without depending on the model’s temporary context window or loading a full conversation. This tree is a compact navigation layer; keep stage summaries short and unpopulated in the reusable template.

## Retrieval order

Identify the repository, active space, native intent and active stage first. Then retrieve: active native intent and state → this index and the relevant phase index → active stage context → only necessary upstream or domain context → authoritative specifications, approved decisions, source code and evidence. Never load the whole tree by default.

The context tree does not replace native AI-DLC state, stage artifacts, specifications, approval records, or audit history. When exact facts or conflicts matter, inspect authoritative evidence. Do not create an intent merely to retrieve context.

## Context tree

```text
context/
|-- README.md
|-- github-project-map.template.json
|-- construction/
|   |-- README.md
|   |-- 3.1-functional-design.md
|   |-- 3.2-nfr-requirements.md
|   |-- 3.3-nfr-design.md
|   |-- 3.4-infrastructure-design.md
|   |-- 3.5-code-generation.md
|   |-- 3.6-build-and-test.md
|   `-- 3.7-ci-pipeline.md
|-- decision-log.md
|-- ideation/
|   |-- README.md
|   |-- 1.1-intent-capture.md
|   |-- 1.2-market-research.md
|   |-- 1.3-feasibility.md
|   |-- 1.4-scope-definition.md
|   |-- 1.5-team-formation.md
|   |-- 1.6-rough-mockups.md
|   `-- 1.7-approval-handoff.md
|-- inception/
|   |-- README.md
|   |-- 2.1-reverse-engineering.md
|   |-- 2.2-practices-discovery.md
|   |-- 2.3-requirements-analysis.md
|   |-- 2.4-user-stories.md
|   |-- 2.5-refined-mockups.md
|   |-- 2.6-domain-design.md
|   |-- 2.7-units-generation.md
|   |-- 2.8-contract-design.md
|   `-- 2.9-delivery-planning.md
|-- initialization/
|   |-- README.md
|   |-- 0.1-workspace-scaffold.md
|   |-- 0.2-workspace-detection.md
|   |-- 0.3-state-init.md
|   `-- challenge.md
|-- operation/
|   |-- README.md
|   |-- 4.1-deployment-pipeline.md
|   |-- 4.2-environment-provisioning.md
|   |-- 4.3-deployment-execution.md
|   |-- 4.4-observability-setup.md
|   |-- 4.5-incident-response.md
|   |-- 4.6-performance-validation.md
|   `-- 4.7-feedback-optimization.md
`-- pre/
    |-- README.md
    |-- PRE.1-project-boundaries.md
    |-- PRE.2-tools.md
    |-- PRE.3-native-workflow.md
    |-- PRE.4-harness-controls.md
    |-- PRE.5-sources.md
    `-- PRE.6-readiness.md
```

## On-demand files

[Decision log](decision-log.md) — use after a material approval or completed change to point to affected files and native evidence; native history remains authoritative.
[Overall project context map](../aidlc/spaces/default/knowledge/aidlc-shared/project-context.md) — project-wide purpose, source hierarchy, known gaps, and private-reference boundaries.

[GitHub Projects integration guide](../aidlc/spaces/default/knowledge/aidlc-shared/methodology/PROJECTS-INTEGRATION-GUIDE.md) — first-project checkpoint, per-repository mapping, the 33 native stage cards, fields/views, synchronized statuses, safe references, and failure recovery.
[Blank GitHub Project mapping template](github-project-map.template.json) — empty structure for verified repository, Project, field, view, intent, item, and pending-sync IDs. Do not place credentials or private evidence here.

[PRE index](pre/README.md) — consult during custom preparation before native AI-DLC begins. The first-project GitHub Project bootstrap occurs after owner Challenge approval and before native 0.1.
[PRE.1 · Define project boundaries](pre/PRE.1-project-boundaries.md) — Challenge completeness, ownership, workspace classification, access, and separation of facts from hypotheses. Consult while performing this check.
[PRE.2 · Check tools](pre/PRE.2-tools.md) — Installed Git, Codex, AI-DLC runtime, versions, diagnostics, and environment requirements. Consult while performing this check.
[PRE.3 · Check the native workflow](pre/PRE.3-native-workflow.md) — Available skills and MCPs, native graph, scopes, workflow configuration, and candidate coverage. Consult while performing this check.
[PRE.4 · Assess H1–H7](pre/PRE.4-harness-controls.md) — Effective permissions, controls, privacy boundaries, and demonstrated versus unverified safeguards. Consult while performing this check.
[PRE.5 · Organize sources](pre/PRE.5-sources.md) — Canonical documentation, source provenance, links, conflicts, and private-material boundaries. Consult while performing this check.
[PRE.6 · Demonstrate readiness](pre/PRE.6-readiness.md) — Git and ignore checks, file integrity, UTF-8, links, blockers, evidence, and readiness summary. Consult while performing this check.
[Challenge approval checkpoint](initialization/challenge.md) — owner-approved starting direction before Workspace Scaffold; custom, not native. Consult while this stage is active or when its evidence is needed downstream.
[Initialization index](initialization/README.md) — Establish the approved initiative record, detect the workspace, and initialize native workflow state. The custom Challenge checkpoint occurs before native 0.1 and is not a native stage. Consult when native state places work in this phase.
[0.1 — Workspace Scaffold](initialization/0.1-workspace-scaffold.md) — Create the per-intent workspace structure required by the selected scope. Consult while this stage is active or when its evidence is needed downstream.
[0.2 — Workspace Detection](initialization/0.2-workspace-detection.md) — Classify the workspace and detect its existing technologies and structure. Consult while this stage is active or when its evidence is needed downstream.
[0.3 — State Initialization](initialization/0.3-state-init.md) — Initialize native AI-DLC state and route the intent to its applicable workflow. Consult while this stage is active or when its evidence is needed downstream.
[Ideation index](ideation/README.md) — Frame the opportunity, investigate material uncertainty, define scope, and decide whether the evidence supports investment. Consult when native state places work in this phase.
[1.1 · Intent Capture & Framing](ideation/1.1-intent-capture.md) — Frame the initiative, affected stakeholders, opportunity, and intended outcomes. Consult while this stage is active or when its evidence is needed downstream.
[1.2 · Market Research](ideation/1.2-market-research.md) — Investigate relevant markets, alternatives, and external positioning questions. Consult while this stage is active or when its evidence is needed downstream.
[1.3 · Feasibility & Constraints](ideation/1.3-feasibility.md) — Assess material feasibility, constraints, risks, and unresolved uncertainty. Consult while this stage is active or when its evidence is needed downstream.
[1.4 · Scope Definition](ideation/1.4-scope-definition.md) — Define the initiative boundary, priorities, outcomes, and exclusions. Consult while this stage is active or when its evidence is needed downstream.
[1.5 · Team Formation](ideation/1.5-team-formation.md) — Determine the roles, capacity, and collaboration approach needed for delivery. Consult while this stage is active or when its evidence is needed downstream.
[1.6 · Rough Mockups](ideation/1.6-rough-mockups.md) — Explore user journeys or system interactions at an early level of detail. Consult while this stage is active or when its evidence is needed downstream.
[1.7 · Approval & Handoff](ideation/1.7-approval-handoff.md) — Present the discovery evidence, scope, risks, and proposed transition for owner decision. Consult while this stage is active or when its evidence is needed downstream.
[Inception index](inception/README.md) — Translate approved intent into requirements, domain and interface decisions, implementation units, and a feasible delivery plan. Consult when native state places work in this phase.
[2.1 · Reverse Engineering](inception/2.1-reverse-engineering.md) — Describe the relevant existing codebase and behavior from authorized sources. Consult while this stage is active or when its evidence is needed downstream.
[2.2 · Practices Discovery](inception/2.2-practices-discovery.md) — Discover applicable team practices, tools, and quality agreements. Consult while this stage is active or when its evidence is needed downstream.
[2.3 · Requirements Analysis](inception/2.3-requirements-analysis.md) — Derive owned, traceable, and testable functional and nonfunctional requirements. Consult while this stage is active or when its evidence is needed downstream.
[2.4 · User Stories](inception/2.4-user-stories.md) — Express relevant user needs as traceable stories with testable acceptance criteria. Consult while this stage is active or when its evidence is needed downstream.
[2.5 · Refined Mockups](inception/2.5-refined-mockups.md) — Refine interaction flows and states against approved requirements and evidence. Consult while this stage is active or when its evidence is needed downstream.
[2.6 · Domain Design](inception/2.6-domain-design.md) — Define domain boundaries, responsibilities, dependencies, and material architecture decisions. Consult while this stage is active or when its evidence is needed downstream.
[2.7 · Units Generation](inception/2.7-units-generation.md) — Decompose approved scope into traceable implementation units and dependencies. Consult while this stage is active or when its evidence is needed downstream.
[2.8 — Contract Design](inception/2.8-contract-design.md) — Specify the interfaces and compatibility expectations between system boundaries. Consult while this stage is active or when its evidence is needed downstream.
[2.9 — Delivery Planning](inception/2.9-delivery-planning.md) — Sequence implementation units into an executable, reviewable delivery plan. Consult while this stage is active or when its evidence is needed downstream.
[Construction index](construction/README.md) — Design, implement, integrate, verify, and prepare the specified solution under approved contracts and quality constraints. Consult when native state places work in this phase.
[3.1 · Functional Design](construction/3.1-functional-design.md) — Specify behavior, data, validation, and error handling for applicable units. Consult while this stage is active or when its evidence is needed downstream.
[3.2 · NFR Requirements](construction/3.2-nfr-requirements.md) — Define measurable nonfunctional requirements and verification criteria. Consult while this stage is active or when its evidence is needed downstream.
[3.3 · NFR Design](construction/3.3-nfr-design.md) — Design controls and approaches that satisfy approved nonfunctional targets. Consult while this stage is active or when its evidence is needed downstream.
[3.4 · Infrastructure Design](construction/3.4-infrastructure-design.md) — Design required environments and infrastructure with security and operational controls. Consult while this stage is active or when its evidence is needed downstream.
[3.5 · Code Generation](construction/3.5-code-generation.md) — Implement the approved unit or slice from its specifications and plan. Consult while this stage is active or when its evidence is needed downstream.
[3.6 · Build and Test](construction/3.6-build-and-test.md) — Integrate changes and collect reproducible verification evidence. Consult while this stage is active or when its evidence is needed downstream.
[3.7 · CI Pipeline](construction/3.7-ci-pipeline.md) — Automate applicable build, verification, security, and traceability checks. Consult while this stage is active or when its evidence is needed downstream.
[Operation index](operation/README.md) — Prepare, release, observe, support, measure, and improve the solution when operational work is in scope. Consult when native state places work in this phase.
[4.1 · Deployment Pipeline](operation/4.1-deployment-pipeline.md) — Define or update controlled promotion and rollback automation. Consult while this stage is active or when its evidence is needed downstream.
[4.2 · Environment Provisioning](operation/4.2-environment-provisioning.md) — Prepare and verify an authorized target environment against its design. Consult while this stage is active or when its evidence is needed downstream.
[4.3 · Deployment Execution](operation/4.3-deployment-execution.md) — Release an authorized version to its intended environment and record the outcome. Consult while this stage is active or when its evidence is needed downstream.
[4.4 · Observability Setup](operation/4.4-observability-setup.md) — Provide suitable operational signals, dashboards, and alerts with bounded access. Consult while this stage is active or when its evidence is needed downstream.
[4.5 · Incident Response](operation/4.5-incident-response.md) — Establish and verify incident handling, escalation, communication, and recovery. Consult while this stage is active or when its evidence is needed downstream.
[4.6 · Performance Validation](operation/4.6-performance-validation.md) — Measure representative workload behavior against approved performance targets. Consult while this stage is active or when its evidence is needed downstream.
[4.7 · Feedback & Optimization](operation/4.7-feedback-optimization.md) — Compare operational and business evidence with expectations and identify next actions. Consult while this stage is active or when its evidence is needed downstream.

Update affected context files in the same work unit as a material decision, design, stage result, specification change, blocker, or verification outcome. For concurrent intents, put any justified initiative-specific context in separate paths keyed by native intent ID (for example, `context/intents/<native-intent-id>/`) and link it here; never overwrite another intent's context. Replace stale summaries, preserve valid decision references, and record only concise outcomes and next actions. Keep secrets, personal data, production records, private references, and private reasoning out of context.
