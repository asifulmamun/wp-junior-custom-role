# Architecture

## Load order

1. WordPress loads `boot.php` (the file with the plugin header).
2. If `ABSPATH` is not defined (file opened directly in a browser), the script exits.
3. `boot.php` registers `wp_junior_custom_role_add_reporter_role()` on the `init` action.

## Role creation (`init`)

`wp_junior_custom_role_add_reporter_role()`:

1. Builds the capability array (see table).
2. `get_role('reporter')`: if the role exists and its stored capabilities equal the array, it returns without touching the database.
3. Otherwise `remove_role('reporter')` then `add_role('reporter', 'Reporter', $capabilities)`. Users who already have the `reporter` role keep it, because WordPress stores the role slug on the user, not the role object.

| Capability | Value | Meaning |
|---|---|---|
| `read` | true | Access wp-admin dashboard and profile |
| `edit_posts` | true | Create posts and edit own unpublished posts |
| `delete_posts` | true | Delete own unpublished posts |
| `publish_posts` | false | Cannot publish; posts go to Pending |
| `edit_published_posts` | false | Cannot edit after publish |
| `delete_published_posts` | false | Cannot delete after publish |
| `upload_files` | true | Use the Media Library |

Roles are stored in the `wp_user_roles` option (`{prefix}user_roles`).

## Inactive code

- `Backend/CreateReporterRole.php`: fully commented-out class `Backend\CreateReporterRole` with static `add_reporter_role()`, `remove_reporter_role()` and `init()`. Its `init()` called `register_deactivation_hook(__FILE__, …)` from inside the class file, which points at the wrong file (the hook must use the main plugin file), so the removal on deactivation would never have fired.
- `boot.php` top block (commented out): `ABSPATH` guard, `PLUGIN_DIR`/`FILE_DIR` constants, Composer autoload, activation/deactivation hooks that only flush rewrite rules, and `Reporter::init()`.
- `vendor/`: Composer-generated autoloader for `Backend\`.
