# Changelog

All notable changes to this project will follow [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and [Conventional Commits](https://www.conventionalcommits.org/).

## [Unreleased]

### Added
- `terminal/` — macOS terminal setup: Ghostty, Starship, zsh plugins, git-delta settings and a Brewfile, with manual install steps
- `skills/unattended` — execute a task or plan with no human in the loop, front-loading decisions into one upfront contract and self-verifying via repo gates
- `skills/fan-out-code` — dispatch code-fix issues to parallel subagents, grouping tasks that touch the same files to avoid edit conflicts
- `skills/worktree-task` — isolate an interactive session in its own git worktree/branch to run several terminals against one repo without collisions
- `skills/doc-review` — verify docs, runbooks, READMEs, and code comments against current code and each other, reporting staleness with evidence before editing
- `skills/todo` — draft one or many work-item documents and update their state (TODO → DONE) with a timestamped change log, as portable markdown that maps onto JIRA, GitHub Issues, or any tracker
- `skills/session-wrapup` — decide between /clear, /compact or continuing, secure unpushed/unposted work first, optionally write a next-session prompt, and clean up local state the session created or that is verifiably redundant, leaving other work alone
- `skills/vestigial-review` — review a PR or branch for mechanisms whose original premise no longer holds, report with evidence, then apply the chosen removals one commit each and propagate them down stacked PRs
- `memories/` — three feedback memories: `say-not-seen-vs-failed`, `handoff-who-does-what`, `exact-arns-in-iam`
- `rules/01-security.md` — recursive searches must exclude secret files; scope `git grep` to explicit file lists
- `rules/02-pr-hygiene.md` — require evidence before claiming CI coverage; reported numbers must come from script output
- `rules/06-collaboration.md` — zsh word-splitting note
- `rules/05-testing.md` — prove regression tests catch bugs by planting a deliberate one
- `rules/06-collaboration.md` — memory hygiene rules; project status belongs in the repo, not memory
- `rules/06-collaboration.md` — zsh glob-quoting and `${VAR}:` brace notes

### Fixed
- Memory install no longer rewrites an existing `MEMORY.md` when the repo ships no memories (was clobbering hand-curated indexes)
- Cursor rules/memories are skipped under `--scope global` instead of being written into the current working directory
- Rule rendering preserves backslashes (via awk `ENVIRON` / PowerShell `MatchEvaluator`) and body `---` dividers
- Windows memory-path slug flagged as unverified with a runtime hint to check the resolved path

### Changed
- `install.sh` routes all copy/symlink operations through the `copy_or_link` helper (removes a fragile `&& … || …` pattern)
- `.gitignore` now ignores generated `.cursor/` output
- `skills/eval-and-triage-issue` — summary table gains a **Fix** column describing each change in a short phrase

## [0.1.0] - 2026-07-19

### Added
- `skills/eval-and-triage-issue` — cost/benefit triage skill with severity×cost matrix and 7 calibration examples
- `skills/auto-pr-resolve-feedback` — auto-resolve PR comments, commit, push, resolve threads
- `skills/review-and-learn` — review PR feedback and extract recurring patterns into new rules
- `rules/` — 7 topic rule files extracted from CLAUDE.md (preamble, security, pr-hygiene, git, coding, testing, collaboration)
- `scripts/build.py` — transforms canonical sources into Cursor-specific dist artifacts
- `install.sh` — POSIX install script (macOS + Linux) with `--harness`, `--type`, `--link`, `--dry-run`, `--uninstall`
- `install.ps1` — Windows PowerShell install script with equivalent flags
