# Architecture

`aw2ms365` is a single-process Node.js command-line tool. It copies mail, folder by folder, from an
AWS WorkMail mailbox (read over IMAP) into a Microsoft 365 mailbox (written over Exchange Web
Services, EWS). It has no server, no database, no container and no deployment: it runs on the
operator's own machine for the duration of a migration, and keeps its state in local files.

## Components

| File | Role |
|---|---|
| `bin/migrate.mjs` | CLI entry point (`aw2ms365`). Parses `argv`, loads the YAML config, runs `init`, `migrate`, `status`, `verify` or `dns`. Also holds the `init` prompts and the config template. |
| `src/MigrationEngine.mjs` | Orchestrator. Connects both ends, discovers folders, runs the per-message loop with rate limiting, retry, reconnect and checkpointing, prints progress and the summary. Also implements `verify`. |
| `src/WorkMailSource.mjs` | IMAP client (wraps the `imap` package). Lists folders, opens a folder read-only, lists message UIDs, fetches one message as raw RFC 822 bytes. |
| `src/Ms365Target.mjs` | EWS client (plain `fetch` with SOAP envelopes). Gets an OAuth2 token, finds or creates folders, checks for duplicates, imports a message with `CreateItem` and `MimeContent`, counts items in a folder. |
| `src/Checkpoint.mjs` | Reads and writes one JSON progress file per source folder. |
| `src/StatusReporter.mjs` | Reads the checkpoint files and prints progress (`status`). Makes no network calls. |
| `src/DnsAdvisor.mjs` | Prints the DNS records Microsoft 365 needs for the mailbox's domain (`dns`). Advisory only; makes no network calls and changes nothing. |
| `test/*.test.mjs` | 34 Vitest unit tests for `Checkpoint`, `DnsAdvisor`, `Ms365Target` (XML escaping, header parsing, folder mapping) and `StatusReporter`. Nothing tests `MigrationEngine`, `WorkMailSource` or the CLI. |

Runtime dependencies (`package.json`): `imap` (IMAP protocol), `js-yaml` (config parsing) and
`mailparser`. `mailparser` is declared but no file under `src/` or `bin/` imports it. The only dev
dependency is `vitest`. Node's built-in `fetch` is used for HTTPS, so Node 20 or later is required
(`engines.node`).

## Data flow

```
 operator machine                                                     Microsoft cloud
 ┌───────────────────────────────────────────────┐
 │ ~/.aw2ms365/config.yaml  (secrets, 0600)      │
 │            │                                  │   OAuth2 client credentials
 │            ▼                                  │ ─────────────────────────────▶ login.microsoftonline.com
 │  bin/migrate.mjs ──▶ MigrationEngine          │ ◀──── access token (aud: outlook.office365.com)
 │                        │          │            │
 │       WorkMailSource ◀─┘          └─▶ Ms365Target ── SOAP/HTTPS, Bearer token,
 │            │                           │       │    ExchangeImpersonation ─▶ outlook.office365.com/EWS
 │            │ IMAP over TLS (993)       │       │
 │            ▼                           ▼       │
 │   AWS WorkMail IMAP           Checkpoint ──▶ ~/.aw2ms365/checkpoints/<folder>.json
 └───────────────────────────────────────────────┘
```

Per run of `aw2ms365 migrate`:

1. **Connect.** Open an IMAP session to `source.host:source.port` with TLS and certificate
   verification, and log in with `source.user` and `source.password`. Then request an app-only
   token from `https://login.microsoftonline.com/<tenantId>/oauth2/v2.0/token` with the scope
   `https://outlook.office365.com/.default`.
2. **Discover folders.** List every IMAP folder, flatten the hierarchy into paths, and drop any
   folder whose name is in `options.skipFolders` (case-insensitive, matched against the full path)
   or that is flagged `\Noselect`. Each remaining folder is opened once to count its messages.
3. **For each folder:**
   1. Search `ALL` and sort the UIDs in ascending order.
   2. Load `<checkpointDirectory>/<folder>.json`, or create a new state. Resume at
      `lastCompletedIndex + 1`. If that is past the end of the UID list, the folder is reported
      "Already complete" and skipped.
   3. Resolve the destination folder (see below).
   4. For each remaining UID: fetch the raw message; run the duplicate check; import it with
      `CreateItem MessageDisposition="SaveOnly"`, `MimeContent` and `IsRead=true`; record success,
      duplicate skip or failure in the state; save the state every 10 messages and at the end of
      the folder; then sleep `ceil(1000 / rateLimit)` ms.
   5. Stamp `completedAt` and save.
4. **Summarize** from all checkpoint files.

### Folder mapping

The source path is split on `/`. At the top level, a segment that matches a well-known name
(`Inbox`, `Sent Items`, `Sent`, `Drafts`, `Deleted Items`, `Junk Email`, `Junk`, `Archive`,
`Outbox`, case-insensitive) maps to the Exchange distinguished folder (`inbox`, `sentitems`, and so
on). Any other segment is found by display name under its parent (`FindFolder`, shallow) or
created there (`CreateFolder`); top-level custom folders go under `msgfolderroot`. Folder IDs are
cached for the life of the process. The code assumes WorkMail's IMAP hierarchy delimiter is `/`
[verify].

### Duplicate detection

