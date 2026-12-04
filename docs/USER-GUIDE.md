# User guide

Tasks by role. Two roles usually take part in a migration, and one person may hold both.

| Role | Does | Needs |
|---|---|---|
| **Tenant administrator** | Prepares Microsoft 365 (domain, mailboxes, app registration, consent), recreates aliases and groups, cuts DNS over, removes the app afterward. | Global Administrator (or Privileged Role Administrator plus Exchange Administrator) in Microsoft 365; access to DNS; read access to WorkMail through the AWS console or CLI. |
| **Migration operator** | Installs the tool, writes the config, runs and watches `migrate`, retries failures, runs `verify`. | A workstation with Node 20+; the WorkMail password; the app's tenant ID, client ID and secret from the administrator. |

For the whole-organization picture (why, order of work, timeline and lessons learned), read the
[migration guide](migration-guide.md) first. Developers and maintainers want
[OPERATIONS.md](OPERATIONS.md) instead.

## Tenant administrator

### Before the migration

1. **Add and verify each domain** in the Microsoft 365 admin center (a TXT record). Do not change MX
   yet.
2. **Create the destination mailboxes** (licensed user mailboxes, or shared mailboxes, which need no
   license).
3. **Inventory WorkMail**: users, aliases and groups. The tool moves only messages and folders.
   ```bash
   aws workmail list-users   --organization-id m-YOUR_ORG_ID --region us-east-1
   aws workmail list-aliases --organization-id m-YOUR_ORG_ID --entity-id USER_ID --region us-east-1
   aws workmail list-groups  --organization-id m-YOUR_ORG_ID --region us-east-1
   aws workmail list-group-members --organization-id m-YOUR_ORG_ID --group-id GROUP_ID --region us-east-1
   ```
4. **Optional backup**: WorkMail `StartMailboxExportJob` exports each mailbox to S3 as `.eml` files
   (see the migration guide).
5. **Register the app** and grant consent: [INSTALL.md](INSTALL.md#3-register-the-entra-id-app). Give
   the operator the tenant ID, client ID and secret Value through a password manager, not chat or
   email. Consider scoping the app to the migrated mailboxes ([SECURITY.md](SECURITY.md)).
6. **Check EWS is available** to apps in the tenant [verify: Microsoft is retiring EWS in Exchange
   Online].
7. If old mail lands in quarantine during a trial run, add a temporary transport rule trusting your
   own domains for the migration window (migration guide, "Message Fidelity").

### After the messages are moved

Run these in Exchange Online PowerShell (`Connect-ExchangeOnline -UserPrincipalName
admin@example.com`, adding `-Device` on recent macOS).

1. **Aliases.** Add each WorkMail alias as a secondary address. Always lowercase `smtp:`:
   ```powershell
   Set-Mailbox -Identity "user@example.com" -EmailAddresses @{Add="smtp:alias@example.com"}
   ```
   Uppercase `SMTP:` makes the address the **primary** and demotes the current one. `@{Add=…}` never
   removes existing addresses. Microsoft Graph cannot add aliases to a mailbox: `proxyAddresses` is
   read-only there and owned by Exchange. After a change, re-read the mailbox after a minute or so; a
   read straight after `Set-Mailbox` may not show it yet.
2. **Groups.**
   ```powershell
   New-DistributionGroup -Name "Team" -PrimarySmtpAddress "team@example.com" -Members @("a@example.com","b@example.com")
   ```
3. **DNS cutover.** `aw2ms365 dns` prints the records. Order: autodiscover; then, once migration,
   aliases and groups are verified, MX; then SPF, DKIM (`New-DkimSigningConfig -DomainName example.com
   -Enabled $true`, then publish the two CNAMEs Exchange shows), DMARC. The DKIM CNAME targets printed
   by `dns` are a pattern; use the exact values Exchange gives you.
4. **Applications and devices** that sent through WorkMail need SMTP AUTH, direct send or a
   connector (migration guide).
5. **Clean up**: delete the app's client secret or the app registration; remove any temporary
   transport rules.
6. **Monitor** bounces and spam placement for one to two weeks, then decommission WorkMail.

## Migration operator

### Set up

Install, configure and verify: [INSTALL.md](INSTALL.md). Use one config file and one checkpoint
directory per mailbox:

```bash
aw2ms365 init ~/.aw2ms365/alice.yaml --non-interactive
$EDITOR ~/.aw2ms365/alice.yaml
```

In the editor, fill in the credentials and change `checkpointDirectory` to a per-mailbox absolute
path, for example `/home/operator/.aw2ms365/checkpoints-alice`. The template's default directory is
shared by every config that keeps it, and `~` is not expanded.

### Do a test run first

Migrate a small mailbox (tens of messages) end to end, open a few messages in Outlook, and run
`verify`. It surfaces credential, consent and folder-mapping problems in minutes.

### Run

```bash
aw2ms365 migrate ~/.aw2ms365/alice.yaml 2>&1 | tee -a ~/.aw2ms365/logs/alice-$(date +%Y%m%d).log
```

- It is safe to stop with Ctrl-C and to run again; it resumes from the last checkpoint (at most nine
  messages are processed again, and the duplicate check skips them).
- Keep the machine awake. Large mailboxes take days.
- If you see many `ECONNRESET` or `Not connected` failures, stop, set `rateLimit: 0.5`, and resume.
- Watch from another terminal with `aw2ms365 status ~/.aw2ms365/alice.yaml`.

### Finish and verify

1. `aw2ms365 status <config>`: every folder `✓`, and note the `failed` total.
2. If anything failed, retry it as in [OPERATIONS.md](OPERATIONS.md#retry-failed-messages). Running
   `migrate` again by itself does **not** retry failures.
3. `aw2ms365 verify <config>`. Differences in Inbox may be new live mail; differences elsewhere need
   a look at `failures`.
4. Spot-check large and important folders in Outlook.
5. Hand over to the tenant administrator for aliases, groups and DNS.
6. Delete the config file when you are done ([OPERATIONS.md](OPERATIONS.md#decommissioning-after-a-migration)).

### What is not migrated

Contacts, calendars, inbox rules, signatures, aliases and groups. Messages appear marked as read.
Recipient fields of imported messages may not be searchable in Exchange (a known EWS limitation).
See the README's [What This Tool Does NOT Migrate](../README.md#what-this-tool-does-not-migrate).
