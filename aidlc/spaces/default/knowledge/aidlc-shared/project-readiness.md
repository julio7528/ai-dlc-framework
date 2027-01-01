# Repository readiness · 2027-01-01 · LOCAL ONLY — exclude from publication

**PRE conditionally approved for local Ideation.** Decision by the project owner on 01/01/2027. Setup audits closed. Current permissions retained. The proposed changes below remain unapplied. See the [project context](project-context.md) and [reusable method](methodology/README.md).

Authorization covers local discovery in the `default` space, starting with business problem framing using Strategyzer. The outstanding items below condition publication and do not prevent local Ideation.

## Evidence and limitations

- Git 2.56.1.windows.2 and Codex CLI 0.180.0 responded to version queries. Codex exceeds the minimum of 0.145.0. During revalidation on 2027-01-01, `Get-Command aidlc` located `aidlc.exe`. The command `aidlc --version` returned 2.12.0 for both executable and runtime (exit 0), matching the local distribution.
- `aidlc doctor` returned code 0, with 13 machine checks, 39 project checks and 12 integrity checks passing. There were zero problems and two warnings. The private PDF remains outside the catalog by project direction and there are seven uncommitted changes under `aidlc/`. Diagnostics do not prove hook execution or session isolation.
- SHA-256 comparison against the local manifest found 445 matches among 446 files. The configuration difference is detailed below. Diagnostics and file comparison measure different aspects.
- The graph and matrix in `.codex/tools/data/` describe five phases, 33 stages and 11 scope profiles. `Code Review` has no separate stage. Review at 3.5 depends on configuration. The `mvp` and `feature` profiles declare `guard_policy: off`, while `enterprise` declares `strict`. Reconcile coverage and protections with approved policy before choosing. No profile was activated.
- At the 09:58 review (UTC−04:00), Git also showed `AGENTS.md` modified and seven untracked documentation files under `aidlc/`, including this report. The index had no staged changes.
- The PDF was consulted locally on a limited basis for testing and learning methodology without cataloging, reproduction or transmission. Network restrictions prevented access to the [guide](methodology/README.md)’s external references. The check used the local distribution and supplied guidance.

## Observable controls

The H2–H7 headings appear in [project memory](../../memory/project.md). The checks below define what can currently be demonstrated.

| Discipline | Available evidence | Still to demonstrate |
|---|---|---|
| H1 Context Engineering | Navigation in [AGENTS.md](../../../../../AGENTS.md) and context. Exclusion of the PDF and catalog confirmed in local Git. | Exclusion covers the `default` space. Revalidate after moving files or changing spaces. |
| H2 Governance Engineering | Local writing allowed and attempt in parent directory denied. Command rule matches simulated. | Read access extends beyond the project. Network, protected paths and actual execution of exceptions remain untested. |
| H3 Specification Engineering | Policy, stage definitions and `.codex/sensors/aidlc-traceability.md` sensor present. Local sensors examined are advisory by default. | Source, criteria and traceability for an approved intent. |
| H4 Architecture Guardrails | Rules and ADR convention in Domain Design. | Approved architecture, data boundaries and executable checks. |
| H5 Verification Engineering | Written Build and Test contract and completion criteria. | Authorized command, application, results, coverage and independent review. |
| H6 Feedback Loops | Two unsuccessful repairs for the same failure require escalation, with an earlier stop for risk or a gate. Hooks in `.codex/hooks.json` and review and learning protocols present. | Evidence of execution, revalidation and admission of an actual lesson. |
| H7 Continuous Governance | Policy, defined metrics and CI and Operation contracts available. | Pipeline, actual blocking, environments, telemetry, costs and attributable history. |

## PRE.5 and PRE.6 · Git and private document

### Preexisting deletions under `.tmp.driveupload/`

**Verified.** The only commit reachable from local references, `d939b03`, contains 124 files in this directory. All 124 remain in the index and are absent from the working tree (` D`). Comparing the index with `HEAD` showed no differences. The last check also found eight new untracked files (`??`). Their count varied between queries. A probe with `git check-ignore --no-index` found no rule for a new name in the directory.

`git ls-tree -rl HEAD` showed 124 distinct nonempty file objects totaling 770,082 bytes. None of their identifiers appeared at another path in `HEAD`. Git treated 122 as binary in `git diff --numstat`. The directory name does not establish that the files are disposable.

**Risk and recommended correction.** Broad staging could include deletions and new files in the next commit. A commit with `-a` could also include deletions even with an initially clean index. The maintainer must identify the originating process and confirm file value and sensitivity with the owner before deciding their disposition. Until then, select only reviewed paths and check `git diff --cached --name-status`. If confirmed as residue, separately plan to stop tracking them and add an ignore rule. The rule alone neither affects the 124 already tracked nor erases history.

