# Operations

How to build, test, release, run, monitor and recover `aw2ms365`. There is no service to deploy:
"operating" it means running a migration from a workstation, and releasing new versions of the
package.

## Build and test

There is no build step; the package is plain ES modules.

```bash
git clone https://github.com/RESCOR-LLC/aw2ms365.rescor.net.git
cd aw2ms365.rescor.net
npm ci          # exact versions from package-lock.json
npm test        # vitest run: 34 tests in 4 files, under a second, no network
node bin/migrate.mjs --help
```

Verified on 2026-12-04 at commit `a4b6dcf` (v0.2.1): `npm ci` and `npm test` pass (34 of 34).

`npm audit` reports a high-severity `semver` ReDoS advisory through `imap`. It is known and not
exploitable here; see the README's [Known Issues](../README.md#known-issues) and issue #1.

## Continuous integration

All workflows are in `.github/workflows/`. Each is a single job, to keep billed Actions minutes down.

| Workflow | Trigger | What it does |
|---|---|---|
| `test.yml` (Tests) | push to `main`, PRs to `main`; **skips changes that touch only `**.md` or `docs/**`** | `npm ci` and `npm test` on Node 20, then on Node 22. |
| `security.yml` (Security Scan) | push to `main`, PRs to `main`, Mondays 06:00 UTC | CodeQL (JavaScript); `npm audit --audit-level=critical` (never fails the job); a grep for hard-coded secrets in `src/` and `bin/`; and a grep that **fails the job** if `src/`, `bin/`, `README.md` or `docs/` contain an email address at certain real domains. Use `example.com` or `yourdomain.com` in docs. |
| `secret-scan.yml` (Secret Scan) | every push to `main` and every PR | Gitleaks and Kingfisher over full history, with redaction and no artifacts, because the repo is public. Reviewed false positives go in `.gitleaksignore` by fingerprint, never by value. |
| `publish.yml` (Publish Package) | push of a tag matching `v*` | `npm ci` and `npm publish` to GitHub Packages (`npm.pkg.github.com`, scope `@rescor-llc`) using the workflow's `GITHUB_TOKEN` (`packages: write`). It does not run the tests. |

Concurrency cancels superseded runs on PRs only, never on `main`.

`main` is protected by an active repository ruleset named "Force PR": changes land through pull
requests. `.rescor/patterns.yaml` declares conformance with two RESCOR security patterns (no
committed secrets; no secret exposure in scripts).

## Release

Releases are cut by RESCOR maintainers. A pushed `v*` tag publishes immediately and cannot be
taken back cleanly, so tag only after the release PR is merged and approved by the maintainer.

1. On a branch (for example `release/0.2.2`): move the `[Unreleased]` entries in `CHANGELOG.md`
   under a new version heading with the date, update the compare links at the bottom, and bump the
   version without tagging:
   ```bash
   npm version 0.2.2 --no-git-tag-version   # updates package.json and package-lock.json
   ```
2. Commit, push, open a PR, and wait for the checks to pass and the PR to be merged.
3. Tag the merge commit on `main` and push the tag:
   ```bash
   git fetch origin && git tag v0.2.2 origin/main && git push origin v0.2.2
   ```
4. Watch the run: `gh run list --workflow publish.yml -L 1`, then `gh run view <id> --log`. Success
   ends with `+ @rescor-llc/aw2ms365@0.2.2`.
