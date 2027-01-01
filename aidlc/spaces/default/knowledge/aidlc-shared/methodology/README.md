# From hypothesis to operation

This guide helps the product owner and agents decide **which uncertainty to resolve now, what evidence to use and who can authorize the next step**. Start with [PRE](SETUP-CHECKLIST.md) before the first assignment. If an initiative (intent) already exists, check its native state and open the corresponding row in the [roadmap](ROADMAP.md).

- **Testing Business Ideas** guides the choice of hypotheses and tests. Observed results inform decisions.
- **AWS AI-DLC** defines the current plan, dependencies, artifacts and approvals. Each stage runs within a single workflow.
- **Harness Engineering** organizes context, boundaries and checks throughout that workflow. This guide adapts PRE, H1–H7 and transition summaries. They create no additional phases, approvals or states.

The [integration guide](INTEGRATION-GUIDE.md) distinguishes procedural expertise from access to external tools. Preserve AWS AI-DLC and built-in Codex skills. Additional externally sourced project skills must come exclusively from [openai/skills](https://github.com/openai/skills), preferably its curated catalog. Verify availability and installation instructions when selecting a skill.

Assess [Model Context Protocol integrations](INTEGRATION-GUIDE.md#mcp-engineering) separately. Start with existing tools. Most optional application capabilities can use an approved fallback when an MCP is missing. The template’s per-repository GitHub Projects projection is a separate first-project prerequisite; its runtime checks and schema blockers are defined in the [canonical guide](PROJECTS-INTEGRATION-GUIDE.md).

Use the [GitHub Projects integration guide](PROJECTS-INTEGRATION-GUIDE.md) for the first-project bootstrap and agent-driven projection of native stage state. It adds no native stage and makes no claim of background synchronization.

## Persistent context and progressive disclosure

Use the repository [context index](../../../../../../context/README.md) as a navigation layer for an active intent. Resolve native state first, then load the relevant phase and stage summaries, necessary dependencies, and underlying native artifacts. Do not load the entire context tree. Keep summaries synchronized with material changes in the same work unit; native state, specifications, approvals, and audit history remain authoritative. See [H1 Context Engineering](HARNESS-GUIDE.md#h1--context-engineering) and the [artifact map](ARTIFACT-MAP.md#persistent-context).

## First project entry

Use the blank root [CHALLENGE.md](../../../../../../CHALLENGE.md) in each new project. Capture the owner's overview, task, core requirements, and success expectations while completing PRE. Before native 0.1 Workspace Scaffold, the mandatory custom checkpoints require owner approval of the complete brief, then an authorized private GitHub Project linked to the exact repository. Reuse the approved Challenge and verified Project for the same repository. Resume existing intents through their native records.

Follow the [interview instructions](../../../../../../AGENTS.md#new-project-or-first-intent) and [traceability guidance](ARTIFACT-MAP.md#challenge-traceability). The approved brief sets the original direction. Discovery establishes evidence, and later specifications define testable behavior.

## How to use and adapt this guide

1. Identify the space, human owner, permissions and scope profile. Compare the installed version with the [catalog](ARTIFACT-MAP.md). Resolve any discrepancies in the mapping before following the numbering.
2. Consult only the inputs for the active stage. Perform authorized work, record evidence in the native artifact and present pending decisions together when the workflow permits. The responsible person decides strategy, material scope, architecture, high risk and release.
3. To reuse the guide, copy only this folder into `aidlc/spaces/<espaço>/knowledge/aidlc-shared/`. Repeat PRE locally. Replace angle-bracket placeholders only in intent records. Keep data, decisions, costs and credentials out of this guide.

## Roadmap terminology

- An **Intent** is a registered initiative. The **scope profile** suggests stages for that type of work. A **gate** is a checkpoint or decision point. The current plan determines what applies.
- An **MVP** is the minimum viable product for evaluating a value proposition. It does not imply choosing the `mvp` scope.
- **FR** identifies a required function and **NFR** a quality or constraint. **US** identifies a user story and **AC** an acceptance criterion. **Given/When/Then** describes context, action and expected result.
- An **ADR** records an architecture decision. An **API** is a communication interface. **U** identifies the Unit implementing part of the scope.
- A **Build** produces an executable or distributable version. **CI/CD** combines continuous integration and continuous delivery. **Lint** checks coding standards. **Rollback** restores a previous version.

## Authority and maintenance

Follow applicable rules and approved human decisions. For business claims, seek validated evidence first, then approved requirements and applicable technical decisions. External references guide the method. If an observation contradicts a decision, preserve both, explain the impact and request review by the owner before changing the approved baseline. Find the current version using its identifier and supersession link.

The files below provide reusable guidance. Each link points to the canonical location in this folder. The designated owner reviews the document when its input or method changes. Material changes require human approval.

| Document | Owner and review occasion | Input → use |
|---|---|---|
| [README](README.md) | Method owner, PRE and version changes | Sources and rules → navigation and authority |
| [SETUP-CHECKLIST](SETUP-CHECKLIST.md) | Maintainer, PRE and environment changes | Installation and boundaries → readiness check |
| [ROADMAP](ROADMAP.md) | Delivery lead, PRE and workflow changes | Graph and scope profile → next action and exit criterion |
| [BUSINESS-DISCOVERY](BUSINESS-DISCOVERY.md) | Product, Ideation and method reviews | Uncertainties → test design and interpretation |
| [HARNESS-GUIDE](HARNESS-GUIDE.md) | Engineering, PRE and retrospectives | Risks and rules → controls and expected evidence |
| [INTEGRATION-GUIDE](INTEGRATION-GUIDE.md) | Integration owner, PRE and changes to capabilities or access | Capability gaps and approved needs → official skill selection, MCP decisions, validation, and retirement |
| [PROJECTS-INTEGRATION-GUIDE](PROJECTS-INTEGRATION-GUIDE.md) | Maintainer, first-project bootstrap and native stage transitions | Repository identity and native state → private Project mapping, safe views, synchronization, and recovery |
| [ARTIFACT-MAP](ARTIFACT-MAP.md) | Maintainer, PRE and AI-DLC updates | Stage contracts → destinations, authors and dependencies |

## Sources and history

Edition 1.1 · reviewed 2027-01-01 · added per-repository GitHub Projects operational guidance and documented local MCP schema limitations; the AI-DLC Codex 2.12.0 native stage graph remains unchanged. For each new edition, record the date, reference version and reason. Compare the local files listed in the catalog with the distribution in use.

2027-01-01 · AI-DLC Codex 2.12.0 · Added conditional MCP guidance to track integration needs and evidence within existing stages. The native stage inventory and H1–H7 remain unchanged.

2027-01-01 · AI-DLC Codex 2.12.0 · Added project-local skill selection and effectiveness reviews to distinguish procedural gaps from requests for new access.

Consult these references when authorized. Local use requires no remote access.

- Strategyzer, [Testing Business Ideas](https://www.strategyzer.com/library/testing-business-ideas-book-summary), [Test Card](https://www.strategyzer.com/library/validate-your-ideas-with-the-test-card) and [Learning Card](https://www.strategyzer.com/library/capture-customer-insights-and-actions-with-the-learning-card).
- AWS, [repository](https://github.com/awslabs/aidlc-workflows), [phases and stages](https://awslabs.github.io/aidlc-workflows/guide/04-phases-and-stages/) and [artifacts](https://awslabs.github.io/aidlc-workflows/guide/14-artifacts-reference/).
- OpenAI, [Harness Engineering](https://openai.com/index/harness-engineering/). The H1–H7 breakdown is this guide’s practical interpretation.