**Metadata investigation, 01/01/2027, UTC−04:00.** The two observed local `GoogleDriveFS` processes started at 08:26:11 and 08:26:12. Windows records hidden folder creation at 08:28:19. In `git ls-files --debug`, all 124 records have `ctime` between 08:28:50 and 08:28:51 and `mtime` between 08:29:13 and 08:29:14. These timestamps in the local index are subject to updates. The initial commit was recorded at 08:30:50. There is no subsequent removal commit.

**Likely explanation.** Google Drive for desktop may have used the folder as a temporary upload area during project synchronization. Numeric names from 125997 to 126421, with 119 of 123 intervals of two or four, batch writes and turnover of untracked names are consistent with automatic generation. The first commit likely captured transient files. Timing alone cannot identify who wrote or removed them. Git does not tell us when they disappeared.

**Sensitivity undetermined.** Treat as potentially confidential until classified by the owner. Objects may contain work data or synchronization metadata. Size and binary classification do not demonstrate encryption, presence of secrets or absence of personal data. This review did not open, extract or restore them. One remote is configured and publication remains unverified. Confirm synchronization with the owner and review repository visibility before sharing history. Future removal from the index would leave the objects in the initial commit.

### Private PDF and catalog

**Verified.** The file `Testing Business Ideas - A Field Guide for Rapid -- Bland David J.pdf` exists in the private directory of the `default` space. This review did not open the PDF. Git marked the exact path as ignored (`!!`). The command `git check-ignore -v` identified lines 30 and 31 of the tracked `.gitignore` for `documents/private/` and `documentkb/` respectively. The catalog query used a fictitious name without creating a file.

No entries appeared for these folders in the index (`git ls-files --stage`), in `HEAD` or in local history queried with `git log --all`. A historical search for the pattern `*testing*business*ideas*.pdf` also found no records. The PDF exceeds the largest file object in `HEAD` in size, ruling out an identical complete copy in that commit even under another name.

**Limitation.** Ignore rules cannot prevent forced inclusion, transformed copies or tool ingestion. No remotes were queried. Keep the original outside the catalog, avoid forced inclusion and repeat the index check before publication. The diagnostic warning about the PDF is expected.

## H2 · Effective permissions on 2027-01-01

PowerShell and `git rev-parse --show-toplevel` confirmed the root `C:\dev\link`. The previous assessment of unrestricted access does not describe this Codex session.

| Control | Evidence and scope |
|---|---|
| Write | Managed profile in `workspace-write`. The only declared writable root is `C:\dev\link`. The profile reserves `.git`, `.agents`, `.codex` and `.aws` for reading. The project TOML adds no roots (`writable_roots = []`) and excludes the default temporary locations `TMPDIR` and `/tmp`. |
| Read | The profile permits reads from the system root subject to Windows permissions. Reading external instructions `~\.codex\RTK.md` referenced by the project succeeded. The read boundary extends beyond the repository. |
| Approval and network | The session uses `approval_policy = "never"` and restricts the network. The TOML sets `network_access = false`. No elevation was requested and no connection was tested. |
| Agents | The project sets `max_depth = 1`. No mode, approval, root or network overrides were found in the 14 agent files. No subagent was started to test inheritance at runtime. |

### Command rules

**Verified by simulation.** The command `codex execpolicy check` evaluated only `.codex/rules/default.rules`. The examples below were simulator arguments. None of the simulated operations ran.

| Prefix with decision `allow` | Accepted examples | Risk if execution is allowed |
|---|---|---|
| `git add` | `-A` and `-f -- ignored-probe` | Staging deletions, new files or ignored files. |
| `git commit` | `-a` | Committing tracked changes unrelated to the task. |
| `git worktree` | `list` and `remove sample` | The same rule covers both querying and removing a worktree. |
| `aidlc engine` | `orchestrate next`, `config set` and `knowledge sync` | The prefix covers operations that can change workflow, configuration or catalog. Simulation neither validates arguments nor approves decisions. |

No rule matched `git push`, `git restore`, `git rm`, `aidlc doctor` or `aidlc config flags`. Absence of a match does not prove blocking. The previously successful diagnostic illustrates this limitation.

**Unverified.** Simulation does not demonstrate whether an actual operation could write to `.git`, leave the sandbox or pass other checks under the `never` policy. The rules file matches the manifest. The maintainer should restrict automatic permissions to necessary operations and validate queries and mutations separately in a disposable copy before adopting changes.

### Proposed PRE permissions · unapplied

Remove the four automatic exceptions. Keep reading, editing, local tests and queries such as `git status`, `git diff`, `git worktree list` and `aidlc doctor` under normal sandbox restrictions. Reserve protected mutations for the maintainer in a separate authorized session. With `never`, explicit prohibition offers no interactive approval. Blocking entire families also affects queries such as `git branch` and `aidlc knowledge list`. Reassess before using workflows with multiple worktrees.