Before each import the tool asks Exchange whether a matching message is already in the destination
folder, so that a re-run, a lost checkpoint or a second machine does not create copies.

- It reads the first 16 KB of headers and decodes RFC 2047 encoded words in `Subject`.
- It takes the **longest ASCII word of three or more characters** from the subject and runs a
  `FindItem` with a case-insensitive substring match on `item:Subject`. If the `Date` header
  parses, it also requires `item:DateTimeSent` within five minutes either side.
- Any hit counts as a duplicate, and the message is recorded as `skipped`.
- No check is made, and the message is always imported, when the subject is missing, shorter than
  five characters or has no ASCII word of three or more characters.

Message-ID is deliberately not used: it does not survive the WorkMail-to-Exchange round trip (see
[migration-guide.md](migration-guide.md#message-fidelity)).

### Retry, reconnect and error classes

`MigrationEngine._importMessageWithRetry` tries each message up to `maxRetries` times. Between
attempts it waits `min(1000 × 2^attempt + random(0–1000), 30000)` ms. If the error text contains
`Not connected` or `ECONNRESET` it also drops and reopens the IMAP session and reselects the folder.
EWS responses containing `ErrorMessageSizeExceeded`, `ErrorInvalidRecipients` or `ErrorItemCorrupt`
are permanent and are not retried. An empty fetched message is a failure and is not retried either.
A failure is recorded in the checkpoint and the loop moves on.

### `verify`

`verify` connects both ends, rediscovers folders, and for each one compares the number of source
UIDs with the destination folder's `TotalCount`. It resolves destination folders with the same
find-or-create code as `migrate`, so **it creates any destination folder that does not exist yet**.
Counts include anything else in the destination folder (for example live mail arriving in Inbox).

## Trust boundaries

| Boundary | What crosses it | Protection |
|---|---|---|
| Operator machine ↔ WorkMail IMAP | WorkMail password (IMAP `LOGIN`), full message content | TLS on port 993 with certificate and host-name verification (`rejectUnauthorized: true`, `servername`). Setting `source.tls: false` sends the password in clear text. |
| Operator machine ↔ Microsoft identity platform | Client ID and client secret; access token back | HTTPS to `login.microsoftonline.com` (Node `fetch`, system trust store). |
| Operator machine ↔ Exchange Online EWS | Bearer token, full message content, folder names | HTTPS to `outlook.office365.com`. The token carries `full_access_as_app`, which can open **every mailbox in the tenant**; the tool limits itself to `destination.mailbox` through the `ExchangeImpersonation` header, but the token does not. |
| Local disk | `config.yaml` (secrets), checkpoint files (folder names, UIDs, error text) | `init` writes `config.yaml` with mode `0600`. Checkpoint files are written with the default umask. |

Untrusted input is the message content and headers from WorkMail and the XML returned by EWS.
Message bodies are sent to EWS base64-encoded; mailbox addresses, folder names and subject search
words are XML-escaped before being placed in SOAP envelopes (fixed in 0.2.0; covered by
`test/Ms365Target.test.mjs`). EWS responses are read with regular expressions, not an XML parser.
See [SECURITY.md](SECURITY.md).

## Where it runs

- **Host:** any machine with Node.js 20 or later and outbound HTTPS (443) and IMAPS (993). CI tests
  Node 20 and 22; nothing is pinned to an OS. It is meant to run interactively on an administrator's
  workstation, one mailbox per config file and one process at a time per checkpoint directory.
- **Cloud endpoints:** the AWS WorkMail IMAP endpoint for the organization's region (default
  `imap.mail.us-east-1.awsapps.com`), and Microsoft's global cloud (`login.microsoftonline.com`,
  `outlook.office365.com`), which are fixed in the code. Sovereign clouds (GCC High, DoD, China) are
  not supported without a code change.
- **No AWS API calls.** The tool uses only IMAP; it needs no AWS credentials. The AWS CLI appears in
  the docs only for optional inventory tasks.

## Dependencies in both directions

**What it depends on**

- AWS WorkMail IMAP. AWS has announced the end of WorkMail (see
  [migration-guide.md](migration-guide.md)); the tool is useful only while WorkMail IMAP remains
  reachable.
- Exchange Online EWS with app-only OAuth and the `full_access_as_app` application permission.
  Microsoft has announced the retirement of EWS in Exchange Online, with blocking scheduled to start
  in October 2026 [verify: check Microsoft's current EWS retirement timeline, and whether EWS is
  still enabled in your tenant, before relying on this tool]. Issue #3 proposes a Microsoft Graph
  import path.
- npm packages `imap` (unmaintained since 2019; see the semver advisory in the
  [README](../README.md#known-issues)), `js-yaml`, `mailparser` (unused).
- GitHub Actions and GitHub Packages for CI and release (see [OPERATIONS.md](OPERATIONS.md)).

**What depends on it**

- People who install the package to run their own migrations.
- The config file format is a de facto interface: other tooling may read the Entra app values from
  `~/.aw2ms365/config.yaml` (`destination.tenantId`, `destination.clientId`,
  `destination.clientSecret`). Treat renaming those keys as a breaking change, and record it in the
  [CHANGELOG](../CHANGELOG.md).
- RESCOR's own internal dependencies on this project are recorded in RESCOR's private operating
  records, not in this public repository (see [TAKEOVER.md](TAKEOVER.md)).
