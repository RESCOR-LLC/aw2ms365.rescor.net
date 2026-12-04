# Configuration

Every setting comes from one YAML file. There are **no environment variables** (nothing in `src/`
or `bin/` reads `process.env`) and no command-line options other than the config path.

## Where the file lives

| How you run it | File used |
|---|---|
| `aw2ms365 migrate` (no argument) | `~/.aw2ms365/config.yaml` |
| `aw2ms365 migrate /path/to/other.yaml` | that file, resolved against the current directory |

`aw2ms365 init` creates the file (see [INSTALL.md](INSTALL.md)) with mode `0600`. If you create or
copy one by hand, run `chmod 600` on it: it holds two secrets. Use one config file per mailbox, each
with its own `checkpointDirectory`.

## Settings

| Key | Meaning | Default when absent | Secret | Read by |
|---|---|---|---|---|
| `source.host` | WorkMail IMAP host name. Use the endpoint for your WorkMail region. | none: required (`init` suggests `imap.mail.us-east-1.awsapps.com`) | no | `WorkMailSource` |
| `source.port` | IMAP port. | `993` | no | `WorkMailSource` |
| `source.tls` | Use implicit TLS. Only the literal `false` turns it off, which sends the password in clear text. Leave it on. | `true` | no | `WorkMailSource` |
| `source.user` | WorkMail login (the mailbox's email address). | none: required | no (personal data) | `WorkMailSource`, `MigrationEngine` (printed) |
| `source.password` | WorkMail password. | none: required | **yes** | `WorkMailSource` |
| `destination.tenantId` | Entra ID directory (tenant) ID, a GUID. | none: required | no (redacted from error output) | `Ms365Target`, `MigrationEngine` |
| `destination.clientId` | Application (client) ID of the app registration. | none: required | no (redacted from error output) | `Ms365Target`, `MigrationEngine` |
| `destination.clientSecret` | Client secret **Value** (not the Secret ID). | none: required | **yes** | `Ms365Target` |
| `destination.mailbox` | SMTP address of the Microsoft 365 mailbox to import into. Must already exist. Its domain is what `dns` prints records for. | none: required (`dns` crashes without it) | no (personal data) | `Ms365Target`, `DnsAdvisor` |
| `options.skipFolders` | List of source folder paths to skip, compared case-insensitively with the **full path** (so `Archive` does not skip `Archive/2019`). | `[Deleted Items, Junk Email, Drafts]` | no | `MigrationEngine` |
| `options.rateLimit` | Target messages per second. The tool sleeps `ceil(1000 / rateLimit)` ms after each message, on top of the time the message took, so real throughput is lower. Fractions work (`0.5`). | `1` | no | `MigrationEngine` |
| `options.maxRetries` | Attempts per message (not retries after the first). | `3` | no | `MigrationEngine` |
| `options.checkpointDirectory` | Where per-folder progress files go. Created if missing. **Use an absolute path:** `~` is not expanded (see below). | `~/.aw2ms365/checkpoints` (expanded by the code) | no, but contains mailbox metadata | `MigrationEngine`, `StatusReporter` |

Hard-coded values that are not configurable: the checkpoint interval (every 10 messages), progress
lines (every 100), backoff (exponential, capped at 30 s), IMAP connect and auth timeouts (30 s and
15 s), the token lifetime assumed by the code (about 58 minutes), the EWS URL
`https://outlook.office365.com/EWS/Exchange.asmx`, the token endpoint
`https://login.microsoftonline.com`, and the EWS schema version `Exchange2016`.

## Pitfalls

- **One checkpoint directory per mailbox.** Checkpoint files are named after the folder only
  (`Inbox.json`), not the mailbox. A second mailbox migrated with the same directory finds the first
  mailbox's files and reports its folders "Already complete" **without copying them**. Give every
  config its own `checkpointDirectory`.
- **Zero means "default".** `rateLimit: 0` and `maxRetries: 0` are treated as absent and become `1`
  and `3`.
- **`init` rounds the rate down.** The interactive `init` parses the rate with `parseInt`, so an
  answer of `0.5` is saved as `0`, which then means `1`. To get a fractional rate, edit the file
  after `init`.
- **`~` is not expanded.** `checkpointDirectory: ~/.aw2ms365/checkpoints` creates a directory
  literally named `~` under the current working directory, so progress is lost when you run from a
  different directory. The template from `init` writes the expanded absolute path; keep it that way.
- **Quote secrets.** Client secrets often contain `~` and passwords may contain `!`, `#` or `:`.
  Wrap credential values in single quotes in YAML. See the README's
  [troubleshooting](../README.md#yaml-special-characters-in-passwords-or-secrets).
- **The config is not validated.** A missing key shows up later as an IMAP, OAuth or JavaScript
  error.

## Example

```yaml
source:
  host: imap.mail.us-east-1.awsapps.com
  port: 993
  tls: true
  user: 'user@example.com'
  password: 'REPLACE-ME'

destination:
  tenantId: '00000000-0000-0000-0000-000000000000'
  clientId: '00000000-0000-0000-0000-000000000000'
  clientSecret: 'REPLACE-ME'
  mailbox: 'user@example.com'

options:
  skipFolders:
    - Deleted Items
    - Junk Email
    - Drafts
  rateLimit: 1
  maxRetries: 3
  checkpointDirectory: /home/operator/.aw2ms365/checkpoints   # absolute path
```

## Files the tool creates

| Path | Contents | Created by |
|---|---|---|
| `~/.aw2ms365/` | Data directory | `init`; or `migrate`, `status` or `verify` when they create the default checkpoint directory |
| `~/.aw2ms365/config.yaml` | The config above (mode `0600`) | `init` |
| `~/.aw2ms365/checkpoints/<folder>.json` | Progress per source folder; format in [REFERENCE.md](REFERENCE.md#checkpoint-file-format) | `migrate` |
| `~/.aw2ms365/logs/` | Created empty by `init`. **Nothing writes to it**; all output goes to the terminal. See [OPERATIONS.md](OPERATIONS.md#monitor) to keep a log. | `init` |

Where secrets live in a given deployment is covered in [SECURITY.md](SECURITY.md#where-secrets-live).