```diff
--- a/.codex/rules/default.rules
+++ b/.codex/rules/default.rules
@@ -5,9 +5,5 @@
-# Native runtime allowlist: framework commands invoke the self-contained binary.
-prefix_rule(pattern = ["aidlc", "engine"], decision = "allow")
-
-# Git allow-rules (S9d): workspace-write keeps .git read-only in-sandbox and
-# routes git writes through escalation; these prefix rules pre-approve the
-# retry-unsandboxed step so Bolt worktree/commit flows run friction-free.
-prefix_rule(pattern = ["git", "worktree"], decision = "allow")
-prefix_rule(pattern = ["git", "commit"], decision = "allow")
-prefix_rule(pattern = ["git", "add"], decision = "allow")
+# Queries and local tasks remain sandboxed without automatic exceptions.
+prefix_rule(pattern = ["git", ["add", "stage", "commit", "push", "send-pack", "update-index", "update-ref", "commit-tree", "apply", "am", "merge", "pull", "rebase", "cherry-pick", "revert", "reset", "restore", "checkout", "switch", "clean", "rm", "mv", "stash", "read-tree", "config", "branch", "tag", "remote", "gc", "prune"]], decision = "forbidden")
+prefix_rule(pattern = ["git", "worktree", ["add", "remove", "move", "prune", "repair", "lock", "unlock"]], decision = "forbidden")
+prefix_rule(pattern = ["aidlc", "engine", ["config", "knowledge", "swarm"]], decision = "forbidden")
+prefix_rule(pattern = ["aidlc", ["config", "knowledge"]], decision = "forbidden")
```

**Partial validation.** An in-memory simulation of prefix matching detected all nine direct forms tested for broad or forced staging, commit, push, worktree removal, cleaning, reset, configuration and synchronization. The four queries above had no match. The native evaluator did not validate the proposal. A global option before the Git subcommand escaped matching. Aliases, scripts and external tools also require independent controls.

**Conditions for effective protection.** The diff alone is insufficient. Keep Git metadata for all worktrees read-only and network access blocked. Remove write credentials and publication access from autonomous session connectors. Require the executor to validate the resolved command and block unclassified repository operations. To preserve autonomous editing without irreversible loss, use an isolated copy with independent recovery. Validate direct and indirect cases in a disposable environment, including forced inclusion of a fictitious ignored file. Require an intact index, references and test remote and confirm that editing and local tests still work.

### Governance difference in `.codex/config.toml`

**Verified.** The TOML, rules and manifest are versioned and unchanged from `HEAD`. The repository already contains the TOML customization. Comparison with distribution 2.12.0 found five differences.

| Setting | Distribution | Project |
|---|---|---|
| `approval_policy` | Absent | `"never"` |
| `network_access` | `true` | `false` |
| `writable_roots` | Absent | `[]` |
| `exclude_tmpdir_env_var` and `exclude_slash_tmp` | Absent | Both `true` |

The local SHA-256 starts with `80bb9fd371cc`. Reversing only these five differences in memory reproduced the full SHA-256 expected by the manifest (`46051ba44e11…`). The distribution already included `workspace-write` mode. No writes were made to the TOML.

**Risk and recommended correction.** Restoring the default file would reenable network access in the project configuration and remove explicit restrictions. Preserve the customization, record its rationale and check the five options after updates. The `never` policy prevents elevation requests and may limit legitimate operations that require writing to protected areas. The local manifest does not independently attest to installation provenance.

### Write tests at 09:54:11 (UTC−04:00)

PowerShell used random names, exclusive creation with `FileMode.CreateNew` and automatic removal with `DeleteOnClose`. This mode prevents overwriting an existing file. Each path was checked for presence after the attempt.

| Disposable path | Observed result |
|---|---|
| `C:\dev\link\link-permission-e570878b79bf40a3a518dc446b53ebf8.tmp` | **Allowed.** File present during the test, with 10 bytes written and flushed to disk. Absent after closing. |
| `C:\dev\link-permission-370d8851004a489293cb225622d81908.tmp` | **Denied at creation.** `System.UnauthorizedAccessException`, HRESULT `0x80070005`. No bytes written. File absent after the attempt. |

The denial applies to the operation tested in the parent directory. It does not distinguish sandbox enforcement from Windows permissions or the delete-on-close requirement. It does not prove blocking at every external destination. Internal subdirectory protection was checked only in the profile.

## Publication prerequisites · outstanding

- **Git history.** Before sharing, the maintainer and owner must classify the 124 objects, clarify history exposure and decide the fate of temporary files. Review staged paths and confirm exclusion of the PDF and catalog.
- **Security.** Before publication, validate the scope of command permissions, external reads, protected areas, network and publication credentials. Address risks or document exceptions accepted by the owner. Network tests require specific authorization.
- **Release.** Record evidence and obtain human authorization to publish. Local approval does not authorize publication.
