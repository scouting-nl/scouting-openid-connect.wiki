# Developer Integration

This page documents the hooks and functions that other plugins and themes can
use. Build integrations on these rather than editing plugin files or relying on
private classes, options, transient names, or user metadata implementation
details.

## Hooks

The plugin offers actions and no filters:

| Action | When it fires | Parameters |
| --- | --- | --- |
| `scouting_oidc_user_register` | After a new WordPress account is created at a SOL sign-in, before the plugin saves its profile data and roles. | `int $user_id`, `string $sol_id`, `string $email` |
| `scouting_oidc_roles_synchronized` | At every SOL sign-in and every session refresh, after the SOL roles are saved and the role mapping is applied. | `string $user_login`, `WP_User $user`, `array $role_assignments`, `string $context` |
| `scouting_oidc_wp_login` | After a SOL sign-in, when the user is logged in and before the login redirect. | `string $user_login`, `WP_User $user` |

### Order

At a SOL sign-in, the actions fire in this order:

1. `scouting_oidc_user_register`, only for a new account
2. `scouting_oidc_roles_synchronized`, only when the `roles` scope is enabled
3. `wp_login` from WordPress
4. `scouting_oidc_wp_login`

A [session refresh](OpenID-Connect#session-refresh) only fires
`scouting_oidc_roles_synchronized`. When a role-mapping rule denies access, the
login actions do not fire.

The plugin's login and logout redirects run after the `wp_login` and `wp_logout`
actions of other plugins.

In 2.7.1 and earlier, `scouting_oidc_wp_login` did not fire when a login redirect
was used, and `scouting_oidc_roles_synchronized` did not exist.

### WordPress actions

These WordPress actions also cover changes made by the plugin:

* `wp_login` fires for SOL sign-ins and for password sign-ins. Use
  `scouting_oidc_wp_login` for SOL sign-ins only.
* `profile_update` fires when a sign-in or session refresh saves the name or email
  address.

## Functions

All functions except `scouting_oidc_is_sol_user()` need the `roles` scope. They
use the role data that SOL sent at the last sign-in or session refresh, and only
active roles count.

| Function | Result |
| --- | --- |
| `scouting_oidc_is_sol_user( $user_id )` | Whether the account is linked to SOL |
| `scouting_oidc_get_role_assignments( $user_id )` | The roles of the user with their organisation, organisation unit and dates, or a `WP_Error` when there is no SOL role data for the user |
| `scouting_oidc_get_role_ids( $user_id )` | The SOL role IDs of the user, or a `WP_Error` when there is no SOL role data for the user |
| `scouting_oidc_user_has_role( $role_ids, $user_id )` | Whether the user has one of the roles |
| `scouting_oidc_user_has_unit( $unit_ids, $user_id )` | Whether the user has a role in one of the organisation units |
| `scouting_oidc_user_has_organisation( $organisation_ids, $user_id, $include_parents )` | Whether the user has a role in one of the organisations |

* Call the functions from the `init` action or later.
* They are not available in 2.7.1 and earlier, so check with `function_exists()`
  first, as in the example below.
* Without `$user_id`, they check the current user.
* The checks accept one ID or an array of IDs. They return `false` when there is
  no SOL role data for the user.
* `scouting_oidc_get_role_assignments()` returns a list with the
  [fields listed below](#respond-to-updated-roles), without `parents_known`.
* Organisation IDs are text with six digits, such as `'001234'`.
* Set `$include_parents` to `true` to also match parent organisations, such as
  the region. The default is `false`.

Administrators can find the IDs in the
[SOL Role Explorer](SOL-Roles-and-Mapping#browse-the-sol-role-explorer).

```php
if ( function_exists( 'scouting_oidc_user_has_unit' ) && scouting_oidc_user_has_unit( 12345 ) ) {
	// The current user has a role in this unit.
}
```

## Respond to updated roles

Use this action to copy the SOL roles of a user to another system. It also fires
when the roles are the same as before. For users who already signed in before
your plugin was added, call `scouting_oidc_get_role_assignments()` once.

```php
add_action(
	'scouting_oidc_roles_synchronized',
	function ( string $user_login, WP_User $user, array $role_assignments, string $context ): void {
		if ( ! $role_assignments['available'] ) {
			return;
		}

		foreach ( $role_assignments['role_assignments'] as $role_assignment ) {
			// Use $role_assignment['role']['id'] and the other fields here.
		}
	},
	10,
	4
);
```

`$context` is `login` or `refresh`. `available` is `false` when SOL did not send
role data at sign-in. This does not mean that the user has no roles.

Each role assignment has these fields:

| Field | Contents |
| --- | --- |
| `organisation` | `id`, `name`, `parents_known`, and `parents` with the `id` and `name` of each direct parent |
| `organisation_unit` | `id`, `name`, `type`, `game_section_type`, `category`, `nature` |
| `role` | `id`, `name`, `type`, `member_type`, `category` |
| `start_date`, `end_date` | Date and time in UTC. `end_date` is `null` when there is no end date. |

At sign-in the user is not logged in yet, so use `$user` and not the current
user. The action also fires when a role-mapping rule denies access, so it does
not prove that the user can use the site.

## Register a new OIDC user

Use this action to initialize site-specific data for a newly created, verified
OIDC user.

```php
add_action(
	'scouting_oidc_user_register',
	function ( int $user_id, string $sol_id, string $email ): void {
		// Initialize only application-specific user data here.
	},
	10,
	3
);
```

Do not use this hook to overwrite the plugin's identity-binding metadata. The
plugin completes that metadata update immediately after this action fires.

## Respond to a verified OIDC login

Use this action for behavior that must occur only after an OIDC user is fully
authenticated in WordPress.

```php
add_action(
	'scouting_oidc_wp_login',
	function ( string $user_login, WP_User $user ): void {
		// Run site-specific post-login work for this verified OIDC user.
	},
	10,
	2
);
```

Another plugin can end the request in `wp_login`, for example with its own
redirect. Do not rely on this action for mandatory access enforcement.

Use the fully qualified `\WP_User` type in namespaced code, or import it with a
`use WP_User;` declaration.

## Role assignment guidance

Since 2.7.0, the plugin maps synchronized SOL assignments to all matching
WordPress roles before setting the authentication cookie and firing login
actions. Prefer the built-in [SOL role mapping](SOL-Roles-and-Mapping) for this
use case rather than duplicating it in an integration.

The `scouting_oidc_user_register` action runs before role synchronization and
mapping, so it must not assume either has completed. New OIDC accounts are
created without an initial role; mapping or the unmatched-user default is
assigned afterward. Custom role reconciliation after login needs a trustworthy
entitlement source and must avoid managing the same roles the plugin tracks.
A role independently added by an integration is not automatically revoked by
changing the mapped roles.

Avoid role changes based only on an email address, display name, or URL request
parameter. Apply least privilege, log administrative role changes appropriately,
and ensure a failure in optional integration code cannot bypass the plugin's
OIDC validation or leave an unintended role assignment behind.

SOL roles are personal data. Only store or share them in another system when that
is needed, and remove them there when the user is deleted.

## Compatibility boundaries

The plugin's current public extension points are the actions and functions listed
above. The following are implementation details and should not be treated as
stable APIs:

* `scouting_oidc_*` option names.
* OIDC session-cookie and transient-key formats.
* Private classes, methods, and login-flow internals.
* Database table schemas other than through supported administrator interfaces.

If a needed integration requires a new hook or filter, open an issue with the
use case, expected data, lifecycle timing, and security considerations.

## Testing an integration

1. Use a non-production WordPress environment and an authorized test connection.
2. Test new-account creation and repeat login separately.
3. Test a normal WordPress login to verify the integration is limited to OIDC when intended.
4. Test a failed provider login to ensure the extension does not run early.
5. Test logout, account binding errors, and duplicate-email behavior where relevant.
6. Test a user without SOL role data and a user whose SOL role has ended.
7. Do not log or expose Client Secrets, authorization codes, access tokens, refresh tokens, ID tokens, or session cookies.
