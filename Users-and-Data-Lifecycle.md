# Users, Privacy and Data Lifecycle

This page describes how Scouting OpenID Connect creates local WordPress users,
which data it stores, and what administrators should consider for privacy,
retention, and removal.

It is technical documentation, not legal advice. The site owner remains
responsible for determining the lawful basis, privacy notice, retention policy,
access controls, and processor arrangements that apply to the site.

## Local account identity

For an account created through Scouting OpenID Connect, the plugin uses:

| Local value | Source | Purpose |
| --- | --- | --- |
| WordPress username | SOL `member_id` | Stable local login identifier. |
| WordPress email address | UserInfo `email` | Standard WordPress account email. |
| `scouting_oidc_subject` user metadata | OIDC `sub` | Binds the local account to the provider identity. |
| `scouting_oidc_user` user metadata | Plugin value | Marks an account as an OIDC-created account. |
| `scouting_oidc_sol_url` user metadata | UserInfo profile URL | Enables the **View in SOL** action in the WordPress Users list. |

The subject binding prevents a different provider identity from taking over a
local account with the same member ID. Do not change `scouting_oidc_subject`
directly in the database or user metadata editor; investigate the account
binding before correcting an access problem.

## Profile data

The plugin updates normal WordPress profile fields on successful OIDC login:

* `first_name`
* `last_name`
* `nickname`
* `display_name`
* `locale`
* `show_admin_bar_front`

The display-name setting determines whether the full name, first name, or last
name is used. The plugin retrieves claims from the provider UserInfo endpoint
after validating the ID token and matching both `sub` values.

## Optional personal data

The following data is stored only when its matching general setting is enabled.
The relevant provider scope must also be configured.

| Feature | Required scope | Stored metadata |
| --- | --- | --- |
| Birthdate | `profile` | `scouting_oidc_birthdate` |
| Gender | `profile` | `scouting_oidc_gender` |
| Phone number | `phone` | `scouting_oidc_phone_number`, `scouting_oidc_phone_number_verified` |
| Address | `address` | `scouting_oidc_street`, `scouting_oidc_house_number`, `scouting_oidc_postal_code`, `scouting_oidc_locality`, `scouting_oidc_country_code` |

Review these options regularly and enable only claims that the site genuinely
needs. Profile fields displayed by the plugin are read-only because the provider
is the source of those values.

## WooCommerce synchronization

When WooCommerce is installed and **Use WooCommerce phone number and address
fields** is enabled, the plugin mirrors enabled data into WooCommerce customer
metadata:

* First and last name: billing and shipping names.
* Phone number: billing and shipping phone fields.
* Address: billing and shipping address, postcode, city, and country fields.

This duplicates personal data outside the plugin-specific metadata. Disabling
the setting stops future synchronization; it does not remove values already
written to WooCommerce fields. Include those fields in the site's retention and
erasure process.

## Email conflicts and mail delivery

If automatic account creation finds an existing WordPress email address, the
configured duplicate-email policy either stops creation or creates a local
plus-addressed email such as `name+SOL_ID@example.org`. The plugin normalizes
outgoing WordPress mail addressed to a known SOL plus alias so it reaches the
base email address.

This is an account-conflict mechanism, not a replacement for an account
ownership policy. Review the existing account and its identity binding before
manually merging or deleting accounts.

## Logging and retention

Plugin logs are kept in a database table and may include user IDs, SOL member
IDs, timestamps, component names, severity, and operational messages. Debug
entries are stored only when debug logging is enabled. When `WP_DEBUG` is
enabled, plugin logs may also be mirrored to the WordPress or PHP error log.

The default log retention period is 30 days. Administrators can set it between
1 and 3650 days in **Scouting OIDC > Settings**. Daily WordPress cron cleanup
removes expired log entries. See [[Operations and Troubleshooting]] for
monitoring and recovery of the cleanup schedule.

## Deactivation and uninstall

Deactivating the plugin clears its scheduled daily log-cleanup event. It does
not remove the plugin's settings, log table, OIDC user metadata, WooCommerce
metadata, or WordPress users.

Uninstalling the plugin removes:

* Plugin options, including OIDC credentials and logging settings.
* Plugin discovery, JWKS, and session transients.
* Plugin-specific OIDC user metadata.
* The plugin log table.

Uninstalling does **not** remove the underlying WordPress user accounts, their
core WordPress profile fields, or values previously copied to WooCommerce
billing and shipping fields. Back up the database first and include these
remaining records in any required manual erasure process.

## Data subject and offboarding requests

Use the site's established WordPress privacy and account-management procedures.
Before deleting a user, identify related commerce records, editorial ownership,
and audit obligations. When the plugin log table's foreign-key relationship is
available, deleting a WordPress user also removes associated log entries.

For access issues, do not solve a subject-binding mismatch by modifying metadata
blindly. Follow [Account Management and Authorization](Account-Management-and-Authorization)
to preserve the identity boundary.
