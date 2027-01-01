# Per-repository GitHub Projects integration

This guide defines GitHub Projects as a private, per-repository view of native AI-DLC progress. The native plan, state, decisions, approvals, and verified artifacts remain authoritative. The Project is a projection and never changes native scope, state, or approval.

This is an agent-driven procedure at existing AI-DLC boundaries. It adds no native stage, hook, skill, gate, background job, or unattended synchronization. Use only the official GitHub Projects MCP methods exposed and authorized in the active session. Do not change global MCP configuration as part of routine synchronization.

## First-project checkpoint before native 0.1

For a new project or its first intent, follow this order:

1. Complete PRE readiness. Identify the actual working tree root and inspect its GitHub remotes locally. Do not create a repository, change a remote, publish files, or push.
2. Have the owner complete and approve the whole root CHALLENGE.md. Preserve uncertainty and reuse an existing approval for the same project.
3. After Challenge approval and before native 0.1 Workspace Scaffold, identify the one exact repository and authorized owner. Normalize the canonical GitHub remote to owner and repository. Obtain the immutable repository ID from an authorized read-only metadata response when the available MCP provides it. If the root, remote, owner, or identity is absent or ambiguous, ask the owner to identify the correct repository.
4. Inspect the currently exposed official GitHub Projects MCP methods and schemas, runtime identity, repository access, and available write capability. Tool visibility alone does not prove authentication, authorization, or successful writes.
5. Obtain one explicit owner authorization naming the destination repository, private Project creation, and the allowed routine stage-card synchronization. Do not repeat approval for ordinary updates within that exact authorized boundary. Never broaden the owner, repository, Project, or permitted data.
6. Search the identified owner’s Projects before creation. Reuse only a Project whose immutable identity and repository association are verified against this exact repository. Never match by title alone. If none exists, create one named after the actual repository only when the available schema can explicitly create it as private and link it to that repository. Otherwise report the blocker and stop before native 0.1; do not assume a default visibility, create an unlinked Project, or use another API as a workaround.
7. Save verified identifiers to the local mapping described below. Read back each successful creation or update before claiming it succeeded. Provision cards, fields, and views only through supported MCP methods. Record unavailable capabilities as limitations or pending synchronization.

PRE, Challenge, and Project bootstrap are custom checkpoints, not native stages. They do not increase the native count. Once the Project identity is established, native AI-DLC proceeds through its selected plan. If a later field, card, or view operation is unsupported, report the precise limitation and record pending synchronization; continue permitted native work without claiming the projection is complete.

When resuming an existing intent, do not repeat first-project creation. Reconcile the active native state with the mapped Project and item IDs. If the mapping is missing or ambiguous, stop Project writes and ask the owner to identify the correct repository or Project.

## Repository and intent identity

- Detect the Git root with the local Git command and inspect the actual remotes. Parse supported HTTPS and SSH GitHub URL forms into canonical owner/repository values. Do not hardcode an account, organization, repository name, or the template repository.
- Treat multiple plausible remotes, a non-GitHub remote, an inaccessible remote, or a repository mismatch as ambiguity. Ask the owner; do not select whichever name happens to match a Project title.
- Verify the authenticated GitHub identity with an available official read-only identity method and verify repository ownership or access with authorized metadata. An account identity does not by itself prove write permission.
- Store the immutable repository node ID when the authorized response exposes one. If it is unavailable, store canonical owner/name and the exact remote, mark the immutable ID unavailable, and require owner confirmation before reuse.
- Maintain exactly one Project mapping per repository identity. Separate intents inside that repository by the stable native intent ID. Never copy one repository’s Project mapping into another repository.
- Use the stable stage key repository-ID / native-intent-ID / native-stage-ID. Keep the key and returned Project item ID in the local mapping. Never use the card title as the identity key.
- Treat Project bootstrap and stage synchronization as idempotent: search before creating, reconcile by stable key and mapped item ID, read back every write, and make no external call when values are unchanged. If duplicate candidates or ambiguous mappings exist, stop and ask the owner; never create a second Project or card to work around ambiguity.

