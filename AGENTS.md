# AGENTS.md

Main guide for AI coding agents working on **WP Junior Custom Role**.

## Project in one line

A tiny WordPress plugin that adds a custom **Reporter** user role: reporters can write, edit and delete their own posts and upload files, but cannot publish (their posts go to Pending review for an editor or admin).

## Read first

- [docs/analysis.md](docs/analysis.md): what it does, quality notes, known issues.
- [docs/architecture.md](docs/architecture.md): how the role is created, hooks, capabilities.
- [docs/structure.md](docs/structure.md): full file map.
- [docs/tasks/index.md](docs/tasks/index.md) and [docs/plans/index.md](docs/plans/index.md): open work.

Do not read `docs/logs/` by default (see below).

## How to run

Copy the folder to `wp-content/plugins/wp-junior-custom-role/`, activate **WP Junior Custom Role** in **Plugins**, then go to **Users > Add New** and pick the **Reporter** role. Full steps are in [README.md](README.md).

## Rules

- The live code is all in `boot.php`: plugin header, `ABSPATH` guard, and `wp_junior_custom_role_add_reporter_role()` on the `init` hook.
- `Backend/CreateReporterRole.php` and the Composer/autoload block in `boot.php` are **commented out** (an earlier class-based version that worked locally but not on the live site). Do not re-enable it without testing on a real site; see Known issues in README.
- The capability list lives in one array in `boot.php`. If you change it, the role is rewritten once on the next request (the function compares the stored capabilities with the array).
- Prefix every new global function, constant or option with `wp_junior_custom_role_` / `WPJCR_` to avoid clashes with other plugins.
- `vendor/` is a committed Composer autoloader (PSR-4 `Backend\` → `Backend/`). It is not loaded right now. If you add a class and turn autoloading back on, run `composer dump-autoload` and commit `vendor/`.
- No automated tests. Test by hand on a WordPress site: activate, create a Reporter user, log in as them, write a post, check that only "Submit for Review" shows, upload an image.
- Do not rewrite git history or force-push. Write docs and code comments in English.

## Docs, tasks, plans and logs (the release-log convention)

The owner uses the same convention in all their projects:

- `docs/tasks/` holds one file per task plus `docs/tasks/index.md`. Prepare frontend and backend tasks before starting work.
- `docs/plans/` holds larger designs, linked from `docs/plans/index.md` and from the tasks they create.
- When a task is finished it becomes a **log**: `docs/logs/YYYY-MM-DD-slug.md` (what was done, files, result, open issues), with a row added to `docs/logs/index.md`. Together the logs are the project's release log.
- Log files and the logs index start with a **"do not read unless needed"** header.

Why: tasks and plans keep the next agent focused on what is open; the logs keep a full history of what changed and why without anyone having to dig through git; and the "do not read" header stops agents from loading old logs into context on every run, which saves tokens. Open a log only when the index or a task points to it.

Future agents must keep this going: every finished task gets a log and an index row. Use the skill in [skills/task-log-manage/SKILL.md](skills/task-log-manage/SKILL.md).
