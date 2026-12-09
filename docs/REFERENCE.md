# Reference

Commands, files, data formats, exit codes and error messages for `aw2ms365` 0.2.1. Derived from
`bin/migrate.mjs` and `src/`. Settings are in [CONFIGURATION.md](CONFIGURATION.md).

## Command line

```
aw2ms365 <command> [config.yaml]
```

The command is `argv[2]` and the config path is `argv[3]`. There are no other flags except
`--non-interactive` for `init`, which is detected anywhere on the line. Because the path is always
taken from the third position, **put the path before the flag** (see `init` below).

| Command | What it does | Network | Writes |
|---|---|---|---|
| *(none)*, `--help`, `-h` | Prints help. | none | nothing |
| `init [path]` | Prompts for every setting and writes the config (default `~/.aw2ms365/config.yaml`). Refuses to overwrite an existing file. Passwords are masked with `*`. | none | config (`0600`); creates `~/.aw2ms365/`, `checkpoints/`, `logs/` |
| `init <path> --non-interactive` | Writes a commented template to `<path>` for you to edit. | none | template (`0600`) |
| `migrate [config]` | Runs or resumes the migration. | IMAP, OAuth, EWS | checkpoint files; destination folders and messages |
| `status [config]` | Prints progress from checkpoint files, and the last five failures per folder. | none | creates the checkpoint directory if missing |
| `verify [config]` | Compares per-folder counts: source UIDs against destination `TotalCount`. | IMAP, OAuth, EWS | **creates missing destination folders** |
| `dns [config]` | Prints MX, SPF, DKIM, DMARC and autodiscover records for the domain of `destination.mailbox`, and an order of operations. | none | nothing |

**Known trap with `init --non-interactive`.** `aw2ms365 init --non-interactive` (flag only, as older
docs showed) takes `--non-interactive` as the path and writes the template to a file named
`--non-interactive` in the current directory. Use:

```bash
aw2ms365 init ~/.aw2ms365/config.yaml --non-interactive
```

Every command except `init` and help loads the config first, so even an unknown command fails with
"No config file found" when there is no config.

## Exit codes

| Code | When |
|---|---|
| `0` | Help; `init` finished; `status` or `dns` printed; `migrate` finished **even if some messages failed** (check the summary or `status`); `verify` finished **even if counts mismatch**. |
| `1` | Config file not found; unknown command; `init` target already exists; `migrate` hit a fatal error (prints `Fatal error: …`); `verify` hit any error (an unhandled exception with a stack trace); `dns` with no `destination.mailbox` (TypeError). |
| `0` (Ctrl-C) | Ctrl-C during an `init` password prompt exits `0` without writing. Ctrl-C during `migrate` is the normal way to stop; the next run resumes from the last saved checkpoint. |

Because a run with failed messages still exits `0`, scripts must inspect output or checkpoint files,
not just the exit status.

## Output

All output goes to stdout or stderr; nothing is written to `~/.aw2ms365/logs/`.

`migrate` prints, in order: a banner; `Connected as <user>`; `Target mailbox: <mailbox>`; one line per
folder (`OK <folder> (<n> messages)`, `SKIP <folder>` or `SKIP <folder> (not selectable)`); then for
each folder a header, an optional `Resuming from message <i>/<n> (<k> already imported)`, a progress
line every 100 messages and at the end:

```
  300/1250 — 297 ok, 1 fail, 2 dup (0.9/s, ~18m remaining)
```

and `Done: <imported> imported, <failed> failed, <skipped> skipped`. A folder already finished prints
`Already complete (…)`. The run ends with a summary per folder (`✓` no failures, `✗` some failures)
and totals.

`verify` prints `✓`/`✗` per folder with `source:` and `dest:` counts, a `← MISMATCH` marker, and a
total line with the number of discrepancies.

## Checkpoint file format

One file per source folder in `options.checkpointDirectory`, named after the folder path with each of
`/ \ : * ? " < > |` replaced by `_`, plus `.json`. For example `Archive/2019` becomes
`Archive_2019.json`. (Two folders that differ only in those characters, such as `A/B` and `A_B`, would
share a file.) Written with `JSON.stringify(state, null, 2)` and the default umask.

```json
{
  "folder": "Archive/2019",
  "totalUids": 1250,
  "lastCompletedIndex": 299,
  "imported": 297,
  "failed": 1,
  "skipped": 2,
  "failures": [
    { "uid": 48211, "error": "After 3 attempts: Unknown EWS error", "timestamp": "2026-04-07T14:02:11.512Z" }
  ],
  "startedAt": "2026-04-07T13:55:02.004Z",
  "updatedAt": "2026-04-07T14:03:40.871Z",
  "completedAt": "2026-04-07T14:20:15.330Z"
}
```