The blank template is [context/github-project-map.template.json](../../../../../../context/github-project-map.template.json). Copy it only when an authorized project needs a real mapping. Record repository root, canonical remote, owner/name, repository ID when available, Project ID/number/URL, returned field/value/view IDs, per-intent stage item IDs, last verified sync, and pending-sync reason/time. Do not put credentials, full Challenge text, customer records, private evidence, or secrets in the mapping. Keep the reusable template empty.

## Stage cards and applicability

Create one Project item for each of the 33 native stages in the installed graph, ordered by native numeric ID and grouped by phase. The stable card identity is repository / intent / native stage ID. Use the canonical native stage name and derive a short, sanitized purpose from that stage’s graph condition or canonical stage context. Do not create cards for PRE, Challenge, Project bootstrap, gates, or any other invented stage.

Prefer draft Project items when the current official schema supports them. If it does not, do not create repository issues or pull requests unless the owner explicitly authorizes that alternative.

Before an approved scope/compose plan is selected, leave every native stage at Not Started and record applicability as not yet assessed. After the native plan is agreed, mark omitted conditional stages Not Applicable and record the reason. Never use Done for an omitted stage. Preserve all cards on resume, replan, or scope change; reconcile by stable key and mapped item ID. Do not delete or archive cards without separate owner approval.

The graph snapshot below was read locally from .codex/tools/data/stage-graph.json. “Execution” and “Scope profiles” reproduce graph metadata; they do not substitute for the approved runtime plan or stage condition. At this baseline there are 33 stages across five native phases.

| Order | Stage ID | Native name | Slug | Phase | Execution | Scope profiles in graph |
|---:|---|---|---|---|---|---|
| 1 | 0.1 | Workspace Scaffold | workspace-scaffold | initialization | ALWAYS | enterprise, feature, mvp, poc, bugfix, refactor, infra, security-patch, classic, workshop, express |
| 2 | 0.2 | Workspace Detection | workspace-detection | initialization | ALWAYS | enterprise, feature, mvp, poc, bugfix, refactor, infra, security-patch, classic, workshop, express |
| 3 | 0.3 | State Initialization | state-init | initialization | ALWAYS | enterprise, feature, mvp, poc, bugfix, refactor, infra, security-patch, classic, workshop, express |
| 4 | 1.1 | Intent Capture & Framing | intent-capture | ideation | ALWAYS | enterprise, feature, mvp, poc |
| 5 | 1.2 | Market Research | market-research | ideation | CONDITIONAL | enterprise, feature |
| 6 | 1.3 | Feasibility & Constraints | feasibility | ideation | CONDITIONAL | enterprise, feature, mvp |
| 7 | 1.4 | Scope Definition | scope-definition | ideation | ALWAYS | enterprise, feature, mvp |
| 8 | 1.5 | Team Formation | team-formation | ideation | CONDITIONAL | enterprise, feature |
| 9 | 1.6 | Rough Mockups | rough-mockups | ideation | CONDITIONAL | enterprise, feature, mvp |
| 10 | 1.7 | Approval & Handoff | approval-handoff | ideation | ALWAYS | enterprise, feature |
| 11 | 2.1 | Reverse Engineering | reverse-engineering | inception | CONDITIONAL | enterprise, feature, mvp, poc, bugfix, refactor, security-patch, classic, workshop, express |
| 12 | 2.2 | Practices Discovery | practices-discovery | inception | CONDITIONAL | enterprise, feature, mvp, infra, classic, workshop |
| 13 | 2.3 | Requirements Analysis | requirements-analysis | inception | ALWAYS | enterprise, feature, mvp, poc, bugfix, refactor, infra, security-patch, classic, workshop, express |
| 14 | 2.4 | User Stories | user-stories | inception | CONDITIONAL | enterprise, feature, mvp, classic, workshop |
| 15 | 2.5 | Refined Mockups | refined-mockups | inception | CONDITIONAL | enterprise, feature, mvp, classic, workshop |
| 16 | 2.6 | Domain Design | domain-design | inception | CONDITIONAL | enterprise, feature, mvp, classic, workshop |
| 17 | 2.7 | Units Generation | units-generation | inception | ALWAYS | enterprise, feature, mvp, classic, workshop |
| 18 | 2.8 | Contract Design | contract-design | inception | CONDITIONAL | enterprise, feature, mvp, classic, workshop |
| 19 | 2.9 | Delivery Planning | delivery-planning | inception | ALWAYS | enterprise, feature, mvp, classic, workshop |
| 20 | 3.1 | Functional Design | functional-design | construction | CONDITIONAL | enterprise, feature, mvp, refactor, classic, workshop |
| 21 | 3.2 | NFR Requirements | nfr-requirements | construction | CONDITIONAL | enterprise, feature, mvp, infra, security-patch, classic, workshop |
| 22 | 3.3 | NFR Design | nfr-design | construction | CONDITIONAL | enterprise, feature, mvp, infra, classic, workshop |
| 23 | 3.4 | Infrastructure Design | infrastructure-design | construction | CONDITIONAL | enterprise, feature, mvp, infra, classic, workshop |
| 24 | 3.5 | Code Generation | code-generation | construction | ALWAYS | enterprise, feature, mvp, poc, bugfix, refactor, security-patch, infra, classic, workshop, express |
| 25 | 3.6 | Build and Test | build-and-test | construction | ALWAYS | enterprise, feature, mvp, poc, bugfix, refactor, security-patch, infra, classic, workshop, express |
| 26 | 3.7 | CI Pipeline | ci-pipeline | construction | CONDITIONAL | enterprise, feature, mvp, infra, workshop |
| 27 | 4.1 | Deployment Pipeline | deployment-pipeline | operation | CONDITIONAL | enterprise, feature, infra, bugfix, refactor, security-patch, workshop, express |
| 28 | 4.2 | Environment Provisioning | environment-provisioning | operation | CONDITIONAL | enterprise, feature, infra, workshop |
| 29 | 4.3 | Deployment Execution | deployment-execution | operation | CONDITIONAL | enterprise, feature, infra, bugfix, refactor, security-patch, workshop, express |
| 30 | 4.4 | Observability Setup | observability-setup | operation | CONDITIONAL | enterprise, feature, infra, workshop, express |
| 31 | 4.5 | Incident Response | incident-response | operation | CONDITIONAL | enterprise, feature, workshop |
| 32 | 4.6 | Performance Validation | performance-validation | operation | CONDITIONAL | enterprise, feature, workshop |
| 33 | 4.7 | Feedback & Optimization | feedback-optimization | operation | CONDITIONAL | enterprise, feature, workshop |

