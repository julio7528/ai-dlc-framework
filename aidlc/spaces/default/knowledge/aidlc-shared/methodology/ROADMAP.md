# Integrated execution roadmap

```text
PRE → Owner approves CHALLENGE.md → Private repo-linked GitHub Project bootstrap → Initialization [0.1 Workspace Scaffold onward]
    → Ideation [Strategyzer] → Gate 1 → Inception [SDD]
    → Gate 2 → Construction → Gate 3 → Operation → decision on a new Ideation cycle
H1–H2 from PRE onward | H3 during discovery | H4 during design | H5 during verification
H6 accompanies every review | H7 accompanies changes, delivery and operation
```

## How to choose the next step

1. Before the first intent, complete [PRE.1 through PRE.6](SETUP-CHECKLIST.md). Then consult the native state and plan. Use the row indicated by AI-DLC. The sequence below guides reading, including when a stage falls outside the selected scope profile.
2. For each ID, read the corresponding row in the [artifact matrix](ARTIFACT-MAP.md). It completes the checklist with the lead, dependencies, applicability by scope profile and delivery destination. The agent performs actions in the indicated order. The human decides alignment, risks and approvals. Verify the evidence in the last column before moving to the next applicable stage.
3. For a progress view, derive status from the record as **pending**, **ready**, **in progress**, **awaiting decision**, **blocked**, **verified/approved** or **skipped/N.A. with reason**. Distinguish technical verification from human approval. Do not report approval without a receipt or results without execution. Do not mark status in this guide.
4. When evidence is missing, retain the last approved version, address the indicated failure and revalidate through [H1–H7 controls](HARNESS-GUIDE.md). Stop the affected work if authorization is required. Gates 1–3 and the final gate summarize decisions at available native checkpoints. They neither change routing nor replace intermediate gates.

### Persistent context for each phase

At a new or resumed task, resolve native intent and stage state first. Use the repository [context index](../../../../../../context/README.md), then the active [phase index](../../../../../../context/README.md), current stage context, and only relevant dependencies. Retrieve native specifications and evidence whenever exact facts matter. Update affected summaries in the same work unit. The context tree does not determine stage applicability or approval.