| Field | Meaning |
|---|---|
| `folder` | Source folder path as IMAP reports it. `status` and the summary key on this. |
| `totalUids` | Number of UIDs when the file was **first created**. Never updated, so it is stale if the folder has changed since. |
| `lastCompletedIndex` | Zero-based **position in the ascending UID list** of the last message processed (imported, skipped or failed). `-1` means none. It is a position, not a UID. |
| `imported` / `skipped` / `failed` | Counts. `skipped` means the duplicate check found a match. |
| `failures[]` | One entry per failed message: source `uid`, sanitized `error` (tenant and client IDs replaced by `[tenant-id]` and `[client-id]`), ISO `timestamp`. |
| `startedAt`, `updatedAt` | ISO timestamps. |
| `completedAt` | Present once the folder loop has finished. `status` shows `✓` when present, `…` otherwise. |

Resume semantics that follow from the format:

- A run resumes at `lastCompletedIndex + 1` in the folder's **current** sorted UID list. New mail
  (higher UIDs) is picked up on the next run. If messages were **deleted** from the source folder
  between runs, positions shift and that many messages are silently skipped. If the folder's
  UIDVALIDITY changes, positions are meaningless. In either case delete that folder's file and
  re-run; the duplicate check prevents most copies.
- Failed messages **are not retried** by re-running `migrate`: the position has moved past them, and
  a finished folder prints "Already complete". (The tool's own messages and older docs say otherwise.)
  To retry, see [OPERATIONS.md](OPERATIONS.md#retry-failed-messages).
- State is saved every 10 messages, so after a crash up to nine messages are processed again; the
  duplicate check normally skips them.

## Config file format

See [CONFIGURATION.md](CONFIGURATION.md). The file is YAML with three top-level maps: `source`,
`destination`, `options`.

## Exchange (EWS) operations used

All requests are SOAP 1.1 POSTs to `https://outlook.office365.com/EWS/Exchange.asmx` with
`RequestServerVersion Exchange2016` and `ExchangeImpersonation` / `ConnectingSID` /
`SmtpAddress = destination.mailbox`.

| Operation | Purpose |
|---|---|
| `GetFolder` (DistinguishedFolderId) | Resolve `inbox`, `sentitems` and other well-known folders. |
| `FindFolder` (Shallow, `folder:DisplayName` equals) | Find a custom folder under its parent. |
| `CreateFolder` | Create a missing custom folder. |
| `FindItem` (Shallow, `item:Subject` contains, `item:DateTimeSent` ± 5 min, max 1) | Duplicate check. |
| `CreateItem` (`SaveOnly`, `MimeContent`, `IsRead=true`) | Import one message. |
| `GetFolder` (`folder:TotalCount`) | `verify` counts. |

Microsoft identity: `POST https://login.microsoftonline.com/<tenantId>/oauth2/v2.0/token` with
`grant_type=client_credentials` and `scope=https://outlook.office365.com/.default`. The token is
refreshed when the code's own 58-minute timer runs out, not on a `401`.

## Error messages

| Message | Source | Meaning and action |
|---|---|---|
| `No config file found at … Run "aw2ms365 init"` / `Config file not found: …` | CLI | Create the config or pass the right path. |
| `File "…" already exists. Remove it first or specify a different name.` | `init` | `init` never overwrites. |
| `Unknown command: …` | CLI | Use one of the commands above. |
| `Fatal error: OAuth error: AADSTS7000215 …` | token endpoint | Wrong client secret (Secret ID used instead of Value), secret on a different app, or not yet propagated. See [README troubleshooting](../README.md#oauth-error-aadsts7000215--invalid-client-secret). |
| `Fatal error: OAuth error: AADSTS700016 …` | token endpoint | Tenant ID does not match the app. |
| `Fatal error: OAuth error: …` (other) | token endpoint | Read the Entra error code (`AADSTS…`). |
| `Fatal error: Temporary authentication failure` (or similar IMAP `NO`) | WorkMail | Wrong WorkMail password, or a reset that has not propagated (wait 30–60 s). |
| `Fatal error: connect ECONNREFUSED …` / `Timed out while connecting` | IMAP | Wrong host or port, or no route to WorkMail. |
| `Fatal error: Failed to create or find folder: <path>` | EWS | Folder creation returned no ID: usually missing `full_access_as_app` consent, a mailbox that does not exist, or EWS blocked for the tenant. |
| `After N attempts: <text>` (in `failures[]`) | per message | Transient error that persisted. Common texts: `Not connected`, `ECONNRESET` (IMAP drop), `Unknown EWS error` (EWS returned no `MessageText`, for example an HTTP 401 or 503 with an empty body). |
| `Permanent: ErrorMessageSizeExceeded` | EWS | Message is larger than the mailbox's maximum receive size. Raise the limit in Exchange, or move the message by another route. |
| `Permanent: ErrorInvalidRecipients` / `Permanent: ErrorItemCorrupt` | EWS | Exchange rejected the MIME. Not retried. |
| `Empty MIME content` | IMAP | The fetch returned no bytes. Not retried. |

Microsoft documents the full EWS `ResponseCode` list in the EWS reference
(`ResponseCodeType`).