Use the exact graph snapshot as a reference only. When the installed graph changes, regenerate the table from that graph, preserve the stage IDs/names/slugs/phases exactly, and document the reviewed distribution. Never add a native stage from a reference distribution.

## Fields and views

Inspect existing fields and views first. Reuse equivalent fields only after reading their returned IDs, types, and supported values. Keep the following logical fields:

| Logical field | Allowed use |
|---|---|
| Stage ID | Exact native ID, such as 2.3 |
| Phase | Exact native phase |
| Intent | Stable native intent ID |
| Status | Not Started, In Progress, Awaiting Review/Approval, Blocked, Done, Not Applicable |
| Start Date | Actual native stage start, if verified |
| Target Date | Approved plan date only |
| Actual Completion Date | Verified native completion date, only if supported |
| Evidence/Reference | Sanitized, owner-approved safe reference; blank when none is safe |
| Blocker | Optional short sanitized blocker; do not paste private or sensitive details |

Do not invent field or option IDs. Update only fields whose value changed. Unknown dates remain blank. If a required field or status option cannot be read, created, or set through the exposed official schema, record the limitation and leave the Project projection pending.

Configure three separate views when supported:

1. **Board** — board layout grouped by Status, with Phase and Intent slices/filters when supported.
2. **Table** — table layout showing Stage ID, Phase, Intent, Status, dates, and safe evidence/reference.
3. **Roadmap** — native roadmap/timeline layout using Start Date and Target Date, with Phase grouping when supported.

Read each view back and verify its actual layout and settings. A view name alone does not prove that its layout, grouping, visible fields, filter, or date axes are correct. If a method or option is unavailable, report that limitation without using another API or changing owner-managed settings.

## Synchronization contract

