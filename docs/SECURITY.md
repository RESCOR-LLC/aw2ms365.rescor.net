# Security

Security model of `aw2ms365`: what it authenticates with, what it can reach, what data it handles,
where secrets live, and the threats worth knowing about.

## Authentication and authorization

| Party | Mechanism | Authorization it carries |
|---|---|---|
| Tool → AWS WorkMail | IMAP `LOGIN` with the mailbox's own user name and password, over implicit TLS on port 993 with certificate and host-name verification. | Read access to that one mailbox. Folders are opened read-only (`openBox(…, true)`); the tool never deletes, moves or flags source mail. |
| Tool → Microsoft identity platform | OAuth 2.0 client credentials: tenant ID, client ID and client **secret** from the config. No certificate support. | An app-only access token for `https://outlook.office365.com`. |
| Tool → Exchange Online (EWS) | Bearer token plus the `ExchangeImpersonation` header naming `destination.mailbox`. | The app's `full_access_as_app` application permission, which an administrator must consent to. It grants full access to **every mailbox in the tenant**, not only the destination. |
| Tool → AWS APIs | none | The tool makes no AWS API calls and needs no AWS credentials. |

There are no users, roles or access checks inside the tool itself: whoever can read the config file
has everything the tool has.

### Narrowing the Exchange permission

`full_access_as_app` cannot be scoped in the app registration. To limit which mailboxes the app can
open, an Exchange administrator can apply an application access policy or an RBAC for Applications
management scope to the app [verify: confirm which mechanism Microsoft currently supports for EWS
`full_access_as_app` before relying on it]. At minimum, delete the secret or the whole app
registration when the migration is finished.

## Data classification

| Data | Where | Classification |
|---|---|---|
| WorkMail password | `config.yaml` | Secret |
| Entra client secret | `config.yaml` | Secret. With `full_access_as_app` it opens every mailbox in the tenant, so treat it as tenant-wide privileged. |
| Access token | process memory only; never written or printed | Secret, valid about an hour |
| Message content | in memory, one message at a time; sent to EWS | Confidential (whatever the mailbox holds). Never written to disk by the tool. |
| Tenant ID, client ID | `config.yaml`; redacted from error output | Internal identifiers, not secrets |
| Mailbox addresses, folder names | `config.yaml`, terminal output, checkpoint files | Personal data |
| Source UIDs, error text, timestamps | checkpoint files | Internal metadata |

## Where secrets live

In any deployment of the tool, the only secret store is the config file:

| Secret | Location | Notes |
|---|---|---|
| WorkMail password | `source.password` in `~/.aw2ms365/config.yaml` (or the path given on the command line) | `init` writes the file `0600`. Files written by 0.2.0 and earlier used the default umask; fix with `chmod 600`. |
| Entra client secret | `destination.clientSecret`, same file | Created in Entra ID → App registrations → Certificates & secrets. Copy the **Value**, not the Secret ID. |

The tool reads no environment variables and supports no secret manager. If you keep the canonical
copy of these secrets in a password manager or vault, write the config from it just before a run and
delete the config afterward.

Repository and CI secrets (names only):

| Name | Where | Used by |
|---|---|---|
| `GITHUB_TOKEN` | provided by GitHub Actions per run | `publish.yml` (`packages: write`), CodeQL upload |
| `NPM_PUBLISH_TOKEN` | repository Actions secret | Nothing since PR #9 removed the npmjs publish job. Kept until the maintainer decides on the old npmjs versions; then delete it and revoke the token at npmjs.com. |

Where RESCOR keeps its own copies of these credentials is recorded in RESCOR's private operating
records, not in this public repository.

## Threats and mitigations

| Threat | Mitigation in place | Residual risk and advice |
|---|---|---|
| Config file read by another local user or process | `0600` from `init` (0.2.1+) | Older files and hand-made copies may be world-readable: `chmod 600`. Do not keep the config in a synced folder, a repo or a backup that leaves the machine (`.gitignore` excludes `*.yaml` here). |
| Secrets in shell history or `ps` output | The tool never takes secrets as arguments; README examples read passwords without echo | Follow the README patterns (`read -rs`, files with `umask 077`). |
| Secret printed in errors or logs | Errors are passed through `_sanitizeError`, which redacts tenant and client IDs | The secret itself is never placed in output by the code; keep any captured log (`tee`) private anyway, as it contains addresses. |
| Interception of IMAP | TLS with verification on by default | `source.tls: false` disables it and sends the password in clear text. Never use it outside a test. |
| XML injection into EWS requests from a hostile mailbox address, folder name or subject | XML-escaping of these values (0.2.0); unit tests | EWS responses are parsed with regular expressions; a hostile response could confuse parsing but not execute code. |
| Over-broad Exchange permission | none in code | `full_access_as_app` reaches every mailbox. Scope it (above), keep the secret short-lived, delete it after the migration, and review sign-in logs for the app. |
| Duplicate or missing mail (integrity) | Read-only source; duplicate check; checkpoints; `verify` | Duplicate check is heuristic (subject word plus a ±5 minute window), so it can skip a distinct message with a similar subject in the same window, and cannot protect messages with short or non-ASCII subjects. Failed messages are not retried automatically. Keep WorkMail until you have verified. |
| Supply chain | `npm ci` from a lockfile; CodeQL; `npm audit`; Gitleaks and Kingfisher on pushes to `main` and on every PR | `imap` is unmaintained and pulls `semver` 2.x with a ReDoS advisory (issue #1; not reachable with untrusted input here). `mailparser` is an unused dependency that could be removed. |
| Tampered package | Published only from CI on a tag, with the repository's `GITHUB_TOKEN` | Install from GitHub Packages or a pinned git ref; `github:…` installs track `main`. |
| Public repository leaking internal data | Secret scans with redaction and no artifacts; CI grep for real email domains | Keep internal host names, tenant details and operating notes out of this repository. |

## Hardening checklist for an operator

1. Create a dedicated app registration for the migration, single tenant, with only
   `full_access_as_app`; give its secret the shortest expiry that covers the migration.
2. Scope the app to the mailboxes being migrated, if your tenant supports it [verify].
3. Run from an encrypted, single-user workstation. `chmod 600` the config.
4. Leave `source.tls` on.
5. When done: delete the secret or the app registration, delete `config.yaml`, and reset or disable
   the WorkMail password once WorkMail is retired.

## Reporting a vulnerability

Report it privately through the GitHub repository's Security tab (Report a vulnerability) [verify: private vulnerability reporting may not be enabled], or contact RESCOR LLC through the
repository owner. Do not file a public issue for an exploitable problem.

## Known gaps

- `package.json` declares `"license": "MIT"` but the repository has no `LICENSE` file. Licensing is
  the maintainer's decision.
- Checkpoint files are written with the default umask rather than `0600`. They hold no secrets, but
  do hold folder names and error text.
