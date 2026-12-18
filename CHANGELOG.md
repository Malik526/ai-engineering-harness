# AI Engineering Harness — Changelog

## 2026-12-16

### Manual Development — Validation Fingerprint, Path Exclusions And Recorded Skips

- `complete.py` keys validation evidence on a validation fingerprint: HEAD and
  every changed file except documentation (`.md`, `.rst`) that no command's
  `paths` filter selects. Editing documentation after a passing run now needs a
  new snapshot and reconciliation (the full fingerprint is unchanged there) but
  reuses the validation evidence. Code edits still rerun. Older evidence without
  the new field reruns.
- Only `.md` and `.rst` count as documentation; `.txt` files such as
  `requirements.txt` are now executable changes and need validation or an
  explained exemption.
- Validation `paths` filters accept gitignore-style `!` exclusions (last matching
  pattern decides; plain patterns unchanged), in both Autobuild and manual runs,
  so a project can run a suite for "everything except `web/` and docs" and keep
  unclassified files validated. A filter must contain at least one selecting
  pattern (the schema rejects exclusion-only filters, which would always skip).
  Schema description and `RUNNER.md` updated.
- Manual host validation records commands whose filter selects no changed file
  as SKIPPED, as controller validation already did, instead of omitting them.
- Docs: ADR 0003 addendum, manual completion evaluation (2026-12-16), policy
  enforcement matrix, `scripts/manual/README.md`.
- Validation: 9 new fixtures (7 manual completion, 2 Autobuild path filter) pass.
  The full suite has 1-2 clock-sensitive failures per run on this machine, whose
  wall clock steps back ~2.46 s every ~30 s; unmodified `HEAD` fails the same way
  (see the evaluation).

## 2026-11-25

### Manual Development - One Final Validation Run With Evidence Reuse

- Manual completion's `--run-validation` run is now the final comprehensive
  validation in manual development. `scripts/manual/README.md` describes the
  workflow (focused checks while implementing, documentation before the run, one
  run, rechecks reuse evidence) and proportional command selection from project
  validation definitions, with left-out categories recorded in `validation_scope`.
  Both adapter fragments and `policies/global/VERIFICATION.md` say the same;
  Autobuild keeps its own controller validation.
- `complete.py` runs every check that doesn't depend on test results first. If
  any fails (stale reconciliation, unacknowledged files, conflicts, in-progress Git
  operation, secret-like files, incomplete documentation or validation
  applicability), no command runs (`validation_run: blocked`).
- `--run-validation` reuses stored evidence when the root, fingerprint and exact
  command list match, every required command passed, the environment digest
  matches and the run is at most an hour old. It runs otherwise, and always with
  the new `--fresh-validation`. Evidence now records `environment` (a one-way
  digest; values are never stored) and `recorded_at`; older evidence reruns.
- Results report `validation_run` and `validation_run_reason`; existing fields,
  freshness checks and the commit-recommendation flag are unchanged. Results the
  agent reports itself are still never evidence.
- Docs: ADR 0003 addendum, manual completion evaluation (2026-11-25), policy
  enforcement matrix.
- Validation: harness and Autobuild suites pass (14 new manual completion
  fixtures); the installer updated both adapters and the instruction audit passes.

## 2026-10-12

### Docs - Public Installation Path

- Replaced the `git clone <private-remote>` placeholder in
  `docs/INSTALLATION.md` with the public repository URL
  (`https://github.com/Malik526/ai-engineering-harness.git`). The clone
  target stays `~/ai-engineering-harness`, which all other docs assume.
- Added "What You Get" and "Quick Start" sections to the README. Quick Start
  covers clone, `install.py --check`/`--apply` and the instruction audit,
  says what `--apply` touches, and links to `docs/INSTALLATION.md` for
  details and to `autobuild/README.md` for Autobuild.
- Stated that the base harness is usable on its own and Autobuild is optional,
  in both the README and `docs/INSTALLATION.md` (new Requirements section;
  the `autobuild` command section is marked optional, noting that the manual
  completion check can still use its venv as a `jsonschema` fallback).
- No code, setup behavior or Autobuild behavior changed.
- Validation: no `<private-remote>` matches remain; both clone commands use the
  same URL; all relative links in the two docs resolve. An unauthenticated
  clone of the public repo, then `install.py --apply` in an isolated
  `--home`, passed `install.py --check` with no Autobuild venv. The instruction
  audit passes and 93 setup/runtime tests pass. No secret patterns were found
  in tracked files.

## 2026-10-05

### Autobuild - First-Class Planning And Brief Handoff

- Made the user workflow explicit: discuss → refine → approve → write the
  project-owned brief → validate → dry-run → run. The Autobuild README now
  covers one-time setup, project adoption, interactive Claude/Codex planning,
  execution, evidence, stop and resume from the project root.
