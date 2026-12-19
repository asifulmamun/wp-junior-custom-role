# Analysis

## What it is

WordPress plugin "WP Junior Custom Role" (header version 1.0, GPL2) by Al Mamun (asifulmamun). It adds one custom user role, **Reporter**, for news or blog sites where contributors should write and upload media but an editor must approve before anything is published. Written on 27 August 2024; the repo was later merged with a copy from the `flevnex-dev` GitHub account on 3 November 2024 (no code change in that merge).

## Features

- Role `reporter` (display name "Reporter") with:
  - `read`, `edit_posts`, `delete_posts`, `upload_files`: allowed
  - `publish_posts`, `edit_published_posts`, `delete_published_posts`: denied
- Effect in wp-admin: a Reporter can create posts, edit/delete their own drafts and pending posts, and upload to the Media Library. The editor shows "Submit for Review" instead of "Publish". Once a post is published the Reporter can no longer edit or delete it.

## Stack

Plain PHP on WordPress hooks. A Composer PSR-4 autoloader (`Backend\` → `Backend/`) is committed in `vendor/` but is not loaded at present.

## History

1. `e5be9ba` (2024-08-27) "init with reporter role": class-based version, `Backend\CreateReporterRole` loaded through Composer autoload.
2. `682cb17` (2024-08-27) "locally working but live problem": the class version and autoload were commented out and replaced with one plain function in `boot.php`.
3. `6d0e0a4`, `3f902a1` (2024-11-03): merge commits via GitHub pull requests (asifulmamun ↔ flevnex-dev).

## Quality notes

- Very small and easy to read; all live logic is about 30 lines in `boot.php`.
- About half of the code is commented out (old class version). It is kept for reference.
- No uninstall/deactivation cleanup: the role stays in the database after the plugin is deactivated.
- No tests, no linting.

## Fixed on 2026-12-19 (commit 55cef55)

Direct-access guard, the role is no longer removed and re-added on every request, and the callback has a unique prefix. See README "Changelog — fixes applied".

## Known issues

See README "Known issues / security notes".