5. Confirm the package: `npm view @rescor-llc/aw2ms365 versions --registry https://npm.pkg.github.com`
   (needs a token with `read:packages`; see the README's
   [npm Installation](../README.md#npm-installation)). A token without access to the organization's
   packages gets a `403`; in that case rely on the run log.

History: 0.2.1 was released this way (`release/0.2.1` → PR #12 → tag `v0.2.1` on merge commit
`a4b6dcf`). Versions up to 0.2.0 were also published to the public npmjs.org registry; that CI job
was removed in PR #9 and npmjs gets no new versions.

Installing from `github:RESCOR-LLC/aw2ms365.rescor.net` always gets the tip of `main`, so a merge to
`main` is effectively a release for those users.

## Run a migration

The operator's procedure, step by step, is in [USER-GUIDE.md](USER-GUIDE.md). In short:

```bash
aw2ms365 dns            # optional: records to prepare
aw2ms365 migrate        # run; safe to stop with Ctrl-C and run again
aw2ms365 status         # progress, from another terminal
aw2ms365 verify         # counts per folder when done
```

Run **one process per checkpoint directory**. Two processes on the same directory overwrite each
other's checkpoint files.

Sizing: at the default `rateLimit: 1` the tool moves at most about 3,600 messages an hour, and less
in practice (each message also takes an IMAP fetch and two EWS calls). A 200,000-message mailbox
takes roughly 55 hours (see [migration-guide.md](migration-guide.md#planning)). Use a
machine that will not sleep, or run under `caffeinate` (macOS), `systemd-inhibit` (Linux), or in
`tmux` or `screen` on a server.

## Monitor

- **Progress:** the run prints a line every 100 messages with the rate and an estimate. From another
  terminal, `aw2ms365 status` reads the checkpoint files.
- **Keep a log.** The tool creates `~/.aw2ms365/logs/` but writes nothing to it. Capture output
  yourself:
  ```bash
  aw2ms365 migrate 2>&1 | tee -a ~/.aw2ms365/logs/migrate-$(date +%Y%m%d-%H%M%S).log
  ```
  The output contains folder names and the source user and mailbox addresses, not message content
  or secrets. Error text is sanitized of tenant and client IDs only.
- **Health signs:** `fail` climbing in the progress lines, the rate falling well below
  `rateLimit`, or the same `failures[].error` repeating. See failure modes below.
- **Exit status is not enough:** `migrate` exits `0` even when messages failed. Check the summary,
  or `grep '"failed"' ~/.aw2ms365/checkpoints/*.json`.

## Back up and restore checkpoints

Checkpoint files are the only state. Losing them is not fatal (the duplicate check stops most
re-imports) but costs a full rescan with one extra EWS call per message.

```bash
# back up (stop the migration first, or accept a copy up to 10 messages old)
tar -C ~/.aw2ms365 -czf aw2ms365-checkpoints-$(date +%Y%m%d).tgz checkpoints
# restore
tar -C ~/.aw2ms365 -xzf aw2ms365-checkpoints-YYYYMMDD.tgz
```

Do not include `config.yaml` in a backup that leaves the machine: it holds the WorkMail password and
the client secret. To move a migration to another machine, copy the checkpoints directory and create
a fresh config there with `init`.

### Retry failed messages

Re-running `migrate` does **not** retry failures (see
[REFERENCE.md](REFERENCE.md#checkpoint-file-format)). To retry one folder:

1. Note the failed UIDs: `aw2ms365 status`, or the `failures` array in the folder's file.
2. Fix the cause if it is permanent (for example raise the mailbox's maximum message size for
   `ErrorMessageSizeExceeded`).
3. Move the folder's checkpoint file aside (`mv "<dir>/<folder>.json" "<dir>/<folder>.json.bak"`).
4. Run `aw2ms365 migrate`. The folder is rescanned from the start; messages already in the
   destination are recorded as `skipped` by the duplicate check, and the rest are imported.
5. Check the new file's `failed` count, then delete the `.bak`.

Messages whose subject is missing, shorter than five characters or has no ASCII word of three or
more letters are not covered by the duplicate check, and a rescan will import them again. If that
matters for a folder, retry its failed UIDs by another route instead.

## Failure modes and recovery

| Symptom | Likely cause | Recovery |
|---|---|---|
| Exits at once with `Fatal error: OAuth error: AADSTS…` | Wrong secret, client ID or tenant ID; secret expired or not yet propagated | Fix the config; see the README's troubleshooting. |
| Exits at once with an IMAP authentication error | Wrong WorkMail password, or a reset still propagating | Wait 30–60 s after a reset; test with `curl` as the README shows. |
| `Fatal error: Failed to create or find folder` | `full_access_as_app` not consented; destination mailbox does not exist; EWS disabled or retired for the tenant [verify] | Grant admin consent; create the mailbox; check the tenant's EWS status. |
| Many `Not connected` / `ECONNRESET` failures | WorkMail IMAP dropping sustained sessions | Lower `rateLimit` to `0.5`; then retry the failed messages. |
| Many `Unknown EWS error` failures | EWS throttling (HTTP 429/503), or a `401` because the secret was revoked or expired mid-run | Lower `rateLimit`; if every message fails, stop and restart (a fresh token is minted at start); rotate the secret if it expired. |
| A run stops silently and the progress line does not move for minutes | IMAP fetch that never completes (the code sets no per-fetch timeout) | Ctrl-C and re-run; it resumes from the last saved checkpoint. |
| `SyntaxError: … JSON` at start of a folder | Checkpoint file truncated by a crash mid-write (writes are not atomic) | Restore it from backup, or delete it and re-run (duplicate check applies). |
| A directory named `~` appears in the current directory; progress "disappears" | `checkpointDirectory` written with `~` | Use an absolute path; move the files from `./~/…` into it. |
| Folder shows "Already complete" but `verify` reports a mismatch | Failed messages not retried; source messages deleted between runs; live mail in the destination folder; `verify` counts all items | Inspect `failures`; follow "Retry failed messages"; ignore live-mail differences. |
| A second mailbox's folders report "Already complete" at once and nothing is copied | Two configs share one `checkpointDirectory`; files are keyed by folder name only | Give the second config its own directory and run again. |
| `status` shows over 100% | The folder grew after its checkpoint was created (`totalUids` is never updated) | Cosmetic. |
| Migrated messages missing from Outlook search by recipient | Exchange does not index envelope fields from imported MIME | Known EWS limitation; content is intact. Issue #3 tracks a Graph import option. |

See also the README's [Troubleshooting](../README.md#troubleshooting) section, which covers
configuration and app registration problems in more detail.

## Decommissioning after a migration

1. `aw2ms365 verify`, and spot-check folders by hand.
2. Recreate aliases and groups, then cut DNS over ([USER-GUIDE.md](USER-GUIDE.md)).
3. Delete the client secret, or the whole app registration, in Entra ID.
4. Delete `~/.aw2ms365/config.yaml` (it holds both secrets), and the checkpoints once you no longer
   need to resume.
5. Only then decommission WorkMail.