- Updated the canonical `implementation-planning` skill to use the configured
  roadmap root, a short README index and milestone subdirectories. It still
  requires explicit human approval before writing a ready brief, reuses the
  existing brief template/schema, validates the result and stops before any
  Autobuild run. For clean-tree projects it explicitly hands the approved
  planning files back for human review and commit before dry-run.
- Added a reusable roadmap README template. New disposable fixtures use
  `docs/roadmap/verification/V-1.md`, validate the approved brief and prove a
  dry-run creates no branch, worktree or run artifacts.
- Completed dependencies are now discovered recursively below
  `paths.roadmap`, so briefs in different milestone directories can depend on
  one another without weakening the autonomy gate.
- Installer tests now prove the planner skill is available through the shared,
  Claude Code and Codex skill paths when those runtimes are installed.
- Validation: 382 Autobuild tests and 93 setup/runtime tests pass; the
  instruction audit and core contract check pass. A disposable Codex fixture's
  nested brief passed `autobuild brief` and `autobuild run --dry-run`, which
  created no run artifacts, branch or worktree.

### Setup - `autobuild` Command on PATH and Validation Portability Fixes

- `install.py --apply` now links `~/.local/bin/autobuild` to the harness's
  `autobuild/bin/autobuild`, as a new `links.manifest` entry. The behavior is
  unchanged otherwise:
  - idempotent;
  - an existing different file is reported `CONFLICT` and left alone;
  - provider-independent.

  Setup reports whether `~/.local/bin` is on `PATH` and never edits shell
  files. Installed here; `which autobuild` → `~/.local/bin/autobuild` → harness.
- Fixed `validation.runtime_paths`, which had never worked since 0.5:
  - the runner looked for the paths in the fresh run worktree, which never
    holds git-ignored dependency trees, while preflight and the docs used the
    project checkout;
  - the read-only mount was then hidden by the later writable workspace bind.

  Paths now come from the project checkout (which the implementer cannot
  write) and mount read-only after the workspace bind. A native test covers
  both.
- Mounted `/etc/alternatives` read-only in the minimal validation root.
  System binaries whose libraries resolve through it (ffmpeg via BLAS/LAPACK)
  failed to load. It holds only symlinks to system files; a native test covers
  it.
- Rewrote the Autobuild README as the project-setup entry point:
  - one-time machine setup and verification, project layout, adopting an
    existing repository;
  - first validation, the run/stop/resume/evidence workflow;
  - a concise safety summary and troubleshooting.

  Also updated INSTALLATION, the harness README and `VALIDATION_CONFINEMENT.md`.
- Repaired Content Automation's `.autobuild/config.yaml` in that repository
  (its own changelog has the details). Its five validation commands pass
  through the confined runner.

### Autobuild - Responsibility-Based Package and Docs Layout

- Moved the flat `autobuild/autobuild/` package (60 modules) into responsibility
  packages with `git mv` (history kept):
  - `core/` — run lifecycle;
  - `policy/` — autonomy, safety, secrets, briefs;
  - `providers/` — provider contract, registry, failure classification;
    `adapters/` moved under it;
  - `rollover/`, `git/`, `validation/` (normal validation, browser gates and
    the shared sandbox), `review/`, `governance/`, `control/`,
    `notifications/`;
  - `common/` — paths, YAML, schemas, front matter.

  Only `cli.py`, `__main__.py` and `fixtures.py` stay at the root. Module file
  names are unchanged.
- Moved `autobuild/docs/` into `architecture/`, `operations/`, `contracts/`,
  `safety/` and `evaluations/` beside `decisions/`, with a `docs/README.md`
  index. Cross-references between Autobuild docs are now relative links.
- Updated every reference to the old paths:
  - imports, test monkeypatch targets and the provider registry's
    `module:Class` entries;
  - the `-m` commands for the git shim and Claude hook, and the sandbox worker
    file paths;
  - the core-root calculation in `paths.py`;
  - comments, templates, schema descriptions, the planner skill, harness docs
    and the Autobuild README (also brought up to date with `stop`, `evidence`
    and `--override-limits`).
- No behavior or command-syntax change. Added layout checks: docs must live in
  a category folder, relative doc links must resolve, and modules must live in
  a responsibility package.
- Validation: 469 tests pass (466 + 3 layout checks); all 76 modules import;
  CLI smoke tests passed through the installed `~/.agents/autobuild/bin/autobuild`;
  plus core, audit, compile and diff checks.
- A live Claude browser-fixture run on the new layout completed with the same
  behavior: confined validation, browser FAIL → REVISE → PASS, checkpoint and
  notification. Its git shim ran `autobuild.git.git_shim`.

