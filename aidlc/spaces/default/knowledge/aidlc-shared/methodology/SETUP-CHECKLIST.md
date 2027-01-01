# PRE · Readiness before the first intent

The maintainer gathers evidence and the project owner decides whether to authorize starting work. All six checks apply on first use. Reopen only items affected by a change in version, environment, scope or control. Use the [status convention](ROADMAP.md) when reading this checklist. Do not save progress here.

For the first project entry order and GitHub Projects runtime limits, use the [canonical Project integration guide](PROJECTS-INTEGRATION-GUIDE.md).

## PRE.1 · Define project boundaries

Start with the project's root [CHALLENGE.md](../../../../../../CHALLENGE.md). Check all four sections for missing answers, including unreplaced prompts. Use the [first-intent instructions](../../../../../../AGENTS.md#new-project-or-first-intent) to collect only owner-provided answers. Explicit uncertainty is a valid answer. Keep the final review for the complete brief.

1. The owner provides the idea, objective, owners, constraints and assumed dependencies. Separate facts from hypotheses.
2. Detect the actual Git root and inspect its GitHub remotes locally. Resolve the canonical owner/repository and the authorized owner without hardcoding the template remote. If the root or remote is missing or ambiguous, ask the owner to identify the correct repository; do not create a repository or change a remote.
3. Check the root, associated repositories, visibility, people with access and read, write and network boundaries. Distinguish an existing codebase (brownfield) from a new project (greenfield). Installed tools do not prove that a product exists.
4. Locate human inputs in the context map and mark private material. Proceed to PRE.2 with explicit boundaries. If ownership or access is unclear, suspend the affected work and request clarification.

## PRE.2 · Check tools

1. Check Git and the installed interface in the authorized root. For Codex in PowerShell, first check the available executables.

   ```powershell
   git rev-parse --show-toplevel
   git --version
   codex --version
   Get-Command aidlc
   ```

2. When available and permitted, run `aidlc --version`, `aidlc --help` and `aidlc doctor` separately. Keep the version, date, context, exit code and sanitized warnings in the readiness assessment. Compare the executable version with `.codex/tools/data/aidlc-manifest.json`, the minimum in `.codex/onboarding.md` and the installed adapter. The reference distribution requires Codex CLI 0.145.0 or later.
3. Distinguish machine installation and PATH from local configuration. If the command is missing after installation, fully close and reopen the tool. If the problem persists, send the maintainer the binary location and authorized PATH correction. Identify customizations before repairing discrepancies. Do not run internal source files as a substitute for diagnostics. Proceed to PRE.3 and record outstanding checks.

## PRE.3 · Check the native workflow

Inventory the project’s AWS AI-DLC skills, built-in Codex system skills, and other visible skills by name, origin, and scope. Compare the project directories with the active session’s skill list. Record which entries are actually available, unavailable, conflicting, or unverified. Do not invoke a stage to test discovery. Preserve all existing AI-DLC and system skills.

Carry procedural gaps into the [skill selection workflow](INTEGRATION-GUIDE.md#official-skill-policy). Defer catalog selection and any installation until a concrete task needs it. For preexisting additions, check their recorded origin and scope before relying on them. Flag discrepancies without modifying the installation.

Use the [MCP Engineering baseline](INTEGRATION-GUIDE.md#pre--discover-the-baseline) alongside these checks. Compare available local tools and visible MCP capabilities with initial needs. Note the environment, owner, permitted reads and writes, and unknowns in the local assessment. Discovery alone does not authorize connecting to a server. If baseline tools suffice, record **Not applicable** and the trigger for reconsideration, then continue PRE.

For the per-repository Projects projection, inspect the local official github_projects MCP method descriptions and argument schemas without querying a live Project. At runtime, recheck identity, exact repository, destination, and write permission after owner authorization. Tool visibility alone does not prove any of these.

1. Read `aidlc/active-space`, existing cursors and the [artifact map](ARTIFACT-MAP.md). In a configured Codex chat, `$aidlc --help`, `$aidlc --status`, `$aidlc --config` and `$aidlc intent` are skill queries. Distinguish these requests from terminal commands. Do not initialize work to check state.
2. Check instructions, memory layers, skills, hooks, permissions, sensors, auditing and exclusions. Compare the graph, matrix and scope files. The agent proposes coverage and the owner assesses research, review, construction and operation, including gaps.
3. When authorized, use native composition (`$aidlc compose` with the description) to propose adaptations. Reassess the scope profile if risk, dependencies or the objective change. Obtain plan approval before execution. If a necessary stage is missing, explain equivalent coverage or adjust the plan. Carry the proposed scope profile, omissions and decisions into PRE.4.

## PRE.4 · Assess H1–H7

1. The technical lead compares each [discipline](HARNESS-GUIDE.md) with the rules, effective configuration and actual results. Check least privilege, private data, secrets, authorization, attempts and escalation.
2. Separate demonstrated controls from future ones. If isolation is unproven, record the gap and restrict work to authorized activities. Do not test boundaries by accessing other people’s files. Refer permission conflicts to the owner. Pass the findings to PRE.5.

## PRE.5 · Organize sources

1. The curator checks the shortcut in `AGENTS.md`, relative links, authors, revisions, ID conventions and [discovery](BUSINESS-DISCOVERY.md) templates.
2. Resolve duplication by pointing to the current source. If two decisions conflict, ask the owner which is valid. Confirm the destination and privacy of evidence before PRE.6.

## PRE.6 · Demonstrate readiness

1. Replace the placeholders with actual paths. The catalog probe creates no file.

   ```powershell
   git status --short
   git diff --stat
   git diff --cached --stat
   git check-ignore -v -- 'aidlc/spaces/<espaço>/knowledge/documents/private/<original>' 'aidlc/spaces/<espaço>/knowledge/documentkb/probe'
   git ls-files --stage -- 'aidlc/spaces/<espaço>/knowledge/documents/private' 'aidlc/spaces/<espaço>/knowledge/documentkb'
   ```

2. Require a matching rule for each path and an index free of private entries. If exposure occurs, stop publication and refer remediation to the owner. Also review new files missing from the diff, UTF-8, links, managed blocks and unexpected changes. Classify warnings by impact and repeat affected tests.
3. Record a dated summary of facts, sources, gaps, owners and the next action in the shared space. Exit requires a compatible environment and permissions, demonstrated integrity and resolved blockers. Completing PRE provides no evidence of demand.

At the [Initialization entry checkpoint](ROADMAP.md#0--initialization), ask the owner to approve the complete challenge. Reuse an existing approval for the same challenge. Then, before native 0.1 Workspace Scaffold, verify or initialize the private Project for the exact repository and obtain one-time authorization for routine stage synchronization, as described in the [Project guide](PROJECTS-INTEGRATION-GUIDE.md). If private creation, repository linkage, identity, or permission cannot be verified, report the blocker and do not start native 0.1. Keep approval in the existing conversation and reference it in the native record when available.

## After technical definition

In Inception, confirm tools, contracts, risks, targets and the verification command. In Construction and Operation, require actual execution of builds, tests, security controls, continuous integration and delivery, and recovery as applicable. Do not assume results during PRE.