The phase indexes are [Initialization](../../../../../../context/initialization/README.md), [Ideation](../../../../../../context/ideation/README.md), [Inception](../../../../../../context/inception/README.md), [Construction](../../../../../../context/construction/README.md), and [Operation](../../../../../../context/operation/README.md). The custom [Challenge checkpoint](../../../../../../context/initialization/challenge.md) and [GitHub Project bootstrap](PROJECTS-INTEGRATION-GUIDE.md#first-project-checkpoint-before-native-01) precede native 0.1. PRE and Project bootstrap are custom checkpoints, not native stages.

**Version difference.** The reference model has 34 stages. The Codex 2.12.0 graph has 33 across five phases. The function of **3.6 Code Review** in the reference corresponds to the review associated with **3.5 Code Generation** when enabled. Reference stages **3.7 Build and Test** and **3.8 CI Pipeline** are **3.6** and **3.7** locally. Do not invent a stage directory for the review.

### Project skills across phases

Use the [official skill policy](INTEGRATION-GUIDE.md#official-skill-policy) within the active plan. The skill inventory concerns agent procedures. The skill matrix in 1.5 concerns team capacity.

- **PRE and Initialization** — Inventory existing skills and verify session availability during PRE. Carry forward the relevant baseline without repeating setup.
- **Ideation and Inception** — Identify missing procedures for business discovery, then refine the need against approved requirements, architecture, and dependencies.
- **Before the affected stage** — Check the official curated catalog and current installation instructions. Verify compatibility and minimum permissions. Install only needed, authorized project-local skills or record the gap and fallback.
- **Construction and Operation** — Apply authorized skills without repeated approval for routine use. Measure results against tests and observed outcomes. Feed findings into [H5–H7](HARNESS-GUIDE.md#h5--verification-engineering).

### Conditional integrations across phases

Use the [MCP Engineering guide](INTEGRATION-GUIDE.md#mcp-engineering) only to the extent the work needs external tools or resources. The following steps use existing records and decisions. They add no stage or gate.

| When | Integration question |
|---|---|
| PRE and Initialization | What can baseline tools already do, which permissions apply, and can the exact repository’s private Project be initialized through the authorized official MCP? |
| Ideation · 1.1–1.4 | Which approved source could test the hypothesis? Record evidence gaps if access is unavailable. |
| Inception · 2.3, 2.6, 2.8, 2.9 | Which capability meets the requirement with the least access? Compare alternatives and assign dependency owners. |
| Construction · 3.1–3.7 | Which approved capabilities does the Unit need? Verify permissions, behavior, and failure recovery before relying on them. |
| Operation · 4.1–4.7 | Are access, reliability, cost, and recovery still acceptable? Retire unused access when authorized and feed findings back into governance. |

If no MCP is needed for an optional application capability, continue with the existing plan. The first-project GitHub Projects bootstrap is a separate template prerequisite before native 0.1; see the [Project guide](PROJECTS-INTEGRATION-GUIDE.md), including its current schema blockers. When a listed stage is absent, use the applicable approved record for any remaining dependency.

## 0 · Initialization

**Custom first-project checkpoints before native 0.1 Workspace Scaffold.** Complete PRE readiness, then have the owner approve the full root [CHALLENGE.md](../../../../../../CHALLENGE.md). Follow the [owner interview](../../../../../../AGENTS.md#new-project-or-first-intent) if needed. After Challenge approval, identify the exact GitHub repository and owner, check the current official GitHub Projects MCP schema and permission, obtain one-time authorization, and initialize/verify that repository’s private Project. Follow the [canonical Project guide](PROJECTS-INTEGRATION-GUIDE.md). If the exact repo identity, private creation, repository link, or write permission cannot be verified, report the blocker and do not begin native 0.1. Reuse an existing approved Challenge and mapped Project for the same repository; resume existing intents normally. PRE, Challenge, and Project bootstrap are custom checkpoints outside the numbered graph.

| Order | Checkpoint | Required result |
|---:|---|---|
| 1 | PRE readiness | Confirm workspace boundaries, Git root, canonical GitHub remote, owner, local MCP schema, and permissions baseline. No live Project query is part of template setup. |
| 2 | Challenge approval | Owner completes and approves the complete Challenge. Preserve uncertainty and do not start native Initialization before approval. |
| 3 | GitHub Project bootstrap | Verify or initialize one private Project linked to the exact repository, after one-time owner authorization. Save verified identifiers in the local mapping. Stop here if required private/link capability is unavailable. |
| 4 | Native 0.1 Workspace Scaffold | Begin native Initialization only after the first-project checkpoints are satisfied. |

The authorized workflow performs setup automatically. The person confirms the correct project and resolves discrepancies. Never simulate initiation or manually edit state.

| Stage ID and name | Input and actions in order | Evidence to proceed or response to failure |
|---|---|---|
| 0.1 Workspace Scaffold | With space, scope profile and authorization, let the workflow locate or create the record and prepare folders in scope. | Check identity, tree and access. Stop on collision or incorrect root. |
| 0.2 Workspace Detection | Inspect structure and signs of an application. Check classification and detected technologies. | Compare against actual files. Resolve conflicting classification before assuming an existing codebase. |
| 0.3 State Initialization | Given the classification, let the tool establish state, auditing and routing. | Check that record, status and next step are consistent. If missing, diagnose the installation without recreating history. |

Exit with an identifiable intent and recognized workspace. Follow native routing, which may skip Ideation when the work already has approved inputs.

## 1 · Ideation

Frame the problem from the approved challenge and link the owner's goals to discovery evidence. Follow the [traceability map](ARTIFACT-MAP.md#challenge-traceability) through acceptance. Revisit assumptions when observations conflict with the brief.

Use the [discovery cards](BUSINESS-DISCOVERY.md). Among reference scope profiles, `enterprise` and `feature` include the entire phase in the matrix. `mvp` skips 1.2, 1.5 and 1.7. For a new product, still cover research through supported inclusion or documented, approved inputs. When 1.7 is absent, record the transition decision in the appropriate native artifact. Identify the source external to the stage.

| Stage ID and name | Input and actions in order | Evidence to proceed or response to failure |
|---|---|---|
| 1.1 Intent Capture & Framing | Starting from the idea, define opportunity, problem, affected people, vision and observable objectives. Frame value and alternatives as hypotheses. | Secure owner alignment on problem and outcome. Reframe if the solution is being assumed. |
| 1.2 Market Research | For an external market or build-or-buy decision, segment the audience and investigate jobs, pains, gains, alternatives, channels and price. Compare sources against behavior. | Show source, date, sample, biases and gaps. Investigate unsupported claims before using them. |
| 1.3 Feasibility & Constraints | Using the problem and available research, prioritize technical, economic, legal and operational uncertainties. Plan the highest-impact tests and interpret authorized results. | Link assessment, constraints and risks to evidence and limitations. Repeat relevant inconclusive tests or escalate blockers. |
| 1.4 Scope Definition | From supported decisions derive the proposition, audience, positioning, brand, pricing principles, channels and minimum MVP outcomes. Prioritize capabilities, measures, exclusions and deferrals. | The owner confirms scope and assumptions for launch and commercial operations. Remove or reclassify unsupported commitments. |
| 1.5 Team Formation | When coordination or capacity constraints apply, distribute responsibilities, minimum access, review assignments and decision authority among people and agents. | Confirm availability and independence. Resize scope if coverage falls short. |
| 1.6 Rough Mockups | For a relevant experience or integration, draw the journey or sequence, prototype alternatives and assess usability and desirability with authorization. | Link observations to journey revisions. If value is unsupported, revisit the hypothesis before settling on the solution. |
| 1.7 Approval & Handoff | Assemble the initiative summary, business case, evidence, risks, decisions, scope, justified scope profile and next tests. | Check links and owners of outstanding items. Return gaps to their originating stage. |

**Gate 1.** The owner decides whether to proceed, revise, pivot or stop based on the strength of evidence relative to the investment. Identify open hypotheses, owners and how to test them. Advancing does not guarantee commercial validation.

### Database modeling and delivery

Apply the [database documentation policy](ARTIFACT-MAP.md#database-documentation) whenever persistence requires a database. If the project uses none, record **Not applicable** in the existing scope assessment. Follow the active plan and use equivalent existing records when a conditional stage is absent.

| Lifecycle point | Work and evidence |
|---|---|
| Inception · 2.1, 2.3, 2.6–2.9 | Inspect available definitions for existing systems. Derive the initial model from requirements, including entities, relationships, cardinalities, ownership, access, and retention. Link proposals to requirements, domain decisions, contracts, and affected Units. Plan migration, recovery, and consistency checks. |
| Construction · 3.1–3.5 | Detail physical structures, policies, indexes, and persistence mappings per Unit. Design migrations and recovery against the approved baseline. Link implementation revisions to the applicable views as code and schema definitions change. |
| Construction · 3.6–3.7 | Reconcile the integrated model, diagrams, and mappings with implementation. Record the [H5 check](HARNESS-GUIDE.md#database-consistency-check) in Build and Test and include it in applicable CI checks. |
| Operation · 4.2–4.7 | Verify environment claims against authorized evidence after rollout or rollback. Investigate drift and feed corrections into the affected work and [H7 review](HARNESS-GUIDE.md#h7--continuous-governance). |

Design work can finish with a checked proposal and explicit open implementation questions. A database change reaches completion only when documentation and implementation agree and applicable checks pass. Apply this rule to every affected work unit, including maintenance.

## 2 · Inception

In Specification-Driven Development (SDD), the specification guides implementation. Work in the intent records. Skipping a stage does not authorize inventing its content.

| Stage ID and name | Input and actions in order | Evidence to proceed or response to failure |
|---|---|---|
| 2.1 Reverse Engineering | For brownfield only, examine the authorized codebase, interfaces, data, dependencies, behavior and constraints. Check knowledge base freshness. | Cite files and observed version. Reassess outdated information. For greenfield, give the absence of a codebase as the reason for N.A. |
| 2.2 Practices Discovery | If included, update findings on tools, build, tests and agreements. Compare against H1–H7 and propose practices to the owner. | Distinguish observed conventions from affirmed ones. Promote only those confirmed by the native procedure. |
| 2.3 Requirements Analysis | Derive functional requirements (FR) and nonfunctional requirements (NFR) from approved sources. Assign ID, owner, limits and measurable criterion. Assess security, privacy, accessibility, reliability, performance, operations, costs, compliance and internationalization. | Check IDs and sources against the traceability table. Refer unknown targets and conflicts for decision. |
| 2.4 User Stories | For relevant journeys or logic, link personas, action and value to requirements. Write Given/When/Then criteria for success, denial, boundaries and failures. | Each criterion must allow independent testing. Break down ambiguous stories or stories without a source. |
| 2.5 Refined Mockups | For a UI or API, detail interaction, errors, empty states and waiting. For screens, address responsiveness, accessibility and reusable components. | Validate states against criteria and usage findings. Revise incomplete flows. |
| 2.6 Domain Design | For new building blocks, model entities, boundaries, dependencies, data owners, integrations and threats. Compare alternatives and record architecture decisions (ADR). | Require human approval, costs and operational and security implications. Keep technical choices as proposals pending a decision. |
| 2.7 Units Generation | Divide the available design into reviewable Units. Map stories or requirements, order dependencies without cycles and identify the smallest integrated slice when relevant. | Verify coverage and an acyclic graph. Resolve cycles or orphaned items before parallelizing. |
| 2.8 Contract Design | At formal boundaries, define interfaces, events, schemas, errors, compatibility, versions, security and validation with producers and consumers. | Link IDs and owners. Compare success and failure examples and reconcile incompatibilities with both sides. |
| 2.9 Delivery Planning | Group Units into deliveries (Bolts), order risks, capacity, milestones and dependencies. Plan review, testing, launch, deferrals and a reproducible command for authorization in the workflow. | Demonstrate a feasible sequence and completion criterion per delivery. Replan if capacity, environment or verification is missing. |

**Gate 2.** The responsible person confirms scope, requirements, criteria, architecture, applicable contracts and plan. Check consistency across versions. Resolve gaps or record an approved disposition with risk and owner. Do not start blocked implementation.

## 3 · Construction

Repeat 3.1–3.5 and applicable review per Unit according to native type and order. Run 3.6–3.7 on the integrated solution. Respect dependencies and the selected mode. Use **Continue automatically** only for eligible routine checkpoints with explicit authorization. Preserve plan approval, the authorized verification command, demonstration of the first integrated slice (walking skeleton), mandatory stops and receipts. Resolve any conflict between the scope profile and required approval before work starts.

| Stage ID and name | Input and actions in order | Evidence to proceed or response to failure |
|---|---|---|
| 3.1 Functional Design | For relevant models or rules, derive entities, validations, transitions, errors and behavior from criteria and contracts. | Check coverage of each assigned AC. Reconcile differences between rules and flows. |
| 3.2 NFR Requirements | For applicable NFRs, detail security, privacy, reliability, latency, scale, accessibility, observability and cost per Unit. Define how to measure them. | Link targets to IDs and approvals. Escalate unsupported targets. |
| 3.3 NFR Design | For targets requiring design, compare solutions and link controls to tests, limits and anticipated failures. | Require a planned demonstration of each target. Revise insufficient controls. |
| 3.4 Infrastructure Design | When necessary, map environments, infrastructure as code, least privilege, secrets, isolation, failures and costs according to the architecture. | Review risks, rollback and security. Correct excessive access before provisioning. |
| 3.5 Code Generation | With the Unit and contracts, obtain plan approval. Implement the authorized slice and tests. Run the recorded command and link code, criteria and evidence. | Require reproducible results and the independent review below. Failure requires a bounded correction and renewed review of affected parts. |
| 3.6 Build and Test | Integrate Units. Run the build and applicable unit, integration, end-to-end, regression, negative and NFR tests. Record commands, environment, logs and coverage. | Check results and cross-Unit traceability. Highlight failures, blockers, unrun checks and exceptions. Follow the native rework decision. |
| 3.7 CI Pipeline | To create or change continuous integration, codify reproducible builds, tests, dependency analysis, security, architecture and traceability. | Demonstrate execution and actual blocking on mandatory failure. Correct configuration or record the outstanding issue if execution is impossible. |

**Code Review at 3.5.** Verify that the workflow engaged an independent reviewer for the current delivery. Compare implementation, contracts, criteria, security, architecture, regressions and quality. Cite severity, reproduction steps, IDs, owner and correction. Reject unproven claims. If native review is absent, obtain an approved equivalent review and identify its source. Plan review alone does not demonstrate code review.

**Gate 3.** Require demonstrated applicable criteria, actual tests, updated documentation, independent review and no open critical findings. Disclose risks and approved exceptions. Do not relax criteria to make tests pass. If the scope profile omits Operation, promotion, environment, authorization, recovery, monitoring and support remain outstanding. Plan coverage in an authorized workflow before any release.

## 4 · Operation

Gather operational evidence by environment and version. Before 4.3 confirm minimum capacity to detect failures, respond and roll back, even when details for 4.4–4.5 come later.

| Stage ID and name | Input and actions in order | Evidence to proceed or response to failure |
|---|---|---|
| 4.1 Deployment Pipeline | If continuous delivery needs changes, define promotion, change management, authorization, versioning, rollback and stopping criteria. | Review configuration and the authorized rollback rehearsal. Suspend promotion if protection is missing. |
| 4.2 Environment Provisioning | When an environment requires preparation or validation, compare actual inventory, data, access, configuration, secrets, capacity and backups against the design. | Record validation and applicable restoration. Correct discrepancies before deployment. |
| 4.3 Deployment Execution | Only with specific authorization and a ready version and environment, execute the controlled release. Record outcome, minimum test, health and actual journeys at the destination. | Compare signals with stopping thresholds. Pause and apply authorized rollback if necessary. Confirm recovery. |
| 4.4 Observability Setup | As needed, configure logs, metrics, traces, costs, dashboards and alerts with limited access, masking and retention. | Demonstrate signal and alert delivery in an authorized test. Correct gaps or leaks before expanding exposure. |
| 4.5 Incident Response | For support and recovery, classify incidents and define contacts, escalation, communication and procedures. Rehearse permitted restoration. | Verify response, recovery and owners. Record failures and preventive actions after an incident. |
| 4.6 Performance Validation | If targets exist, measure authorized representative workloads, cost to serve and reliability against NFRs. | Present results by target, bottlenecks and uncertainties. Reduce risk and repeat measurements after adjustment. |
| 4.7 Feedback & Optimization | In ongoing operations, compare user outcomes, revenue, cost, quality and health with hypotheses and targets. Prioritize improvements and learning. | Show data by period and segment. If the hypothesis fails, take the evidence to the owner to reassess the investment. |

**Final gate.** Verify operations, support, owners, commercial readiness, risks and current documents. Distinguish deployment from commercial success. The owner decides whether to maintain, optimize, stop or invest again. Material changes, new opportunities or refuted hypotheses return to Ideation through a new or reopened intent with authorization.

## Hypothetical end-to-end example

A hypothesis that a segment values an outcome receives an ID and a Test Card. An authorized, dated observation linked to its source would inform the Learning Card. If the person approved the decision, requirement `FR{n}` would reference it. Story `USx.y` and criterion `ACx.y.z` would express the expected effect. Decision `ADR-NNN` would justify the boundary and the contract would define the expected failure. Unit `U{n}` would link code and test to that criterion. The test result and review would support acceptance. After an authorized release, the version would allow comparison of observed behavior with the hypothesis and a decision on a new test. All elements are illustrative.