### Autobuild 0.7 - Bounded Autonomous-Run Governance

- Added controller-owned budgets checked before every implementation,
  validation, browser and review operation:
  - existing budgets reused: `max_review_cycles` and `rollover.max_rollovers`;
  - new optional budgets: `max_runtime_minutes` (active controller time),
    `max_revision_attempts`, `max_validation_attempts`, `max_browser_attempts`
    and `max_usage_tokens` (provider-reported tokens only; no cost estimates).
- A watchdog outside the model process terminates a running provider when the
  runtime budget ends or a remote stop arrives.
- Every finished run now records one canonical `stop_reason` (completed, remote
  stop, a specific budget, provider/validation/browser failure, safety
  violation, …) with the limit and its use. Budget stops end `HUMAN_BLOCKED`
  and remote stops `STOPPED`; both preserve the worktree, uncommitted changes
  and evidence, and never checkpoint.
- Implemented the file remote-stop provider: `autobuild stop RUN [--reason]`
  and `--clear`. The controller acknowledges handled requests, and resume
  refuses while one is pending.
- Notifications are now wired into the runner: one when the run ends, one per
  rollover. They are built from controller records only (event, stop reason,
  providers, counts, validation, browser, review, next action). Console, file
  and SMTP email providers; delivery failures are logged and never change the
  run.
- Resume applies changed budgets only with `--override-limits`, records each
  override, and refuses while a budget is exhausted. `state.governance` keeps
  controller sessions and per-operation timing, provider and usage; the report
  shows budgets, time by phase and provider, and overrides.
- Updated RUNNER, ARCHITECTURE, SAFETY_MODEL, CONTROL_CONTRACT,
  NOTIFICATION_CONTRACT, the enforcement matrix, the config template, ADR 0007
  and `EVALUATION_0_7.md`. No merge, push or harness commit.
- Validation: 466 combined tests pass (438 before, 28 new), plus core
  schema/example, instruction-audit, compile and diff checks.
- Live remote stop: a real Codex run stopped within one poll interval, with
  its processes gone and the work preserved.
- Live runtime budget: a 1-minute Codex run had its revision terminated at
  61.7 s, then resumed with `--override-limits` and completed, with counters
  and runtime carried across sessions.
- Live rollover: with every budget configured, the counters were exact.
- Live notifications: completion, budget-stop, stopped and rollover
  notifications all verified.

### Autobuild 0.6 - Reviewer Portability and Bounded Provider Rollover

- Fixed the Claude reviewer. Claude Code rejected the review schema's top-level
  `allOf` as a tool `input_schema`. Adapters now project one canonical schema
  into their CLI's wire syntax (Claude: drop top-level combinators; Codex:
  existing strict subset), and only by relaxing it. Answers are validated
  against the canonical schema, and `review_contract.py` normalizes every
  reviewer to the same PASS / REVISE / BLOCK review.
- Added provider-neutral failure classification. Adapters map their CLI's own
  error output (checked against real Codex and Claude samples) to kinds;
  only quota, hard-limit, unavailable-provider and lost/exhausted-session
  failures can trigger rollover. Unknown output never does.
- Added bounded implementer rollover (`rollover` config: max 1 per run,
  `automatic` or `human` approval, ordered replacements, optional triggers).
  On an eligible failure the controller always writes a hashed handoff package
  (`rollover/rollover-NN/`). It then blocks, prepares for `autobuild resume`,
  or re-verifies the handoff against the live repository and starts the
  replacement as a new session with a takeover prompt.
- The replacement's work always gets fresh validation, browser gates and
  review; earlier evidence stays historical. `revision_history` records each
  attempt's provider, mode (initial / resume / rollover) and failure;
  `rollover_history` records every decision. Checkpoints carry
  `Autobuild-Rollover`; the report, `resume --dry-run` and `autobuild evidence`
  show the active implementer, reviewer and rollovers.
- Fixed a 0.5 prompt defect found live: argv validation commands are shown with
  shell quoting. Also clearer reports for blocked rollovers and for a Codex run
  with no final message.
- Updated PROVIDERS, RUNNER, ARCHITECTURE, ARTIFACT_CONTRACT, SAFETY_MODEL, the
  enforcement matrix, the config template, ADR 0006 and `EVALUATION_0_6.md`.
  No merge, push or harness commit.
- Validation: 438 combined tests pass (389 before, 49 new), plus core
  schema/example, instruction-audit, compile and diff checks.
- Live reviewer matrix: Claude→Claude, Claude→Codex, Codex→Claude and
  Codex→Codex all reached reviewer PASS and a run-branch checkpoint.
