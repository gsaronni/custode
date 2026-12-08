# Roadmap

What the tool should do next, in planned release order. Each item ships through the normal release process and reaches the deployed install through Update. Done items move to `CHANGELOG.md`.

Tests come first: from 1.3.0 on, every change is written against a failing test.

## 1.2.0: tests and CI

No change in behaviour for the user. The release adds the safety net that the following ones are built on.

- **Pester 5 suite** under `tests/`, one file per module or script, run with `tests/run-tests.ps1` before every commit.
- **Unit tests for the pure functions**: path conversion, config loading and validation, version bumping, changelog section extraction, the publish leak check, the scheduled-task signature. Logic that currently lives inline in a script is first moved into a function, with no change in what it does.
- **Mocked restic** at `Invoke-LoggedRestic`, to test the day gate, the exit-code-3 warning and the benign timestamp warning without a real repository.
- **String lint**: every key present in both languages, matching placeholder counts, every call site passing the number of arguments its string expects, internal markers never translated.
- **PSScriptAnalyzer** with a settings file in the repository, and a parse-only check of the GUI script.
- **CI** on GitHub Actions (`windows-latest`), running all of the above on every push and pull request.
- **Release from anywhere**: `publish-showcase.ps1 -Release` creates the public release first and pushes to the private remote last, as a separate step that can run later.

## 1.3.0: configurable update source and health reporting

- **Update source in config.** The update endpoint (host and port) moves from a hardcoded value in `backup-common.psm1` to config keys, with a hard failure when they are missing.
- **Health ping.** After every successful backup, an optional HTTP ping to a push monitor (`HealthPingUrl`, blank means disabled), carrying the snapshot count and whether the external drive synced. A missed ping raises the alert on the monitor side, so the user never has to report a problem.
- **Last backup and last external sync in the GUI.** "Last backup N days ago" and "External drive last synced N days ago", read from the repositories. The second is the only reminder to plug the drive in.
- **Minimum restic version.** Fail loudly below the version that supports `--skip-if-unchanged` and `copy --from-repo`.
- **Recovery guide.** `docs/RECOVERY.md`: rebuild a working install on a new machine from the external drive and the repository password alone, with nothing else surviving.

## 1.4.0: integration tests and maintenance

- **Integration tests** with a real restic binary against temporary repositories: backup, retention, copy with shared chunker parameters, find, restore. Run in CI with a pinned restic version.
- **GUI search across the runspace boundary**: the search result object arrives intact in the GUI thread.
- **Monthly integrity check** with `restic check --read-data-subset`, reported like a backup.
- **Cleanup of restored folders** (`Restored-Backup-*`, `Restored-File-*`) older than a configurable age.
- **`Test-AnyRepoExists` checks the external repository too**, so Find works with only the external drive available.
- **`create-shortcut.ps1` honours test mode.**
- **Find picker**: confirm selection with Enter, and document it.

## Later

- **Offsite third copy** with `restic copy` to a self-hosted rest-server, keeping the "own disks only" rule.
- **Short git hash in the title bar** next to the version.
- **Localised CLI output.**

## Non-goals

- A web UI, multiple users, Linux or macOS support, cloud backends. Tools like Backrest already cover those; this one exists for a single non-technical Windows user.