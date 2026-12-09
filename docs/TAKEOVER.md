# Takeover

How a new maintainer picks up this repository. Read this, then [ARCHITECTURE.md](ARCHITECTURE.md)
and [OPERATIONS.md](OPERATIONS.md).

## This repository is public

Everything here is visible to anyone, and `docs/` also ships inside the npm package (`package.json`
`files`). So this file covers only what any maintainer needs. RESCOR's internal operating notes
for the project (ownership, open internal requests, how RESCOR's own tenant work is done, where
RESCOR's credentials are kept) live in RESCOR's private coordination records, not here. RESCOR staff:
start from the project's private handoff, which RESCOR's workstream registry points to.

Rules that follow from being public:

- No internal host names, IP addresses, tenant names or IDs, real mailbox addresses, client details
  or operating notes in code, docs, commit messages or CI output. CI fails a change that adds an
  address at certain real domains (`security.yml`).
- No CI artifacts. Secret-scan summaries carry rule, file, line and commit only, never a value.
- Only the owner changes the repository's visibility or publishes to a public registry.

## Current state (2026-12-04)

| Item | State |
|---|---|
| `main` | `a4b6dcf`, the merge of PR #12; tagged `v0.2.1` |
| Latest release | 0.2.1 (2026-11-13) on GitHub Packages. npmjs.org has 0.1.x–0.2.0 only. |
| Tests | 34 passing on Node 20 and 22 |
| Open PRs | none other than documentation |
| Open issues | #1 `imap` → `semver` ReDoS advisory (no fix upstream); #3 Graph import option for full header indexing |
| Remote branches | `main`, plus merged branches not yet deleted: `ci/cut-actions-minutes`, `ci/drop-public-npm-publish`, `docs/current-state`, `release/0.2.1` |
| npmjs.org | Owner decided (2026-12-05) to leave 0.1.x–0.2.0 published, not deprecated. The unused `NPM_PUBLISH_TOKEN` Actions secret is to be deleted. |
| In flight | nothing |

## Conventions that are easy to miss

- **Every change goes through a PR** (ruleset "Force PR" on `main`). One PR per related set of
  changes. Update `CHANGELOG.md` under `[Unreleased]` in the same PR.
- **A `v*` tag publishes.** Never push one without the owner's approval; follow the release steps in
  [OPERATIONS.md](OPERATIONS.md#release).
- **Installs from `github:` track `main`.** A merge is a release for those users, so keep `main`
  releasable.
- **Keep Actions minutes down.** Test locally (`npm test`) and push once when the PR is ready.
  Docs-only changes skip the test workflow by design.
- **American English** in code, docs and commit messages; capitalize "Internet".
- **Docs go in `docs/`**, with the root `README.md` as the map. Development conventions follow
  RESCOR's project patterns ([PROJECT-PATTERNS.md](https://github.com/RESCOR-LLC/plans.rescor.net/blob/main/PROJECT-PATTERNS.md), a private repository).
- **Security fixes are user-visible**: note them under "Security" in the CHANGELOG, and say what
  users of older versions must do (for example the `chmod 600` note for 0.2.1).

## Traps in the code

Verified by reading the code and running the CLI offline on 2026-12-04. Each is a candidate for a
fix; until then the docs describe the real behavior.

| Trap | Where | Effect |
|---|---|---|
| `aw2ms365 init --non-interactive` writes the template to a file named `--non-interactive` | `bin/migrate.mjs` takes the path from `argv[3]` | Use `init <path> --non-interactive`. |
| Re-running `migrate` does not retry failed messages | `MigrationEngine._migrateFolder` resumes at `lastCompletedIndex + 1`, which is past the failures | Messages and the tool's own hints ("Run migrate again to retry") are wrong. Workaround in [OPERATIONS.md](OPERATIONS.md#retry-failed-messages). |
| Checkpoints store a **position** in the UID list, not a UID, and ignore UIDVALIDITY | `Checkpoint`, `MigrationEngine` | Deleting source mail between runs makes later messages be skipped silently. |
| Checkpoint files are keyed by folder name only | `Checkpoint._filePathForFolder` | Two mailboxes sharing a checkpoint directory skip each other's folders. |
| `~` in `checkpointDirectory` is not expanded | `Checkpoint` constructor | Creates `./~/…` relative to the working directory. |
| `migrate` exits `0` when messages failed; `verify` exits `0` on mismatches | `MigrationEngine.run`, `verify` | Scripts cannot rely on the exit status. |
| `verify` creates missing destination folders | uses `Ms365Target.ensureFolder` | Not read-only. |
| `logs/` is created but never written | `bin/migrate.mjs` | Capture output with `tee`. |
| `init` saves `rateLimit` with `parseInt` | `promptOptions` | `0.5` becomes `0`, which means `1`. |
| Checkpoint writes are not atomic | `Checkpoint.save` | A crash mid-write can leave invalid JSON. |
| Token refresh is time-based only (58 min); no retry on `401` | `Ms365Target` | A revoked secret makes every message fail with `Unknown EWS error`. |
| No timeout on an individual IMAP fetch | `WorkMailSource.fetchMessageMime` | A stalled fetch hangs the run; Ctrl-C and resume. |
| `mailparser` is a dependency but unused | `package.json` | Extra supply-chain surface. |
| `package.json` says MIT; there is no `LICENSE` file | repository root | Owner's decision. |

## External risk to watch

Microsoft is retiring EWS in Exchange Online, with blocking announced to begin in October 2026
[verify the current timeline and whether app-only EWS still works in a given tenant]. When EWS is
gone the import path (`Ms365Target`) must move to Microsoft Graph (issue #3). AWS is also ending
WorkMail, which bounds how long the tool is useful at all.

## First hour for a new maintainer

1. Clone, `npm ci`, `npm test`, `node bin/migrate.mjs --help`.
2. Read `src/MigrationEngine.mjs` top to bottom; it is the whole control flow.
3. `gh pr list`, `gh issue list`, and the `[Unreleased]` section of `CHANGELOG.md`.
4. Before any live test, set up a throwaway tenant mailbox and app registration as in
   [INSTALL.md](INSTALL.md); never test against a production mailbox.