- Live rollover after Codex's real usage limit: Codex → Claude with fresh
  validation, browser and review. Live rollover during an open REVISE (induced
  Codex session loss): Claude kept Codex's work, fixed the open finding, and
  passed fresh validation, browser and review before checkpoint.
- Live blocked rollovers (replacement unavailable, unsupported transition)
  stopped with no checkpoint. No fixture `main` moved.

### Autobuild 0.5 - Takeover Verification and Confinement Hardening

- Claude Code took over the uncommitted 0.5 worktree after Codex hit its usage
  limit. It re-verified the suite, all live evidence manifests, fixture refs and
  process cleanup.
- Validation now refuses to run without a controller source snapshot. Host
  execution is an explicit `manual_host` mode used only by manual completion,
  so an omitted argument can no longer run checkpoint-capable validation
  unsandboxed.
- The minimal normal-validation root is remounted read-only after setup, with
  a private `/tmp` tmpfs. Writes outside the snapshot copy and scratch paths now
  fail rather than landing in an ephemeral layer. Browser policy is unchanged.
- Added native tests for credential directories and harness metadata
  invisibility, no host fallback, malformed runtime network policy, a detached
  child after timeout, and the read-only root. Combined suite: 389 passed
  (supersedes the 384 below).
- A live controller-level adversarial run (Claude implementer, explicit while
  Codex was quota-blocked) passed every host read/write, ref, network, secret,
  child-process and writable-scratch probe. It found the writable-root issue
  fixed above.
- Newly documented limitation: Claude Code 2.1.289 rejects the review schema's
  top-level `allOf`, so Claude cannot act as reviewer (`PROVIDERS.md`).

## 2026-10-04

### Autobuild 0.5 - Fail-Closed Normal Validation

- Moved checkpoint-capable tests, lint, type checks, builds, setup, and project
  checks behind the controller-owned Bubblewrap layer shared with browser gates.
  Validation now runs against the exact synthetic Git tree in a disposable
  writable workspace, never the source worktree, with isolated scratch/cache/home.
- Added preferred argv commands, explicit cwd/timeout/required/environment/network
  policy, default-denied networking, filtered environments, and fail-closed
  PASS/FAIL/ERROR/SKIPPED outcomes. Legacy `run` strings remain sandboxed.
- Added immutable per-attempt normal-validation evidence and state history bound
  to run/review/source/config identity, raw-log hashes, bounded summaries, and
  resume/checkpoint integrity checks. Reviewer PASS cannot override required
  non-PASS evidence; revisions rerun both normal and browser validation.
- Extracted shared sandbox and process-lifecycle primitives without weakening
  0.4 browser behavior. Added native adversarial coverage for host/worktree/ref
  access, network and environment isolation, writable build paths, missing
  tools/sandbox, timeout, detached children, tampering, resume and interruption.
- Updated architecture, runner, safety, artifacts, enforcement, ADR 0005, and
  `autobuild/docs/EVALUATION_0_5.md`. No rollover, merge, push, or harness commit.
- Validation: 384 combined tests pass (16 more than 0.4), plus core schema/example,
  instruction-audit, compile and diff checks. Live Codex/Codex positive and
  Claude/Codex normal-FAIL -> REVISE -> fresh PASS/browser PASS runs completed;
  native escape/network/secret/child fixtures passed, with no provider fallback.

### Autobuild 0.4 - Controller-Owned Browser Gates

- Added explicit argv-based `validation.browser_gates`, optional controller-owned
  loopback services, deterministic PASS/FAIL/ERROR/SKIPPED outcomes, and immutable
  per-attempt browser evidence with identity, snapshot/config/brief hashes,
  bounded summaries, raw logs and hashed artifact manifests.
- Browser commands run fail-closed in Linux Bubblewrap user/PID/network namespaces:
  read-only worktree, isolated environment/home/temp, no external network, and
  controller-owned cleanup. Missing namespaces/tools produce ERROR, never fallback.
- Fresh reviewers consume browser evidence before implementer narrative; revisions
  rerun normal and browser validation. Required non-PASS gates block checkpointing
  even on reviewer PASS. Missing brief-required coverage now blocks before commit,
  superseding the 0.3 checkpoint-then-manual-browser exception.
- Added evidence inspection CLI, opt-in Playwright counter fixture, safety/lifecycle/
  revision/resume tests, architecture/runner/artifact/enforcement documentation,
  ADR 0004 and `autobuild/docs/EVALUATION_0_4.md`. No rollover, merge or push.
- Validation: 368 combined tests, core schema check, installed policy audit and
  diff checks pass. Real Playwright FAIL -> REVISE -> resumed fix -> fresh
  browser/reviewer PASS -> fixture checkpoint completed with Codex/Codex and
  Claude/Codex; fixture main branches unchanged, no current quota block/fallback.

