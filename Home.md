# Scouting OpenID Connect

Scouting OpenID Connect connects a WordPress site to the Scouting Nederland
identity provider. Members can sign in with their Scouts Online account instead
of needing a separate WordPress password.

The plugin is designed for WordPress administrators who configure the connection
and for developers who operate the site around it. It supports secure OpenID
Connect authorization-code login, user provisioning, optional profile fields,
shortcodes, operational logging, and Site Health checks.

This wiki describes **2.7.0** (2 November 2026), including SOL role mapping,
the Role Explorer, and WooCommerce SOL Access. See the
[release changelog](https://github.com/scouting-nl/scouting-openid-connect/blob/main/CHANGELOG.md)
for release notes.

## Start here

| I want to... | Read... |
| --- | --- |
| Understand what the plugin does and what it needs | [[Introduction]] |
| Install the plugin on a WordPress site | [[Installation]] |
| Register and configure a Scouts Online connection | [[Configuration]] |
| Put a login button or link on a page | [[Shortcodes]] |
| Understand the login flow, HTTPS, and reverse proxies | [[OpenID Connect]] |
| Diagnose a failed login or maintain logs | [[Operations and Troubleshooting]] |
| Manage local accounts and personal data | [Users, Privacy and Data Lifecycle](Users-and-Data-Lifecycle) |
| Manage provisioning, roles, and offboarding | [Account Management and Authorization](Account-Management-and-Authorization) |
| Configure SOL role rules or inspect assignments | [SOL Roles and Mapping](SOL-Roles-and-Mapping) |
| Restrict WooCommerce product ordering | [WooCommerce SOL Access](WooCommerce-SOL-Access) |
| Plan a migration, backup, or recovery | [Migration, Backup and Recovery](Migration-Backup-and-Recovery) |
| Extend the plugin in custom code | [Developer Integration](Developer-Integration) |
| Check supported behavior and limitations | [FAQ and Known Limitations](FAQ-and-Known-Limitations) |
| Work on the plugin code | [[Architecture]] |

## Quick setup

1. Confirm the site is publicly available over HTTPS.
2. Install and activate the plugin.
3. Create a managed website connection in Scouts Online.
4. Register the exact WordPress home URL as both the redirect URI and post-logout redirect URI.
5. Copy the Client ID, Client Secret, and scopes into **Scouting OIDC > Settings**.
6. Sign out and test the **Login with Scouts Online** button on `wp-login.php`.

For a site behind a load balancer or reverse proxy, read the
[HTTPS and reverse proxy section](OpenID-Connect#https-and-reverse-proxies)
before testing login.

## Documentation map

* [[Introduction]] explains the plugin's purpose, requirements, terminology, and capabilities.
* [[Architecture]] describes the WordPress integration points, OIDC flow, session design, and user lifecycle.
* [[Installation]] covers installing, activating, upgrading, and verifying the plugin.
* [[Configuration]] is the administrator's configuration reference.
* [[Shortcodes]] documents every public shortcode and attribute.
* [[OpenID Connect]] explains the protocol integration, requested claims, token validation, logout, and proxy setup.
* [[Operations and Troubleshooting]] covers Site Health, logging, cron maintenance, and common recovery paths.
* [Users, Privacy and Data Lifecycle](Users-and-Data-Lifecycle) explains stored claims, WooCommerce synchronization, retention, and uninstall behavior.
* [Account Management and Authorization](Account-Management-and-Authorization) describes provisioning, WordPress roles, account binding, and offboarding.
* [SOL Roles and Mapping](SOL-Roles-and-Mapping) covers the optional `roles` scope, synchronization, the Role Explorer, ordered rules, and user testing.
* [WooCommerce SOL Access](WooCommerce-SOL-Access) explains product restrictions, descendant matching, combined conditions, and deny precedence.
* [Migration, Backup and Recovery](Migration-Backup-and-Recovery) provides deployment and recovery runbooks.
* [Developer Integration](Developer-Integration) documents stable plugin actions for custom integrations.
* [FAQ and Known Limitations](FAQ-and-Known-Limitations) answers common questions and names unsupported behavior.

## Support and security

Use the project's [issue tracker](https://github.com/scouting-nl/scouting-openid-connect/issues)
for plugin bugs, the [documentation report form](https://github.com/scouting-nl/scouting-openid-connect/issues/new?template=documentation.yml)
for incorrect wiki instructions, and the [translation report form](https://github.com/scouting-nl/scouting-openid-connect/issues/new?template=translation.yml)
for missing or incorrect plugin translations. Use
[Discussions](https://github.com/scouting-nl/scouting-openid-connect/discussions)
for support and feature ideas. Do not report security vulnerabilities publicly;
follow the repository's security policy instead.

[Back to top](#scouting-openid-connect)
