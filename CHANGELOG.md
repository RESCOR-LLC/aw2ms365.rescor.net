# Changelog

Notable changes to `@rescor-llc/aw2ms365`. Versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Documentation
- Added `docs/INSTALL.md`, `CONFIGURATION.md`, `USER-GUIDE.md`, `REFERENCE.md`, `ARCHITECTURE.md`, `OPERATIONS.md`, `SECURITY.md`, `TAKEOVER.md` and a `docs/README.md` index; README gains Status and a documentation map.
- README Status now states the EWS retirement caveat, the known behavior bugs, and that the old npmjs.org versions stay published.
- Corrected documented behavior: `init --non-interactive` needs the path first; `~` in `checkpointDirectory` is not expanded; re-running `migrate` does not retry failed messages; `logs/` is unused; how duplicate detection matches.

## [0.2.1] - 2026-11-13

### Security
- `aw2ms365 init` now writes `~/.aw2ms365/config.yaml` with owner-only permissions (`0600`), in both interactive and `--non-interactive` modes. The file holds the WorkMail password and the MS365 client secret. Config files created by 0.2.0 or earlier keep their old permissions; run `chmod 600 ~/.aw2ms365/config.yaml` to tighten one.
- README troubleshooting examples no longer put passwords on the command line.

### Changed
- Releases are published to GitHub Packages only. npmjs.org has versions up to 0.2.0 and gets no new ones. The recommended install is now `npm install -g github:RESCOR-LLC/aw2ms365.rescor.net`.
- CI: added Gitleaks and Kingfisher secret scanning, and merged jobs to reduce CI runs.

### Documentation
- Added Microsoft IMAP migration workarounds (2 GB limit, transient failures) to the migration guide.
- Documented the `imap` → `semver` advisory under Known Issues.
- Corrected the install command in the migration guide.

## [0.2.0] - 2026-04-08

### Security
- Fixed XML injection in EWS requests.
- Added a SAST pipeline (CodeQL, `npm audit`) and 34 unit tests.

### Documentation
- Expanded troubleshooting and lessons learned from live migrations.

## [0.1.1] – [0.1.10] - 2026-04-07

Initial releases.
- IMAP UID-based fetch from WorkMail, EWS `MimeContent` import to MS365, with folder preservation, checkpoints, retry with backoff, and rate limiting.
- Duplicate detection, refined across 0.1.7–0.1.10: Message-ID matching was replaced by subject and sent-date matching, with MIME header decoding and a date window.

[Unreleased]: https://github.com/RESCOR-LLC/aw2ms365.rescor.net/compare/v0.2.1...HEAD
[0.2.1]: https://github.com/RESCOR-LLC/aw2ms365.rescor.net/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/RESCOR-LLC/aw2ms365.rescor.net/compare/v0.1.10...v0.2.0
