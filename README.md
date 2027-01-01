# Evidence-driven product development with AI-DLC

A reusable starter for product owners, designers, engineers, and delivery teams working with AI agents in Codex CLI.

[Quick start](#quick-start) · [Integrated lifecycle](#integrated-lifecycle) · [Operational roadmap](#operational-roadmap) · [GitHub Projects](aidlc/spaces/default/knowledge/aidlc-shared/methodology/PROJECTS-INTEGRATION-GUIDE.md) · [Project skills](#official-openai-skills) · [Documentation](#repository-structure-and-documentation) · [Safe autonomy](#governance-and-safe-autonomy)

## Project overview

Start with a customer problem. Identify the assumption that would cost the most to get wrong, decide what evidence would change your mind, and test it before investing in a solution. When the owner decides to proceed, turn the approved outcome into a specification that agents can implement and reviewers can verify.

The template helps a team answer three questions throughout a project.

- **Why build this?** Link each proposed outcome to observations, alternatives, and a human decision.
- **What counts as done?** Connect requirements and acceptance criteria to implementation, tests, and independent review.
- **What did we learn?** Compare actual results with the original hypothesis and use the findings to decide what to do next.

Agents can carry out routine work within agreed limits. People retain ownership of strategy, material scope, architecture, risk acceptance, and release.

This repository is an independent integration of three published approaches. The template combines these approaches through a local readiness checklist, a workflow guide, and a mapping of engineering controls. No endorsement by Strategyzer, AWS, or OpenAI is implied.

## Three foundational methodologies

### Strategyzer · Testing Business Ideas

Use the **Value Proposition Canvas** to connect customer jobs, pains, and gains to a proposed offering. Use the **Business Model Canvas** to identify assumptions about customers, channels, relationships, revenue, resources, activities, partners, and costs. Prioritize assumptions by the impact of being wrong and the strength of existing evidence.

Before an experiment, write a **Test Card** with the hypothesis, method, metric, threshold, and stopping rule. Afterward, write a **Learning Card** comparing observations with the original threshold. Preserve contrary findings and distinguish supported, refuted, and inconclusive results. The owner uses that evidence to decide whether to proceed, revise, pivot, or stop.

### AWS AI-DLC · Lifecycle orchestration

AI-DLC (AI-Driven Development Life Cycle) organizes a piece of work as an **intent**. A scope profile suggests stages. The approved plan determines which stages apply, their dependencies, the artifacts they produce, and where approval is required. Native records keep decisions and evidence with the work.

In **Specification-Driven Development**, approved requirements, acceptance criteria, and contracts guide implementation. When behavior diverges, correct it or seek approval to revise the specification, then verify again.

### OpenAI Harness Engineering · Conditions for reliable execution

The template adapts Harness Engineering principles into seven disciplines. **H1–H7 are a local organizing convention**, with no claim to be an official OpenAI taxonomy.

| Discipline | Practical question |
|---|---|
| H1 · Context Engineering | Can the agent find the authoritative source and its current version? |
| H2 · Governance Engineering | Which actions and data are authorized in this workspace? |
| H3 · Specification Engineering | Can a reviewer trace the requirement to a decision and a test? |
| H4 · Architecture Guardrails | Can checks detect prohibited dependencies or data access? |
| H5 · Verification Engineering | What actually ran, and what did it demonstrate? |
| H6 · Feedback Loops | How will a failure be reproduced, corrected, and retested? |
| H7 · Continuous Governance | Who detects and resolves drift after changes or releases? |

## Integrated lifecycle

### From a problem to operational feedback

```mermaid
flowchart TD
    P["PRE · Check local readiness"] --> B["CHALLENGE.md · Owner reviews the complete brief"]
    B -->|Approved| GP["GitHub Project bootstrap · private, repo-linked"] --> I["Initialization · 0.1 Workspace Scaffold"]
    I --> D["Ideation · Test the problem"]
    D --> G{"Owner reviews evidence and scope"}
    G -->|Pivot or revise| D
    G -->|Stop| S["Record the decision and stop"]
    G -->|Go| N["Inception · Specify the outcome"]
    N --> A{"Owner approves design and plan?"}
    A -->|Revise| N
    A -->|Yes| C["Construction · Build and verify"]
    C --> R{"Human review of release readiness"}
    R -->|Rework| C
    R -->|Authorized release| O["Operation · Deliver and monitor"]
    O --> F["Feedback · Compare outcomes with hypotheses"]
    F --> H{"Owner decides what changes"}
    H -->|Maintain or optimize| O
    H -->|Stop| S
    H -->|Revisit assumptions| T["New or revised intent"]
    T -->|New project| P
    T -->|New intent in this project| I
    T -->|Reopened| D
```

PRE checks local readiness. On first project entry, owner approval of the complete Challenge is followed by private GitHub Project bootstrap for the exact repository, then native 0.1 Workspace Scaffold. After Initialization, the owner can send discovery back for revision, stop, or approve the move into Inception. Human review also governs the design, delivery, and release decisions. Operational findings can lead to continued operation, a stop, or a new or reopened intent.

### How the methods work together

```mermaid
flowchart TD
    S["Strategyzer · Discovery in Ideation"] -->|Hypotheses and experiments| E["Evidence and owner decisions"]
    A["AI-DLC · Initialization through Operation"] -->|Stages and dependencies| W["Native intent records"]
    E -->|Approved scope and open risks| W
    H["Harness Engineering · PRE through feedback"] -->|Context and guardrails| E
    H -->|Verification and review| W
    W -->|Observed outcomes| S
```

Strategyzer concentrates on discovery and interpreting results. AI-DLC coordinates the work and preserves its records. Harness Engineering applies throughout, from selecting trustworthy inputs during PRE to verifying outcomes in operation.

### What each phase delivers

**PRE** is this template’s readiness checklist. AI-DLC 2.12.0 for Codex defines **five native phases**. Feedback is part of Operation and informs subsequent decisions. The transition reviews below summarize decisions at applicable native gates. Intermediate approvals still apply.

| Phase | Work and outputs | When to proceed |
|---|---|---|
| PRE · Local readiness | Identify the owner, workspace, tools, access boundaries, and sources. Document demonstrated controls and gaps locally. | Resolve blockers and bring the complete challenge to the owner for review. |
| Initialization | After Challenge approval and first-project GitHub Project bootstrap, identify the workspace and project type. Create the intent record, state, and audit structure. | Confirm the correct workspace, repository-linked Project, identifiable intent, and coherent next step. |
| Ideation | Frame the problem, research alternatives, test critical assumptions, and document evidence, risks, and proposed scope. | The owner judges whether the evidence justifies the investment and approves the scope before Inception. |
| Inception | Define requirements, acceptance criteria, architecture decisions, applicable contracts, Units, and the delivery plan. | The owner approves consistent specifications and a feasible plan. Resolve gaps or record their approved disposition. |
| Construction | Implement approved Units, integrate them, and collect build, test, traceability, and independent review evidence. | Demonstrate applicable criteria, update documentation, and close critical findings. Obtain separate authorization for release. |
| Operation | Prepare the environment, release under authorization, monitor, rehearse recovery, and assess actual outcomes. | Confirm support and recovery readiness. The owner decides whether to maintain, optimize, stop, or reinvest. |

## Operational roadmap

Use this as an index to the [stage instructions](aidlc/spaces/default/knowledge/aidlc-shared/methodology/ROADMAP.md). The AI-DLC 2.12.0 graph supplies the numbers, names, and stage slugs for all 33 native stages. **M** means mandatory when included in the plan. **C** means conditional on the stage’s applicability. The [scope matrix](aidlc/spaces/default/knowledge/aidlc-shared/methodology/ARTIFACT-MAP.md) identifies which of the 11 profiles include each stage. A project runs only the stages its approved plan and conditions call for. If the plan omits Operation, release readiness still needs separate coverage.

### How controls and integrations follow delivery

```mermaid
flowchart TD
    P["PRE"] --> J["CHALLENGE.md · First project brief"]
    J -->|Owner approves| GP["GitHub Project bootstrap · private and repo-linked"] --> I["Initialization · 0.1 Workspace Scaffold"]
    I --> D["Ideation · Strategyzer validation"]
    D -->|Gate 1 · Approve evidence and scope| N["Inception · Specifications and contracts"]
    N -->|Gate 2 · Approve design and plan| C["Construction · Spec-driven development"]
    C -->|Gate 3 · Verify delivery| O["Operation · Check release readiness"]
    O -->|Explicit approval| V["Production deployment and monitoring"]
    V --> F["Feedback · Owner reviews outcomes"]
    F -->|New intent| I
    F -->|Revisit the problem| D
    H["Harness Engineering · H1–H7"] -.-> B["Context and authority"]
    B -.-> Q["Traceability and verification"]
    Q -.-> L["Governance and learning"]
    B -.-> P
    Q -.-> C
    L -.-> F
    M["MCP Engineering · If needed"] -.-> T["Discover tools and evidence needs"]
    T -.-> A["Select and test capabilities"]
    A -.-> R["Reassess access and cost"]
    T -.-> D
    A -.-> C
    R -.-> V
```

Solid arrows show the approved path through delivery and the return of feedback to discovery. Dotted arrows show where ongoing work supports that path. Harness Engineering applies throughout. When a project needs the **Model Context Protocol (MCP)**, identify evidence needs during discovery, select capabilities against approved requirements, test them during Construction, and reassess access in Operation. These activities use existing reviews and add no gates.

### First-project checkpoints before native 0.1

The first-project order is PRE readiness, owner approval of the complete CHALLENGE.md, GitHub Project bootstrap for the exact repository, then native 0.1 Workspace Scaffold. PRE, Challenge approval, and Project bootstrap are custom checkpoints; they do not increase the 33-stage native graph.

| Order | Checkpoint | Expected result |
|---:|---|---|
| 1 | PRE readiness | Identify the actual Git root, canonical GitHub remote, repository owner, local MCP schemas, and runtime permission needs. |
| 2 | CHALLENGE.md approval | Owner completes and approves the whole brief. Reuse an existing approval for the same project. |
| 3 | GitHub Project bootstrap | After one-time owner authorization, verify or create one private Project linked to the exact repository and save its verified mapping. If the MCP cannot confirm private creation or repository linkage, report the blocker and stop before native 0.1. |
| 4 | Native 0.1 Workspace Scaffold | Start native Initialization only after the first-project prerequisites are satisfied. |

See the [canonical GitHub Projects integration guide](aidlc/spaces/default/knowledge/aidlc-shared/methodology/PROJECTS-INTEGRATION-GUIDE.md) for fields, the 33 stage cards, Board/Table/Roadmap views, status transitions, safe references, and failure recovery. The guide records local schema limitations; no live Project setup is implied by this template.

### PRE · Local readiness

Before the first intent, follow [PRE.1–PRE.6](aidlc/spaces/default/knowledge/aidlc-shared/methodology/SETUP-CHECKLIST.md) to define boundaries, check tools and the workflow, assess controls, organize sources, and demonstrate readiness. Keep the dated assessment local. Resolve blockers before the challenge review. Recheck only the items affected by later changes.

Inventory existing skills and verify which ones Codex can discover. Include the [MCP Engineering baseline](aidlc/spaces/default/knowledge/aidlc-shared/methodology/INTEGRATION-GUIDE.md#pre--discover-the-baseline) in this assessment. Compare existing tools with the capabilities the project needs. Inspect GitHub Projects tool schemas locally; do not query live Projects during template setup. If baseline tools suffice for other work, record **Not applicable** and continue without configuring an integration.

### 0 · Initialization

The template opens with mandatory custom checkpoints before native **0.1 Workspace Scaffold**: the owner approves the complete [challenge](CHALLENGE.md), then the exact repository’s private GitHub Project is initialized or verified after one-time authorization. The native plan and its existing reviews then govern execution.

AI-DLC prepares the record automatically after authorization. Stop if the workspace or intent is wrong.

| Stage | Purpose | Expected output | Decision or verification |
|---|---|---|---|
| **0.1 Workspace Scaffold**<br>`workspace-scaffold` · M | Prepare the work area. | Intent record tree and in-scope directories. | Verify the root, ownership, and absence of collisions. |
| **0.2 Workspace Detection**<br>`workspace-detection` · M | Identify existing application code. | Greenfield or brownfield classification and detected technologies. | Compare detection with actual files. |
| **0.3 State Initialization**<br>`state-init` · M | Establish the starting checkpoint. | Populated `aidlc-state.md` and audit structure. | Check the intent identity and next applicable stage. |

### 1 · Ideation

Use [Strategyzer discovery cards](aidlc/spaces/default/knowledge/aidlc-shared/methodology/BUSINESS-DISCOVERY.md) to distinguish proposed tests from observed results. If 1.7 is omitted, preserve the owner’s transition decision in the applicable native record.

| Stage | Purpose | Expected output | Decision or verification |
|---|---|---|---|
| **1.1 Intent Capture & Framing**<br>`intent-capture` · M | Identify who faces the problem and why it matters. | Intent statement and stakeholder map. | Owner confirms the problem and observable outcome. |
| **1.2 Market Research**<br>`market-research` · C | Investigate behavior and alternatives. | Competitive analysis, market trends, and build-or-buy findings. | Check sources, dates, sampling bias, and gaps. |
| **1.3 Feasibility & Constraints**<br>`feasibility` · C | Test the most consequential uncertainties. | Feasibility assessment, constraints, and risk log. | Compare observations with Test Card thresholds. Escalate unresolved blockers. |
| **1.4 Scope Definition**<br>`scope-definition` · M | Define the smallest useful outcome. | Scope document and prioritized intent backlog. | Owner confirms measures, exclusions, and assumptions. |
| **1.5 Team Formation**<br>`team-formation` · C | Match capacity and skills to the work. | Team assessment, skill matrix, and assignments. | Check availability, authority, and reviewer independence. |
| **1.6 Rough Mockups**<br>`rough-mockups` · C | Explore journeys before committing to a design. | Wireframes and user flows. | Compare observations with the value hypothesis and revise weak flows. |
| **1.7 Approval & Handoff**<br>`approval-handoff` · M | Bring the evidence together for an investment decision. | Initiative brief and decision log. | Owner chooses go, revise, pivot, or stop and assigns open risks. |

### 2 · Inception

Turn approved evidence into specifications. Resolve gaps in scope, architecture, and contracts with the owner before implementation.

| Stage | Purpose | Expected output | Decision or verification |
|---|---|---|---|
| **2.1 Reverse Engineering**<br>`reverse-engineering` · C | Understand an existing codebase. | CodeKB findings on behavior, architecture, and dependencies. | Confirm source revision and freshness. Skip for greenfield work. |
| **2.2 Practices Discovery**<br>`practices-discovery` · C | Identify working conventions and tools. | Practice proposals, discovered rules, and supporting evidence. | Promote only practices affirmed by the owner. |
| **2.3 Requirements Analysis**<br>`requirements-analysis` · M | Translate approved outcomes into measurable requirements. | Functional and nonfunctional requirements with traceability IDs. | Check sources, owners, and measurable acceptance criteria. |
| **2.4 User Stories**<br>`user-stories` · C | Describe user actions and expected value. | Personas, stories, and acceptance criteria. | Test each criterion independently, including denial and boundary cases. |
| **2.5 Refined Mockups**<br>`refined-mockups` · C | Specify interactions and edge states. | Mockups, interaction specification, and accessibility checklist. | Check loading, empty, error, and accessible states against criteria. |
| **2.6 Domain Design**<br>`domain-design` · C | Define components, data ownership, and boundaries. | Component catalog and architecture decision records. | Obtain human approval after comparing risks, costs, and alternatives. |
| **2.7 Units Generation**<br>`units-generation` · M | Divide the design into reviewable Units. | Unit definitions, dependency graph, and story map. | Check coverage and resolve cycles before parallel work. |
| **2.8 Contract Design**<br>`contract-design` · C | Agree on behavior across boundaries. | Contract summary with interface or event schemas. | Check consumer and producer agreement on versions and errors. |
| **2.9 Delivery Planning**<br>`delivery-planning` · M | Sequence Units into delivery increments called Bolts. | Bolt plan, team allocation, and dependency map. | Confirm capacity, risk order, and completion criteria. |

### 3 · Construction

Apply 3.1–3.5 per Unit as appropriate. Code review belongs with 3.5 in this distribution. Verify the integrated solution in 3.6 and automate checks in 3.7 when included.

| Stage | Purpose | Expected output | Decision or verification |
|---|---|---|---|
| **3.1 Functional Design**<br>`functional-design` · C | Specify Unit behavior. | Entities, rules, workflows, and state transitions. | Check every assigned acceptance criterion against the design. |
| **3.2 NFR Requirements**<br>`nfr-requirements` · C | Make nonfunctional requirements measurable per Unit. | Quality targets, measurement methods, and technology decisions. | Trace each target to an approved need. |
| **3.3 NFR Design**<br>`nfr-design` · C | Design controls to meet quality targets. | Quality designs and logical components. | Map each target to a control, failure mode, and test. |
| **3.4 Infrastructure Design**<br>`infrastructure-design` · C | Plan environments and infrastructure. | Infrastructure specification, monitoring design, and pipeline design. | Review isolation, privileges, recovery, and cost. |
| **3.5 Code Generation**<br>`code-generation` · M | Implement the approved Unit and tests. | Code, generation plan, test instructions, and traceability. | Approve the plan before building. Run authorized checks and obtain independent code review. |
| **3.6 Build and Test**<br>`build-and-test` · M | Integrate Units and verify the solution. | Build instructions, test results, and cross-Unit traceability. | Inspect actual results, coverage, failures, and unrun checks. |
| **3.7 CI Pipeline**<br>`ci-pipeline` · C | Automate repeatable verification. | CI configuration and quality gates. | Demonstrate a passing run and a required check blocking a failure. |

### 4 · Operation

Before deployment, establish minimum detection, response, and rollback capability even when detailed observability and incident planning follow later. A passing build alone does not authorize production access.

| Stage | Purpose | Expected output | Decision or verification |
|---|---|---|---|
| **4.1 Deployment Pipeline**<br>`deployment-pipeline` · C | Plan controlled promotion and rollback. | Deployment strategy, delivery configuration, and rollback runbook. | Review release authority, stop criteria, and rollback rehearsal. |
| **4.2 Environment Provisioning**<br>`environment-provisioning` · C | Prepare and validate the target environment. | Environment inventory and validation report. | Verify access, capacity, isolation, and applicable restore checks. |
| **4.3 Deployment Execution**<br>`deployment-execution` · C | Deploy the authorized version to the target, including production when approved. | Deployment log, smoke tests, and health report. | Confirm explicit authorization before rollout. Compare health with stop limits and roll back when required. |
| **4.4 Observability Setup**<br>`observability-setup` · C | Make service behavior and failures visible. | Dashboards, alarms, service-level objectives, log queries, and traces. | Test signal capture, redaction, and alert delivery. |
| **4.5 Incident Response**<br>`incident-response` · C | Prepare for incidents and recovery. | Runbooks, incident plan, and escalation matrix. | Rehearse permitted recovery and assign preventive actions after incidents. |
| **4.6 Performance Validation**<br>`performance-validation` · C | Measure behavior under representative, authorized load. | Load test plan, results, and NFR validation matrix. | Compare each target with measurements and retest after changes. |
| **4.7 Feedback & Optimization**<br>`feedback-optimization` · C | Use operational evidence for continuous improvement. | Service-level, cost, and drift reports plus feedback actions. | Owner compares outcomes with hypotheses and decides whether to maintain, optimize, stop, or revisit the intent. |

## Official OpenAI skills

A **skill** teaches an agent how to perform a task. An **MCP server** exposes tools or resources the agent may need to perform it. A skill can guide a review of local evidence without requiring an external connection. Access to external records requires its own authorization.

Keep all AWS AI-DLC skills and built-in Codex system skills intact. Never replace, duplicate, or modify them. For additional externally sourced project skills, this template permits **only [openai/skills](https://github.com/openai/skills)**. Prefer the [official curated catalog](https://github.com/openai/skills/tree/main/skills/.curated).

1. **PRE** — Inventory what exists and verify availability in the active project. No advance installation is required.
2. **Ideation and Inception** — Identify gaps from business questions, approved requirements, and architecture. Use existing capabilities whenever they suffice.
3. **Before the relevant stage** — Check the live repository for a suitable skill and current installation instructions. Verify the revision, compatibility, and minimum permissions. Install only what is needed through a supported method targeting the project’s `.agents/skills/` directory. Avoid user-wide installation defaults.
4. **Construction and Operation** — Reuse authorized skills autonomously within scope. Compare results with acceptance criteria and operational outcomes. Record improvements, limitations, and gaps.

If no suitable official skill exists, record the gap and use an authorized fallback. Unofficial alternatives are excluded. Creating a new skill requires explicit human authorization. See the [selection procedure and project skill record](aidlc/spaces/default/knowledge/aidlc-shared/methodology/INTEGRATION-GUIDE.md#official-skill-policy) for provenance, installation status, permissions, and validation evidence.

## System requirements

| Requirement | What to prepare |
|---|---|
| Git | A Git working tree for the target project so Codex can discover project hooks. |
| Codex CLI | **0.145.0 or later**, the minimum for this AI-DLC distribution. |
| Model access | An authenticated provider and model configured for Codex. Keep credentials outside the repository. |
| GitHub Projects | An existing GitHub repository, an authorized official Projects MCP, and owner approval for the exact private Project and routine stage sync. Check current schema support at runtime. |
| AI-DLC | The `aidlc` executable and its runtime on `PATH`. This template maps to **2.12.0**. Match the project distribution or reconcile version differences before use. |
| Project-specific tools | Add build tools, test runners, integrations, and deployment access only when approved work requires them. |

The template leaves the product stack open. Select technologies during the relevant design and planning stages based on requirements, constraints, and approved architecture. GitHub Projects synchronization requires an authorized official github_projects MCP and a repository-specific runtime check; this template does not alter global MCP configuration. See the [AI-DLC Codex CLI guide](https://awslabs.github.io/aidlc-workflows/guide/harnesses/codex-cli/) for installation and project setup.

## Quick start

### 1. Start from a clean baseline

Start each new project with a fresh [CHALLENGE.md](CHALLENGE.md). Keep the template blank in the reusable baseline. In the project copy, replace the prompts with the owner's context, primary objective, essential requirements, and description of success. Technical preferences may change during architecture review unless the owner explicitly marks them mandatory.

On GitHub, choose **Use this template** if available, create a repository with the intended visibility, then clone your new repository. Alternatively, clone a reviewed release from a clean distribution. Verify the source and its history are suitable for reuse before sharing a copy.

**PowerShell** — run from the parent directory. Enter your new repository URL or the clean distribution URL. For a release, enter its tag.

```powershell
$repo = Read-Host "Repository URL"
$tag = Read-Host "Release tag (leave blank for a new repository)"
if ($tag) {
    git clone --branch $tag --single-branch $repo my-project
} else {
    git clone $repo my-project
}
Set-Location my-project
```

Cloning a tag leaves Git in detached HEAD state. For that route, create a working branch with `git switch -c project-start`. The clone still points to the source repository. Confirm the intended destination before any remote changes.

### 2. Check the environment and open Codex

**PowerShell** — run in the project root.

```powershell
git rev-parse --show-toplevel
git status --short
git --version
codex --version
Get-Command aidlc
aidlc --version
aidlc doctor
```

Confirm the root and versions, review warnings, and resolve blocking errors. If `aidlc` is missing after installation, fully reopen the terminal or editor. If it remains unavailable, check that the installer’s binary directory is on `PATH`. Review the project’s instructions and hooks before trusting the workspace.

Launch Codex from the same directory.

```powershell
codex
```

### 3. Confirm readiness inside Codex

**Codex chat** — enter these requests individually. The `$aidlc` prefix belongs in chat, not in PowerShell.

```text
$aidlc --doctor
$aidlc --help
$aidlc --status
```

Use them to check the integration, inspect available scopes and options, and see whether work is already active. Complete the [PRE checklist](aidlc/spaces/default/knowledge/aidlc-shared/methodology/SETUP-CHECKLIST.md) for the first use of this project. Identify the owner and adapt the context and permissions to the project. Later, revisit only checks affected by changes.

### 4. Choose one way to start

For a first intent, begin in ordinary Codex chat before sending a workflow command.

```text
Help me complete CHALLENGE.md. Ask short questions about unanswered items, preserve unknowns, and show me the complete challenge for one final approval before starting work.
```

Reuse an already approved Challenge. After PRE and Challenge approval, complete the GitHub Project bootstrap in the [canonical guide](aidlc/spaces/default/knowledge/aidlc-shared/methodology/PROJECTS-INTEGRATION-GUIDE.md) before native 0.1. If private creation, repository linkage, or authorization is unavailable, report the blocker and do not start native Initialization. Then choose one option below. Use the approved goals to frame discovery and trace them through specifications, design, and acceptance. The [artifact map](aidlc/spaces/default/knowledge/aidlc-shared/methodology/ARTIFACT-MAP.md#challenge-traceability) explains how to preserve the original and link later decisions.

**For a new business problem**, use this first-use prompt in Codex chat.

```text
$aidlc compose "Start with business problem framing from the approved CHALLENGE.md. Use the integrated Strategyzer discovery guide. Ask about the last occurrence, current alternatives and cost of the problem. Separate observations from assumptions. Propose the highest-risk hypothesis, a Test Card and the evidence needed for a Learning Card. Identify what remains unknown. Obtain separate authorization before any external experiment. Stop before Inception until I explicitly approve the evidence and scope. Do not implement a solution during discovery."
```

Review the proposed plan, edit missing or excessive coverage, then approve or reject it. If the evidence is insufficient, keep the decision open or change direction.

**For work that fits a native scope**, select a profile from `$aidlc --help` instead. For example, when addressing a known defect, replace the bracketed description and use this alternative in Codex chat.

```text
$aidlc --scope bugfix "Correct [observed failure] and verify [expected behavior] with a regression test."
```

Check the selected profile against the decision at hand. For example, the 2.12.0 `mvp` profile omits Market Research, Team Formation, and Approval & Handoff. For a new product, ensure research and the owner’s transition decision are covered even when those stages are absent.

### 5. Resume an existing intent

Open Codex in the same project and check `$aidlc --status`. Use `$aidlc` to continue the active intent from its checkpoint. To select another intent, list records with `$aidlc intent`, then use `$aidlc intent <name>` with the listed name. Keep the existing record and approvals intact.

## Business discovery reference book

David J. Bland and Alexander Osterwalder wrote *Testing Business Ideas: A Field Guide for Rapid Experimentation*. The book provides practical guidance on identifying risky assumptions, choosing experiments, and interpreting evidence. The examples help design a test. Only evidence from the relevant customers and context can support a claim about your project.

For deeper study and experiment design, buy a legitimate print or digital copy through [Strategyzer](https://www.strategyzer.com/library/testing-business-ideas-book) or [Wiley](https://www.wiley.com/en-us/shop/general-introductory-business-management/testing-business-ideas-a-field-guide-for-rapid-experimentation-p-9781119551447). The book is neither included in the starter nor required to run AI-DLC.

If you are authorized to keep a private local reference, the optional default-space location is `aidlc/spaces/default/knowledge/documents/private/`. Keep it out of bulk ingestion and synchronization. **Never distribute the PDF, extracted text, or index.** The default-space private directory and derived `knowledge/documentkb/` directory have Git exclusions. Verify both in the target project, especially after changing spaces.

```powershell
git check-ignore -v -- aidlc/spaces/default/knowledge/documents/private/probe aidlc/spaces/default/knowledge/documentkb/probe
git ls-files --stage -- aidlc/spaces/default/knowledge/documents/private/ aidlc/spaces/default/knowledge/documentkb/
```

The first command should show both ignore rules. The second should return no entries. Neither creates a file. If private material is tracked, stop publication and review the history with the owner.

## Repository structure and documentation

```text
.
├── README.md
├── AGENTS.md
├── CHALLENGE.md
├── .gitignore
├── .agents/
│   └── skills/
├── .codex/
│   ├── agents/
│   ├── hooks/
│   ├── rules/
│   ├── scopes/
│   ├── sensors/
│   └── tools/
└── aidlc/spaces/default/
    ├── memory/
    ├── knowledge/aidlc-shared/
    │   └── methodology/
    │       ├── README.md
    │       ├── SETUP-CHECKLIST.md
    │       ├── ROADMAP.md
    │       ├── BUSINESS-DISCOVERY.md
    │       ├── HARNESS-GUIDE.md
    │       ├── INTEGRATION-GUIDE.md
    │       └── ARTIFACT-MAP.md
    └── intents/                 Created or populated as work begins
```

## Persistent project context

The blank [context tree](context/README.md) is a persistent navigation layer for future sessions. It differs from the model's temporary context window: concise files point to the minimum relevant project knowledge without copying conversation history or native specifications. It includes PRE checks, the custom challenge checkpoint, phase indexes, and one template for each installed native stage.

For a new project, complete and approve [CHALLENGE.md](CHALLENGE.md) first. Once an intent exists, follow the retrieval order in the context index: native intent and state, relevant phase index, active stage context, necessary upstream context, then authoritative specifications and evidence. Keep the root starter templates unpopulated; project-specific summaries belong to the project's authorized workspace. Update affected summaries in the same work unit as material changes. The decision log is an index; native AI-DLC decisions and audit history remain authoritative.

| Read this | When you need to |
|---|---|
| [AGENTS.md](AGENTS.md) | Understand workspace conventions, authority, and resumption. |
| [Methodology overview](aidlc/spaces/default/knowledge/aidlc-shared/methodology/README.md) | Interpret terminology, source precedence, and maintenance responsibilities. |
| [Setup checklist](aidlc/spaces/default/knowledge/aidlc-shared/methodology/SETUP-CHECKLIST.md) | Establish readiness for a new project. |
| [Roadmap](aidlc/spaces/default/knowledge/aidlc-shared/methodology/ROADMAP.md) | Find the applicable stage, its actions, and exit criteria. |
| [Business discovery](aidlc/spaces/default/knowledge/aidlc-shared/methodology/BUSINESS-DISCOVERY.md) | Frame hypotheses and design experiments with Test Cards and Learning Cards. |
| [Harness guide](aidlc/spaces/default/knowledge/aidlc-shared/methodology/HARNESS-GUIDE.md) | Assess controls, evidence quality, and feedback loops. |
| [Project skills and MCP Engineering](aidlc/spaces/default/knowledge/aidlc-shared/methodology/INTEGRATION-GUIDE.md) | Select official skills, record their effectiveness, and separately assess, verify, or retire external capabilities. |
| [Artifact map](aidlc/spaces/default/knowledge/aidlc-shared/methodology/ARTIFACT-MAP.md) | Find stage owners, dependencies, paths, and deliverables. |
| [Persistent context index](context/README.md) | Retrieve only the project context relevant to an active intent and stage. |

**Reusable guidance** lives in `methodology/`. **Project-specific work** belongs in the active space. AI-DLC stores each intent under `aidlc/spaces/<space>/intents/<YYMMDD>-<label>/`. The paths below are relative to that record and appear as the applicable stages run.

| Record path | Purpose |
|---|---|
| `ideation/intent-capture/intent-statement.md` | Problem and intended outcome |
| `inception/requirements-analysis/requirements.md` | Functional and nonfunctional specifications |
| `inception/domain-design/decisions.md` | Architecture decision records |
| `inception/contract-design/contract-summary.md` | Interface and contract decisions |
| `construction/build-and-test/test-results.md` | Actual test evidence |
| `audit/` | Native decision and workflow history |

Keep application code and executable tests in the approved workspace, linked to the intent. Keep local readiness assessments, private sources, machine-specific diagnostics, and temporary files out of the public starter. Never carry a previous project’s approvals or evidence into a new one.

## Continuous database documentation

Projects that use a database maintain a shared model in the application repository. Start with entities and relationships during Inception. Detail physical design, migrations, and persistence behavior during Construction. For projects without a database, mark the policy **Not applicable** in the existing scope assessment and skip these files.

- `docs/database-physical-model.md` describes storage objects, fields, keys, indexes, constraints, security policies, and design rationale.
- `docs/database-relationships.md` maps relationships and cardinalities with diagrams suited to the data model.
- `docs/database-mapping.md` connects stored objects to application code, queries, and transformations when such mappings exist.

Create each view when applicable. Agents update affected views together with each design or implementation change, including renames and removals. Link the reason and source revision, distinguish proposals from implemented and verified state, and report evidence gaps. Routine edits proceed autonomously under existing approval boundaries.

Completion requires current documentation and verified agreement with implementation. Use the [artifact map](aidlc/spaces/default/knowledge/aidlc-shared/methodology/ARTIFACT-MAP.md#database-documentation), [delivery roadmap](aidlc/spaces/default/knowledge/aidlc-shared/methodology/ROADMAP.md#database-modeling-and-delivery), and [verification guidance](aidlc/spaces/default/knowledge/aidlc-shared/methodology/HARNESS-GUIDE.md#database-consistency-check) to trace decisions and checks.

## Governance and safe autonomy

| Agents may carry out within approved scope | People decide or explicitly authorize |
|---|---|
| Read relevant sources, propose hypotheses, and prepare experiments. | Strategy, customer contact, external research, spending, and material scope. |
| Draft specifications, compare designs, and flag risks. | Architecture, risk acceptance, exceptions, and changes to approved requirements. |
| Edit local files, run authorized checks, fix defects, and repeat verification. | Destructive or irreversible actions, remote changes, merges, production access, and release. |

Grant the least access needed for the task. Keep routine, reversible work inside the authorized workspace autonomous. Stop at mandatory gates, missing critical information, or permission conflicts. Escalate repeated failures with reproduction steps, attempted fixes, and remaining risk.

A written policy describes the expected behavior. **Verify the effect.** Check actual permissions and demonstrate that a required automated check blocks a known failure in an authorized test environment. Distinguish advisory findings from blocking checks. Record the command, environment, result, and limitations. A skipped or blocked test remains unverified.

Before declaring work complete, trace the approved criteria to observed results, review the documentation, and obtain independent review with no unresolved critical findings. Keep technical verification distinct from human approval.

## Reuse, maintenance and references

- **For another project**, start with a reviewed clean baseline. To reuse only the method in an existing AI-DLC workspace, copy the `methodology/` folder into the active space’s `knowledge/aidlc-shared/` directory. Establish that project’s own context, owners, and boundaries.
- **When risk or scope changes**, adjust workflow depth, reviews, and test coverage to match the work. Explain omissions and obtain approval for material changes.
- **When AI-DLC changes**, compare the installed version, stage graph, scope matrix, and artifact contracts with the roadmap and artifact map. Update affected mappings and record the review date, version, and rationale.
- **After delivery**, compare real outcomes with the original hypotheses. Turn recurring failures into proposed tests or controls, check their effectiveness, and return material changes to discovery with owner authorization.

### Official sources

- Strategyzer — [Testing Business Ideas](https://www.strategyzer.com/library/testing-business-ideas-book) · [Test Card](https://www.strategyzer.com/library/validate-your-ideas-with-the-test-card) · [Learning Card](https://www.strategyzer.com/library/capture-customer-insights-and-actions-with-the-learning-card)
- AWS Labs — [AI-DLC Workflows](https://github.com/awslabs/aidlc-workflows) · [Codex CLI integration](https://awslabs.github.io/aidlc-workflows/guide/harnesses/codex-cli/)
- OpenAI — [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)

Respect each upstream project’s license and each author’s rights. Retain applicable notices and attribution when reusing or redistributing permitted material. References to third-party works grant no redistribution rights.