Native AI-DLC remains the source of truth. Sync a matching item through the official GitHub Projects MCP only after the corresponding native state/evidence is written and before reporting the outcome to the owner. Follow native gates and transitions; a manual Project edit never changes native scope, state, or approval.

| Native event | Project projection |
|---|---|
| Native stage start recorded | In Progress; set Start Date only from the recorded start event |
| Native stage awaits review or approval | Awaiting Review/Approval |
| Native stage is blocked and the blocker is recorded | Blocked; include only a short safe blocker |
| Native stage completion criteria and any required approval are satisfied and completion is recorded | Done; set Actual Completion Date only from the verified completion event |
| Approved plan omits a conditional stage | Not Applicable, with the approved reason; never Done |
| Stage is reopened or native state returns to active work | In Progress |
| Approved planning changes a target date | Update Target Date after the approved plan/state is recorded |
| No plan selected yet | Not Started; applicability not yet assessed |

After a native transition is recorded, update only the mapped item and changed fields, then read the item back. Confirm the returned item ID and values match the mapping. Do not claim a successful remote update without read-back evidence. If unchanged, make no external call.

At resume, reconcile native state against the mapped card IDs before writing. Preserve items and owner-managed fields that are outside the synchronization contract. Reconcile by the stable key and mapped item ID, never by title alone. Do not delete or archive items without separate approval.

## Failure handling and privacy

- If identity, destination, authorization, schema capability, or repository/intent mapping is ambiguous, do not write. Ask the owner only for the missing identity or authorization.
- For a denied, timed-out, or uncertain write, read back before any retry. Do not use tight retries. If the outcome remains uncertain, record the item ID, reason, and timestamp in pending synchronization state.
- Retry a pending update at the next authorized transition or session resume. Continue permitted native work after the initial Project identity is established. A persistent blocker is reported to the owner; do not invent a capability or open a new approval gate.
- If the Project MCP cannot do an operation, do not use another MCP, REST call, browser, CLI, issue, or repository write as a workaround without explicit owner authorization. Repository issues are never created for stage cards unless the owner explicitly authorizes that issue-based alternative.
- Publish only stage IDs, stable intent IDs, canonical stage names, sanitized summaries, and safe references. Never publish full Challenge text, internal paths, source code, credentials, secrets, customer/user records, or private evidence.
- Do not store credentials or confidential content in the local mapping. Do not commit live Project IDs or intent data into this reusable template.
- Synchronization is performed by the agent at authorized workflow transitions. No background synchronization is configured or guaranteed.

## Local schema inventory and current limitations

This template task inspected the available tool descriptions and argument schemas locally; it made no GitHub calls. At that inspection, the official Projects MCP exposed projects_list, projects_get, and projects_write. The list/get methods cover Projects, fields, items, views, and status updates. The write schema includes create_project, add/update/delete item operations, create/update/delete views, project-level status updates, and iteration-field creation. The separate official GitHub MCP also exposes get_me for authenticated identity. Runtime availability and permissions still have to be checked for each future project.

The inspected schema does not expose a visibility argument on create_project or a method to link a repository. It does not expose draft Project item creation, generic field creation, single-select option creation, explicit board group-by configuration, or Roadmap start/target date configuration. The item-add schema exposes issue/pull-request identifiers, so issue-based stage cards require explicit owner permission. View layouts include table, board, and roadmap; visible fields are create-only and unavailable for Roadmap. The schema has no explicit grouping or date-axis configuration, so a layout name alone does not prove those settings. Do not confuse project-level status updates or an issue’s planning status with a Project item’s Status field. The schema also cannot establish effective write permission without an authorized runtime check.

Therefore, under this inspected schema, the required private repo-linked Project and safe draft stage cards cannot be claimed as provisionable. At runtime, if these capabilities remain absent, report the exact blocker and do not create a public/unlinked Project, create issues, or bypass the official MCP. If the schema later changes, inspect the new methods and arguments again and verify each supported operation by read-back.

## Reuse

Copy this guide and the blank mapping template with the methodology folder into the project’s own shared knowledge and context locations. Keep one Project per actual repository and separate intent maps by native intent ID. Preserve the installed graph and this guide’s safety boundaries. On each project, inspect current MCP schemas and permissions rather than treating this template’s local schema snapshot as runtime proof.
