# WP Junior Custom Role

A small WordPress plugin that adds a **Reporter** user role. Reporters can write posts, edit or delete their own unpublished posts and upload images, but they **cannot publish**: their posts go to *Pending Review* so an Editor or Administrator approves them first. Useful for news portals and multi-author blogs.

- **Author:** Al Mamun ([asifulmamun](https://github.com/asifulmamun))
- **Made:** 27 August 2024 (first commit and the working version the same day). Merged with a copy from the `flevnex-dev` account on 3 November 2024 (no code change).
- **Version:** 1.0, license GPL2

## What the Reporter role can do

| Capability | Reporter |
|---|---|
| Log in to wp-admin, edit own profile (`read`) | Yes |
| Create posts, edit own drafts and pending posts (`edit_posts`) | Yes |
| Delete own unpublished posts (`delete_posts`) | Yes |
| Upload to the Media Library (`upload_files`) | Yes |
| Publish posts (`publish_posts`) | No, uses "Submit for Review" |
| Edit or delete posts after they are published | No |

## Requirements

- WordPress 5.0 or newer (uses only `add_role`, `remove_role`, `get_role`)
- PHP 7.0 or newer
- No Composer or build step needed

## Install and run (step by step)

1. Download the code: **Code > Download ZIP** on GitHub, or
   ```bash
   git clone https://github.com/asifulmamun/wp-junior-custom-role.git
   ```
2. Copy the folder into your site's plugins folder so you get `wp-content/plugins/wp-junior-custom-role/boot.php`.
   (Or zip the folder and use **Plugins > Add New > Upload Plugin**.)
3. In wp-admin open **Plugins** and click **Activate** under **WP Junior Custom Role**.
4. Open **Users > Add New** (or edit an existing user) and choose **Reporter** in the **Role** dropdown. Save.
5. Log in as that user to check: write a post. The editor shows **Submit for Review** (not Publish), and **Media > Add New** works.
6. As an Editor/Admin, open **Posts > Pending**, review and publish.

To change what a Reporter can do, edit the `$capabilities` array in `boot.php`. The role updates by itself on the next page load.

## Project layout

See [docs/structure.md](docs/structure.md). All live code is in `boot.php`. `Backend/` and `vendor/` hold an older class-based version that is commented out.

For developers and AI agents: start with [AGENTS.md](AGENTS.md). Docs are in [docs/](docs/).

## History

### Changelog — fixes applied

| Date | Commit | Fix |
|---|---|---|
| 2026-12-19 | `55cef55` | `boot.php` now exits when opened directly (no `ABSPATH`), so it no longer throws a PHP fatal error that can reveal the server path. |
| 2026-12-19 | `55cef55` | The Reporter role was removed and re-added on **every page load** (two database writes per request). It is now only rewritten when it is missing or its capabilities differ. The role itself is unchanged. |
| 2026-12-19 | `55cef55` | Callback renamed from `add_reporter_role` to `wp_junior_custom_role_add_reporter_role` so it cannot clash with another plugin or theme function of the same name (which would cause a fatal error). |

### Known issues / security notes

- **Role stays after deactivation.** Deactivating or deleting the plugin does not remove the `reporter` role; users keep it. Remove it by hand (e.g. `wp role delete reporter` with WP-CLI) if needed. Not changed, because adding cleanup would change behaviour.
- **Old class version is commented out.** Commit `682cb17` ("locally working but live problem") disabled `Backend/CreateReporterRole.php` and the Composer autoload. One likely reason it failed: its `register_deactivation_hook(__FILE__, …)` ran from the class file instead of the main plugin file. The committed `vendor/` is currently unused.
- Reporters can see the **Comments** screen (it needs `edit_posts`) but cannot approve or delete comments. This is normal WordPress behaviour for the Contributor-like roles.
- No secrets, passwords or API keys were found in the code.
- No automated tests; fixes were checked with `php -l` and a stubbed run, not on a live site.

## License

GPL2, as stated in the plugin header.
