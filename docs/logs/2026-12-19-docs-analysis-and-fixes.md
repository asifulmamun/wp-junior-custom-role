> Do not read unless needed. This is a finished-work log; open it only when the logs index or a task points here.

# 2026-12-19: docs, analysis and safe fixes

## Done

- Analysed the plugin (`boot.php`, commented-out `Backend/CreateReporterRole.php`, committed `vendor/`) and the git history.
- Added `docs/analysis.md`, `docs/architecture.md`, `docs/structure.md`, `docs/tasks/`, `docs/plans/`, `docs/logs/`.
- Added `AGENTS.md` (main agent file, with the task/plan/log convention and why), `CLAUDE.md` (links to AGENTS.md), `skills/task-log-manage/SKILL.md`.
- Added `README.md`: what it is, who/when, install and run steps, changelog of fixes, known issues.
- Code fixes in commit 55cef55 (no feature change):
  - exit when `boot.php` is opened directly (no `ABSPATH`)
  - only remove/re-add the `reporter` role when it is missing or its capabilities differ (was two database writes on every request)
  - callback renamed to `wp_junior_custom_role_add_reporter_role` to avoid clashes

## Files changed

`boot.php`, plus the docs files above.

## Result

`php -l` passes. Role logic run with stubbed WordPress functions: five `init` calls make one write; a changed capability is restored on the next call. Not tested on a live WordPress site.

## Open issues

See "Known issues / security notes" in README.md (role left behind on deactivation, commented-out class version, unused `vendor/`).
