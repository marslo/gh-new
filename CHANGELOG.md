## [1.2.1](https://github.com/marslo/gh-new/compare/v1.2.0...v1.2.1) (2026-12-12)

### Bug Fixes

* **pr**, **body**: link only whole-word JIRA IDs so dashed IDs like `CVE-2018-20225` are no longer split into a bogus link ([a8e1bcd](https://github.com/marslo/gh-new/commit/a8e1bcdcb3ff369aab90d2fa99a1ca3ddeb63a98))
* **push**: abort PR creation with an error when pushing the branch fails instead of silently continuing ([46fd735](https://github.com/marslo/gh-new/commit/46fd7352c22aeb5ebd13a2f50a2d6e178a14825c))

## [1.2.0](https://github.com/marslo/gh-new/compare/v1.1.0...v1.2.0) (2026-10-22)

### Features

* **pr**, **title**, **ai**: summarize multi-commit PR titles via `claude -p` with fallback to the latest commit subject (#5)
  - summarize all commits in `origin/<base>..HEAD` into one conventional-commit title
  - require every JIRA ID from the commit subjects inside the title scope
  - validate the AI output and fall back to the latest commit subject on failure, timeout or invalid format
  - add `--no-ai` to skip, plus `GH_NEW_AI_MODEL` / `GH_NEW_AI_TIMEOUT` env overrides
  - keep single-commit PRs and the PR body unchanged

## [1.1.0](https://github.com/marslo/gh-new/compare/v1.0.6...v1.1.0) (2026-10-16)

### Features

* **pr**, **body**: assemble PR body across the full commit range (#4)
  - collect every commit in `origin/${base}..HEAD`, oldest first, joined by `---`, single commit gets no trailing separator
  - strip the trailing ` (#NNN)` pr ref from each commit subject
  - scope jira linkify to uppercase keys on a left word boundary so `xyz-1.2.3` is no longer mistaken for an issue id
  - render the `--dryrun`/`--verbose` preview with selective `@Q` quoting so safe tokens stay bare and the command is copy-pasteable

## [1.0.6](https://github.com/marslo/gh-new/compare/v1.0.5...v1.0.6) (2026-07-29)

### Bug Fixes

* fix(push): skip pushing when working on the default branch (#3)

## [1.0.5](https://github.com/marslo/gh-new/compare/v1.0.4...v1.0.5) (2026-05-28)

### fix

* fix: fixed the reading JIRA_URL from environment variable

### chore

* chore: wrap JIRA-ID in PR body to URL

## [1.0.4](https://github.com/marslo/gh-new/compare/v1.0.3...v1.0.4) (2026-05-21)

### chore

* chore: bump submodule new version - percentage-based dynamic preview window re-sizing in fzf
* chore: bump submodule new version

### ci

* ci: fix the 'Node.js 20 actions are deprecated' issue in pre-commit workflow

### docs

* docs: add icon/badge in readme

## [1.0.3](https://github.com/marslo/gh-new/compare/v1.0.2...v1.0.3) (2026-05-19)

### chore

* chore: submodule update
  see: marslo/gh-utility@e0aec1d

* chore(submodule): submodule update;  using pre-commit workflow instead of pre-commit application, to disable PR auto creation

### ci

* ci: disable precommit automatic upgrade via PR

### docs

* docs: update the help screenshot

## [1.0.2](https://github.com/marslo/gh-new/compare/v1.0.1...v1.0.2) (2026-05-07)

### Others

* add `--setup` params into help message ([3128304](https://github.com/marslo/gh-new/commit/31283040a5ec08bc089601a98caaf58576f9633d))

## [1.0.1](https://github.com/marslo/gh-new/compare/v1.0.0...v1.0.1) (2026-05-07)

### Others

* update the submodule (utils) for bash_completion enhancement ( [b99f4be](https://github.com/marslo/gh-utility/commit/b99f4be85fc6c60ff524b6c35dede3bcc8a38a44), [4052204](https://github.com/marslo/gh-new/commit/40522044685508659873cd541d1df7eb342e2a3e) )

# 1.0.0 (2026-05-07)

### Features

* **docs,submodule,bash_completion:** add readme; upgrade the bash_completion for both `$ gh-new <TAB>` and `$ gh new <TAB>`; add setup script ([204819e](https://github.com/marslo/gh-new/commit/204819e5a8a14b4b41453626ca77d4aab4540a8d))
* init gh-new and bash_completion ([2b99a75](https://github.com/marslo/gh-new/commit/2b99a7548baa022b5332c8ee33932941a126eaca))

### Chores

* **bash_completion:** replace inline `etc/gh-new.sh` with unified submodule-provided completion script ([30b42cf](https://github.com/marslo/gh-new/commit/30b42cf452f3fbc603001242aa291b8381624436))
* initial commit: add `LICENSE` and stub `README.md` ([a0d0aad](https://github.com/marslo/gh-new/commit/a0d0aad0be502126e72a9d7fce09f58ef2826625))

### Miscellaneous

* **pre-commit:** autoupdate — `black` `26.1.0 → 26.3.1`, `typos` `v1.43.5 → v1` ([da3004f](https://github.com/marslo/gh-new/commit/da3004f7bda5d1c259c46c3ccea8f017884f4274))
