# docs/

Documentation for `aw2ms365`. Start with the repository [README](../README.md) for what the tool is.

| Document | Read it to |
|---|---|
| [INSTALL.md](INSTALL.md) | Install the CLI, register the Entra ID app, create the config and verify it works. |
| [CONFIGURATION.md](CONFIGURATION.md) | Look up every config key, its default, and whether it is a secret. |
| [USER-GUIDE.md](USER-GUIDE.md) | Run a migration, by role: tenant administrator or migration operator. |
| [migration-guide.md](migration-guide.md) | Plan a whole WorkMail-to-Microsoft 365 move, including the manual steps, timeline and lessons learned. |
| [REFERENCE.md](REFERENCE.md) | Commands, exit codes, output, checkpoint file format, EWS operations, error messages. |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Components, data flow, folder mapping, duplicate detection, trust boundaries, dependencies. |
| [OPERATIONS.md](OPERATIONS.md) | Build, test, CI, release, monitor a run, back up checkpoints, retry failures, recover. |
| [SECURITY.md](SECURITY.md) | Authentication, permissions, data classification, where secrets live, threats, hardening. |
| [TAKEOVER.md](TAKEOVER.md) | Take over maintenance: current state, conventions, known traps in the code. |

Change history is in [CHANGELOG.md](../CHANGELOG.md).

Note: `docs/` is included in the published npm package, so everything here must be safe to publish.