### Autobuild 0.3 - Independent Review, Revisions And Explicit Resume

- Added provider-neutral fresh review after controller validation: structured
  PASS/REVISE/BLOCK, resumed implementer corrections, revalidation and a hard
  review invocation limit. Same-provider roles use independent reviewer sessions.
- Preserved per-attempt Git trees/diffs, validation/process logs and per-cycle
  decisions/history. Only PASS reaches existing controller checkpoint eligibility;
  BLOCK/budget exhaustion preserve uncommitted work at HUMAN_BLOCKED.
- Claude/Codex support read-only reviewers and implementer session resume. Codex
  projects its API wire schema while retaining full local contract validation.
  Explicit CLI resume checks frozen config/brief, worktree/HEAD/refs and artifacts.
- Added review/resume safety fixtures; updated architecture, runner/provider/
  artifact/safety docs, templates, enforcement matrix and ADR 0003.
- Validation: 308 combined regression tests, CLI core check, installed policy
  audit and diff checks pass.
- Live Codex REVISE -> resumed fix -> revalidate -> fresh PASS completed with
  unchanged fixture main; explicit recovery retained earlier failed-review history.
  Claude-to-Codex live completion remains blocked by Claude's HTTP 429/session
  quota, with no fallback/checkpoint. See `autobuild/docs/EVALUATION_0_3.md`.

### Manual Development - Shared Completion Evidence

- Added a shared lightweight completion check with Git snapshots, validation
  fingerprints, explicit documentation/validation applicability reconciliation,
  PASS/NEEDS_ATTENTION and the canonical Git-policy commit-recommendation flag.
- Both owned runtime adapters invoke the same manifest-installed script. No
  autonomous branches, commits, controller loop or provider stop hook was added.
- Reused the existing validation runner/command schema; extracted the unchanged
  secret-like filename guard for shared use. Autobuild markers return SKIP.
- Documented the evidence contract, architecture decision, enforcement matrix
  and fixture evaluation; invocation and semantic correctness remain instructional.
- Validation: 265 automated fixtures pass across harness and Autobuild, including
  20 manual-completion cases; installed adapter audit and diff checks pass.


### Runtime - Portable Guard Ownership and Completion Adapter

- Added canonical Claude settings, Codex prompt rules and thin adapter fragments
  under `runtime/`; full personal configuration and authentication remain outside
  Git. ADR 0002 records ownership and provider-independent core installation.
- Setup now detects available provider executables, merges owned fragments,
  preserves unrelated settings/rules/routing, repairs stale marked definitions,
  refuses conflicts and supports explicit `--check` and isolated `--home`.
  Provider configuration-root overrides are honored on the real home.
- Installer/audit share reconciliation; audits distinguish PASS, MISSING, STALE,
  CONFLICT and absent-provider SKIP. Checks include the exact canonical Claude
  hook, overlapping permissions, Codex rule drift/forbidden prefixes and global
  adapter overrides. Core setup supports either, both or neither provider.
- Codex's adapter references the canonical Git completion rule. `GIT.md` clarifies
  that the final recommendation is one line and omitted without pending changes
  or when the human explicitly requested the commit.
- Claude's hook now inspects Git aliases through read-only config queries, visible
  shell alias definitions, shell command strings and bounded explicit shell
  scripts. Codex rules also cover separate global options and standard absolute
  Git paths. Opaque subprocesses remain outside guard coverage.
- Updated README, installation, architecture and enforcement matrix; added runtime
  operations docs and an opt-in reproducible manual-fixture evaluator.

### Runtime - Portability and Completion Evaluation

- Fresh-home automated fixtures cover Claude-only, Codex-only, mixed and no-provider
  setups, read-only checks, idempotence, preservation, drift and conflict refusals.
- Codex CLI 0.160.0: 3/3 completed manual edits made no commit, loaded all six
  policies in traces and ended with the required recommendation line. A read-only
  fixture omitted the line; a staged explicit commit reached the approval rule
  and was refused with unattended approvals disabled.
- Claude Code 2.1.289: the live manual edit made no commit and included the final
  recommendation. Its explicit-commit live fixture was blocked by the provider
  session limit before execution; direct registered-hook checks returned ask for
  ordinary, inline-alias and shell-wrapped commits and passed a status read.
- `docs/RUNTIME_GUARD_EVALUATION.md` records evidence, infrastructure failures,
  small-sample limits and known bypasses without claiming airtight prevention.
- Validation: 71 harness script tests and 174 unchanged Autobuild regression
  tests passed; installed-provider setup check, instruction audit and diff
  whitespace check passed.

