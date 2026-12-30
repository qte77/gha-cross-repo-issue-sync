# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Added

- Pull sync: `repos.txt` / `repos` entries may be `owner/repo` for cross-org tracking; bare names
  are still prefixed with `owner`

### Changed

- Re-pinned the qte77/.github reusable workflows (`bump-version.yml`, `publish-release.yml`, `tag-release.yml`) from v0.1.2 to the v0.1.3 tag commit: the bump stops when the base branch moved after its checkout (qte77/.github#82); Release notes drop a trailing `---` separator (qte77/.github#84)
- Claude Code `.claude/settings.json` sets `BASH_MAX_OUTPUT_LENGTH` to `15000`
  and `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` to `50`
  ([docs](https://code.claude.com/docs/en/env-vars))
- Release flow moved to the `qte77/.github` reusables, pinned to the v0.1.2 tag commit (`@aeef158f…  # v0.1.2`)
  (#79): `bump-and-release.yml` now only bumps (signed bump commit, bump PR); the new `tag-release.yml` tags
  `vX.Y.Z`, publishes the Release and moves the floating major tag once the bump PR is merged to `main`; the new
  `publish-release.yml` re-publishes a given `vX.Y.Z` tag on dispatch. Tag and Release are no longer created on the
  unmerged bump branch.

### Removed

- `.github/scripts/delete_branch_pr_tag.sh` and its tests: the old bump workflow was its only caller, and it
  deleted release tags on failure, which burns the version for good (qte77/.github#23).

### Fixed

- `.claude/settings.json` names the plugin marketplace `qte77-claude-code-plugins`, the `name` in
  qte77/claude-code-plugins' `marketplace.json`. The old name `qte77-claude-code-utils` no longer
  resolves on a fresh machine, so `commit-helper` did not install
- `Makefile`: recipes run with `.SHELLFLAGS := -ec`. Under `.ONESHELL` make checked only a recipe's last command,
  so in `setup_dev` a failed `npm install -g bats` or `sudo apt-get install -y shellcheck` went unnoticed and it
  still printed "Dev environment ready."; now the first failing command stops the recipe (qte77/qte77#262)
- `make test` in quiet mode (the default) returns bats' exit code. It piped bats into `grep -v '^ok '` and
  returned grep's status, so a failing test still gave rc 0 locally; CI runs bats directly and was not
  affected (qte77/qte77#262)
- README and `docs/usage.md` examples pin `@v0`, the floating tag at the latest release (v0.5.0). They pointed at
  `@v1`, a tag on a March commit before v0.2.0 that no release ever moved, so new users got none of the later fixes
- The floating `v<major>` tag moves only when the release tag is the highest `vMAJOR.Y.Z` tag, in both
  `tag-release` and `publish-release`. Re-publishing an older tag used to move it backward (since #96)

### Security

- Bump workflow passes `github.ref_name`, step outputs and workflow env values through `env:` and quotes them as shell variables instead of expanding `${{ }}` inside `run:`, closing the zizmor `template-injection` findings
- Pin all `uses:` refs in `.github/workflows/*` to full-length commit SHAs (`actions/checkout`,
  `github/codeql-action/init`, `github/codeql-action/analyze`, `callowayproject/bump-my-version`),
  with the prior tag kept as a trailing comment
- `.github/dependabot.yml`: group `github-actions` updates (`actions-security-updates`,
  `actions-version-updates`) so related PRs land together; version updates come once a month, major
  versions included

---

## [0.5.0] - 2026-11-09

## [0.4.4] - 2026-04-05

## [0.4.3] - 2026-04-05

## [0.4.2] - 2026-04-05

### Fixed

- Remove unnecessary `GITHUB_TOKEN: ''` override — `GH_TOKEN` already takes precedence
- Account mode: add org endpoint fallback, `per_page=100`, error visibility
- Account mode: use REST API instead of GraphQL (fine-grained PAT compatibility)

## [0.4.1] - 2026-04-05

### Removed

- Reusable workflows — cross-repo `workflow_call` fails with `startup_failure` when caller has `default_workflow_permissions: read`

## [0.4.0] - 2026-04-05

### Added

- Reusable workflows (`reusable-pull.yml`, `reusable-push.yml`) via `workflow_call` (removed in next release)

## [0.3.0] - 2026-04-05

### Added

- `repo_source` input: choose between `file` (repos.txt/CSV) and `account` (auto-discover all repos for owner)
- `include_forks` and `include_archived` inputs for account mode filtering
- `build_repo_list` function in `common.sh` (extracted from action.yaml inline logic)
- GitHub Projects board aggregation via `project_id` input (`add_to_project` in sync-pull.sh)
- Integration dry-run workflow (`integration.yml`) — smoke tests file and account modes
- Event-driven pull sync via `repository_dispatch` — instant single-repo sync
- `Makefile` with `setup_dev`, `test`, `lint`, `clean` recipes

### Changed

- Refactored test suite for strict TDD compliance (92 → 116 tests)
- Refactored `test_infra_files.bats` to contract tests
- Added error injection support to `gh_mock.bash` (`GH_MOCK_FAIL_CMD`)
- Fixed stale forward/reverse terminology in README

## [0.2.0] - 2026-03-30

### Added

- PR sync: mirror PRs alongside issues with `pr:open`/`pr:merged`/`pr:closed` status labels
- Forward comment sync from source repos to tracker mirrors
- Auto-create repo label before mirror issue creation
- Projects board auto-add documentation and API limitation notes
- Signed commit pattern for bump-and-release via GitHub API

### Changed

- Renamed forward/reverse to pull/push throughout
- Migrated license to Apache-2.0
- Standardized repo scaffold (`.editorconfig`, `SECURITY.md`, `.gitattributes`)
- Renamed `action.yml` to `action.yaml`, added version comment for bumpversion
- Unset `GITHUB_TOKEN` so PAT takes precedence in GHA

### Fixed

- Sanitize event inputs, add CHANGELOG.md
- Align cleanup test with script interface

## [0.1.0] - 2026-03-23

### Added

- `common.sh`: source ref parsing, loop guards, mirror title/body builders
- `sync-back.sh`: reverse sync (close, reopen, labels, assignees, title, comments)
- `sync-forward.sh`: forward sync with mirror lifecycle, diff-based label/assignee sync, markdown generation
- `action.yml`: composite action with forward/reverse/both directions
- Repo infra: CodeQL, dependabot, bump-and-release, BATS CI, issue/PR templates
- 77 BATS unit tests
