# Installation

From a bare machine to a verified, working `aw2ms365`. Allow 30–60 minutes, most of it in the
Microsoft admin portals.

## 1. Prerequisites

| Need | Why | Check |
|---|---|---|
| Node.js 20 or later, with npm | Runtime (`engines.node >= 20`; CI tests 20 and 22) | `node --version` |
| Outbound TCP 993 to the WorkMail IMAP endpoint, and 443 to `login.microsoftonline.com` and `outlook.office365.com` | The only network traffic | see step 5 |
| The WorkMail mailbox's address and password | Source login | — |
| A Microsoft 365 tenant where you are, or can reach, a Global Administrator or Privileged Role Administrator | Admin consent for the app permission | — |
| The destination mailbox, already created (user or shared mailbox) | The tool does not create mailboxes | — |
| Optional: AWS CLI v2 | Inventory of WorkMail aliases and groups | `aws --version` |
| Optional: PowerShell 7 with `ExchangeOnlineManagement` | Recreating aliases and groups afterward | `pwsh --version` |

Details and install links for the optional tools are in the README's
[External Dependencies](../README.md#external-dependencies).

## 2. Install the CLI

Pick one.

```bash
# A. From GitHub: tip of main, no registry token needed (recommended)
npm install -g github:RESCOR-LLC/aw2ms365.rescor.net

# B. A tagged release from GitHub Packages (needs a GitHub token with read:packages;
#    set up ~/.npmrc first as the README's "npm Installation" section shows)
npm install -g @rescor-llc/aw2ms365

# C. From a clone, for development or to pin a commit
git clone https://github.com/RESCOR-LLC/aw2ms365.rescor.net.git
cd aw2ms365.rescor.net && npm ci && npm link    # or run: node bin/migrate.mjs …
```

Do not install from npmjs.org: it has only 0.2.0 and earlier, which write the config file
world-readable under a default umask.

Check:

```bash
aw2ms365 --help          # prints the command list
npm list -g @rescor-llc/aw2ms365
```

## 3. Register the Entra ID app

Follow the README's [MS365 App Registration](../README.md#2-ms365-app-registration) steps. In short:
single-tenant app, no redirect URI; note the **Application (client) ID** and **Directory (tenant)
ID**; create a client secret and copy its **Value**; add the application permission
**Office 365 Exchange Online → `full_access_as_app`** (under "APIs my organization uses"); grant admin
consent. Read [SECURITY.md](SECURITY.md) first: this permission reaches every mailbox in the tenant.

## 4. Create the config

Interactive (prompts for every value, masks the two secrets):

```bash
aw2ms365 init
```

Or write a template and edit it. **Give the path before the flag**; `aw2ms365 init
--non-interactive` alone writes a file literally named `--non-interactive` in the current directory:

```bash
aw2ms365 init ~/.aw2ms365/config.yaml --non-interactive
$EDITOR ~/.aw2ms365/config.yaml
```

Either way the file is created with mode `0600`. Quote secret values in single quotes, keep
`checkpointDirectory` an absolute path, and see [CONFIGURATION.md](CONFIGURATION.md) for every key.

## 5. Verify

Run these in order. None of them imports mail.

```bash
ls -l ~/.aw2ms365/config.yaml                 # expect -rw------- (0600)
aw2ms365 status                                # expect: No migration in progress …
aw2ms365 dns                                   # expect the records for your mailbox's domain
```

Then check both logins without copying anything. `verify` connects to WorkMail and Microsoft 365 and
compares counts:

```bash
aw2ms365 verify
```

Expected: `Connected as <user>`, `Target mailbox: <mailbox>`, a folder list, then one `✗` line per
folder with `dest: 0` (nothing migrated yet) and a total line. Note that `verify` **creates the
destination folders** it does not find, which is harmless before a migration.

If it stops with `Fatal error` or an exception, the message tells you which side failed; see
[REFERENCE.md](REFERENCE.md#error-messages) and the README's
[Troubleshooting](../README.md#troubleshooting).

The installation is working when `verify` lists every folder you expect with sensible source counts.
Continue with [USER-GUIDE.md](USER-GUIDE.md).

## Uninstall

```bash
npm uninstall -g @rescor-llc/aw2ms365
rm -i ~/.aw2ms365/config.yaml        # holds both secrets
# keep ~/.aw2ms365/checkpoints until you are sure you will not resume
```