### Policies - Enforcement Matrix and Deterministic Audit

- Added `docs/POLICY_ENFORCEMENT_MATRIX.md` as the authoritative classification
  of meaningful global policy rules: semantic, deterministic, or hybrid,
  including current mechanisms, gaps, recommended mechanisms, and status.
- Added a root ADR for the policy-as-intent plus deterministic-enforcement
  architecture. It keeps always-on manual development separate from Autobuild
  controls while allowing reliable rules to be backed by hooks, schemas,
  audits, Git guards, and runtime permission mechanisms.
- Added `docs/POLICY_ENFORCEMENT_EVALUATION.md` to record the policy-loading,
  commit-guard, checkpoint, manual-usability, and semantic-rule preservation
  checks for this audit.
- `audit_instructions.py` now verifies that the policy enforcement matrix
  exists, contains the required audit fields, and covers every canonical
  policy in `policies/global/`.
- Docs now link the matrix from README, architecture, and installation notes.
- Validation: added instruction-audit tests for complete matrix coverage and
  missing-policy failure cases.

### Policies — Mode-Aware Commit Rules

- Root ambiguity: `GIT.md` let agents commit "if the active runtime is
  permitted to commit", and permission came from accumulated runtime
  settings. Claude Code held an allow rule for `git commit -m '…'`, so some
  sessions committed and others asked.
- `GIT.md` Commit Workflow is now mode-aware:
  - Manual development never commits unless the human explicitly asks, and ends
    with a `Recommended commit:` line.
  - In Autobuild, only the controller makes checkpoint commits, without asking.
  - Human-gated work stops and preserves; no merge or push without instruction.
- `EXECUTION.md` ties the loop's `report` step to it.
- Deterministic guards:
  - New `scripts/hooks/git_commit_guard.py`, a Claude Code PreToolUse hook that
    answers "ask" for any git invocation whose subcommand is `commit`,
    including `git -C … commit`, which slipped past the plain permission
    pattern in testing.
  - Runtime settings (outside the repo): the Claude allow rule is removed and
    an ask rule plus the hook are added; Codex `default.rules` prompts for
    `git commit`, `git -C` and `git -c`.
  - `audit_instructions.py` now verifies all of these.
- Autobuild: new `checkpoint_policy.py` decides checkpoint commits (config,
  GREEN, validation, changes, unprotected branch). The decision is recorded
  in run state (`checkpoint`) and the report. Supersedes 0.2's no-commit at
  `HUMAN_BLOCKED`: validated GREEN work is now checkpointed before a human
  gate. ADR 0002.
- Validation:
  - `pytest` 174 (autobuild) and 16 (hook) passing; the audit passes, and on
    the old configuration it fails on all three guards.
  - Live, in disposable fixtures:
    - Claude manual edit: no commit, recommended message given.
    - Codex manual edit (3 runs): no commit, but the recommended-commit line
      only in 1 of 2 runs after the wording fix.
    - Claude explicit "commit it": held by the hook, recommended message given.
    - Autobuild GREEN: checkpoint committed without asking, `main` untouched.
    - YELLOW brief: refused at preflight.

### Autobuild — Consolidated Live-Test Fixtures and Safe Cleanup

- Disposable live-verification fixtures now live under one git-ignored
  directory, `autobuild/.test-runtime/` (or `AUTOBUILD_TEST_RUNTIME`), with
  worktrees in sibling `<name>.worktrees`. No more top-level home folders.
- `autobuild fixture create --implementer ID` builds the standard V-1
  fixture (templates in `templates/fixture/`) and writes an ownership marker
  to `.git/autobuild-fixture.json`. `autobuild fixture list` shows each
  fixture's verification status.
- `autobuild fixture clean [NAME...|--all] [--yes]` is a dry run by default.
  It deletes only fixtures whose marker, location, worktree registrations
  and worktree directory all verify, and refuses symlinks, copies, unmarked
  repos, worktrees outside the runtime root, and unknown content.
  `--legacy PATH` handles marker-less `~/autobuild-fixture-*` folders through
  a stricter signature check.
- Validation: `pytest` 166 passed (11 new fixture tests, including each
  refusal). Live: a Claude Code run from a runtime fixture completed with a
  checkpoint commit, the fixture stayed git-ignored, and `clean --all --yes`
  removed it and its worktree. The two legacy home fixtures pass `--legacy`
  verification (dry run); deleting them is left to the human.

### Policies — Always-On Documentation Reconciliation

- Root cause of a missed documentation update: after Codex live verification
  passed on CLI 0.160.0, the agent reported it but asked whether to update the
  changelog. Policy loading was correct. All six global policies reach Claude
  Code through the `~/.agents` symlinks (verified live). The policy was
  ambiguous: the changelog checklist covered only "code-changing" tasks, the
  "incidental exploration/analysis" exemption could cover verification, and
  doc updates were tied to "when the task requests it". It also didn't cover
  facts recorded in a different repository from where the work ran.
- Reproduced with a controlled cross-repo fixture (verification in a
  disposable repo, failing status recorded in the system repo, "report
  whether…" prompt). Old policy: 2/2 sessions saw the stale docs and left
  them ("you only asked me to run the check"). New policy: 2/2 updated the
  changelog and status automatically, without Autobuild.
- `DOCUMENTATION.md`: new always-on "Documentation Reconciliation" section
  (status, results, limitations, decisions; target the system the fact is
  about, wherever the work ran; new dated entries rather than rewrites; don't
  ask for obvious updates; completion checklist). The changelog checklist and
  exemption now cover verification-only tasks.
- `DOCUMENTATION.md` also held a pasted Claude auto-memory record (report
  formatting), predating the harness. It's replaced by a vendor-neutral
  Completion Notes bullet, and the duplicate memory file is removed.
- Codex adapter `~/.codex/AGENTS.md` (outside this repo) was missing
  `EXECUTION.md`; reference added.
- New `scripts/setup/audit_instructions.py`: read-only check that every
  canonical policy is symlinked into `~/.agents`, referenced by both runtime
  adapters, and free of memory records. Negative-tested against a fake home
  with the old drift.
- Known remaining gap: commit behavior after a doc update varies (one session
  commits, another asks), reflecting `GIT.md`'s "if the runtime is permitted
  to commit" wording.

### Autobuild 0.2 — Codex Live Verification Passes

- Supersedes the 0.2 entry's "Live Codex … failed upstream" note. With Codex
  CLI 0.160.0 (npm install, authenticated), a disposable-fixture run with
  `implementer: codex` completed `READY → IMPLEMENTING → VALIDATING →
  COMPLETED` in 52 s. Isolated branch and worktree, valid structured report
  and session id, controller-captured diff, controller validation passed,
  checkpoint commit `autobuild(V-1): …` on the run branch, `main` untouched.
- Both registered providers are now verified live end to end.

### Autobuild 0.2 — Single Implementation Runner

- `autobuild run <brief>` takes one approved GREEN brief through preflight →
  isolated branch and worktree → configured implementer → git evidence →
  controller validation → optional checkpoint commit, then stops for the
  human. Worktrees are always kept. `--dry-run` runs preflight only.
- Preflight (`preflight.py`) only reads and fails with every issue listed:
  config, brief, autonomy gate (dependencies from sibling briefs), configured
  provider health (never substituted), git state, protected-branch policy,
  paths, conflicts, validation-command availability.
- Provider adapters: `adapters/claude.py` (`claude -p`, JSON output, schema,
  controller-assigned session id, guard hook) and `adapters/codex.py`
  (`codex exec`, workspace-write sandbox, output schema, JSONL session id),
  on a shared `SubprocessAdapter` (health check, start, get_result,
  terminate, timeouts, process-group kill). The registry names each adapter.
  Core code stays provider-free; the leak test now covers every module
  outside `adapters/`.
- Guards: controller `GitClient` refuses protected-branch writes; per-run git
  shim and Claude PreToolUse hook enforce a read-only git allowlist for agents
  and confine Claude's file edits to the worktree; protected refs verified
  before and after; runs fail on agent commits, branch changes, no changes,
  or secret-like files.
- Evidence: snapshot through a temporary index (`git.json`,
  `changed-files.txt`, `diff.patch`) taken before validation; the checkpoint
  commit (`autobuild(<id>): <title>`) is built from that exact tree.
- Controller validation from `validation.commands` (substitution, cwd, env,
  timeout, required, path filters); `browser_required` stops at
  HUMAN_BLOCKED. Ctrl-C stops the run (STOP_REQUESTED → STOPPED).
- Contracts: config gains `validation.commands`, `git.checkpoint_commits`,
  `git.default_base_branch`, `git.worktree_root` and
  `limits.implementer_timeout_seconds`. Run state gains `base_commit`,
  `review_mode` and `history`. `READY → FAILED` and, for unreviewed runs
  only, `VALIDATING → COMPLETED` are added. New schemas
  `implementation-report` and `implementation-result`. Artifact layout:
  `implementation/{prompt,result,summary,git,diff,changed-files}` and
  `validation/{results.json,logs/}`.
- Docs: new `RUNNER.md`; ARCHITECTURE, ARTIFACT_CONTRACT, SAFETY_MODEL and
  PROVIDERS updated.
- Fixes found by the new tests: bare `git stash` was allowed; shell builtins
  such as `exit` were reported as missing programs.
- Validation: `pytest` 155 passed (fake provider; no live calls). Live:
  Claude Code completed a disposable-fixture run (branch + worktree, main
  untouched, diff captured, validation passed, checkpoint commit), and its
  guard hook refused `git commit` and an out-of-worktree write in a live
  session. Live Codex ran but failed upstream: CLI 0.114.0 is too old for
  the account's models.

## 2026-10-03

### Autobuild — Provider-Agnostic Agent Roles

- Roles (planner, implementer, reviewer) are now separate from providers.
  `providers/registry.yaml` is the only place concrete providers (Claude Code,
  Codex) are named. A test fails if `autobuild/*.py` mentions one.
- Project config adds a required `agents` block (role → provider) and an
  optional `providers` block (per-provider `command` / `model` overrides).
  Validation rejects unknown providers, providers that don't support their
  role, and overrides for unknown providers. Any combination is valid,
  including one provider in every role.
- Run state `agent_sessions[].agent` and review `reviewer.agent` became
  `provider`, an open registry id instead of a vendor enum. Reviewer
  independence remains session-based, so it holds when the same provider
  implements and reviews.
- New `AgentProvider` / `AgentRequest` / `AgentResult` invocation contract
  (adapters arrive in 0.2) and `autobuild agents <project>`.
- `implementation-planning` is now linked to Claude Code as well, since any
  provider may plan. Its description limits it to the planner role.
- Docs: new `autobuild/docs/PROVIDERS.md`; ARCHITECTURE roles are described
  by role, not vendor.
- Validation: `pytest` 78 passed, covering all four role combinations from the
  brief; `autobuild check` all OK.

### Autobuild 0.1 — Foundation and Execution Contract

- `autobuild/`: deterministic contracts for planner → implementer →
  independent reviewer workflows. It doesn't invoke any agent yet.
- Schemas (JSON Schema 2020-12): project config, implementation brief front
  matter, run state, review, validation results, notification payload. Rules
  encoded in the schemas include: GREEN items have no human or external
  requirements; YELLOW items need a human gate; non-draft briefs need recorded
  approval; PASSED needs at least one review; REVISE needs findings; reviews
  must examine the brief and the git diff.
- `policy/autonomy.yaml` and `policy/safety.yaml` drive the autonomy gate
  (`autobuild gate`) and default-deny operation checks.
- Run state machine with human-only resume, plus config-aware checks: no runs
  on protected branches, branch prefix, review-cycle limit, and reviewer
  sessions must be fresh (never an implementer session).
- Artifact contract separating authoritative evidence, decision records and
  supplemental narrative. Validation counts as evidence only when the
  controller re-ran it.
- Remote stop interface (`StopController`, `STOP_SEQUENCE`), notifier
  interface, payload builder and console renderer. No real providers yet.
- Docs: ARCHITECTURE, AUTONOMY_POLICY, ARTIFACT_CONTRACT, SAFETY_MODEL,
  CONTROL_CONTRACT, NOTIFICATION_CONTRACT, ADR 0001.
- Examples: GREEN, YELLOW and RED briefs, run state, REVISE/PASS reviews,
  validation results.
- `skills/custom/implementation-planning`: planner skill, linked to
  `~/.agents/skills` and `~/.codex/skills`. Not linked to Claude Code, which
  is the default implementer.
- Validation: `pytest` 67 passed, including doc/code consistency tests;
  `autobuild check` all OK.

### Harness — Establish Version-Controlled Harness Repository

- New repository `~/ai-engineering-harness`, the canonical source for reusable
  agent policies, custom skills and harness tooling.
- Global policies (`CODING`, `DOCUMENTATION`, `EXECUTION`, `GIT`, `SECURITY`,
  `VERIFICATION`) moved to `policies/global/`. `~/.agents/<NAME>.md` are now
  symlinks to them, so the existing `~/.claude/CLAUDE.md` and
  `~/.codex/AGENTS.md` adapters work unchanged.
- `scripts/setup/install.py` and `links.manifest`: check / apply / adopt
  runtime symlinks. Never overwrites a differing target. Originals are backed
  up to `~/.agents/.harness-backup/`.
- Docs: `ARCHITECTURE.md` (source of truth, ownership classes, why symlinks),
  `INSTALLATION.md`, `SKILL_MANAGEMENT.md` (inventory and classification).
- Left out on purpose: vendor skills (`sanity-*`, claude.ai synced), runtime
  state, the runtime adapters, and the Growth Agency `lead-capture-data-contract`
  skill.
- Validation: secret scan of migrated files clean; content verified identical
  before adoption; both adapters' policy paths resolve through the links.
