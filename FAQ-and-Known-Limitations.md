# FAQ and Known Limitations

## Can people still use the normal WordPress login form?

Yes. The plugin adds a Scouting login option; it does not remove the ordinary
WordPress username/password form. When OIDC is not configured or a secure OIDC
session cannot be started, the Scouting option is not usable and the normal form
remains the recovery path.

## How long does a Scouting login last?

14 days by default, the same as **Remember Me** in WordPress. Since 2.7.2, the
login can be renewed automatically while someone keeps visiting the site, up to
30 days after their last SOL login. Select **Refresh Token** for the managed
website connection to use this. See
[Session refresh](OpenID-Connect#session-refresh).

## When are profile data and SOL roles updated?

At every SOL login. With refresh tokens, also on the first visit after 24 hours.
Changes in Scouts Online are not known to the site before then.

## Does the plugin import Scouts Online roles into WordPress roles?

Yes, since 2.7.0. Enable the optional `roles` scope and configure **Scouting OIDC >
SOL Role Mapping**. Every matching allow rule contributes a WordPress role;
any matching deny blocks OIDC login. Other independently managed roles are
retained. New unmatched users receive the WordPress default role. Plugin Settings
can optionally add the default role alongside mapped roles for new and existing
users; this is disabled by default. Existing unmatched users receive no replacement role.
See [SOL Roles and Mapping](SOL-Roles-and-Mapping).

## Why is the SOL Role Explorer empty?

Select an organization and select **Filter** first. Unit and role filters are
optional. If no choices or assignments are available, configure the `roles`
scope on both sides and complete a fresh OIDC login with the relevant user.
The Explorer shows stored synchronized data, not a live SOL directory.

## Do multiple SOL roles give a user multiple mapped WordPress roles?

Yes. All matching allow rules contribute roles, with duplicates assigned once.
All conditions within each rule must match the same active assignment. Any
matching deny blocks login. At a successful OIDC login or session refresh, obsolete
plugin-granted roles are removed and independently assigned roles are preserved. User profiles
show both categories and allow authorized administrators to edit multiple manual roles.

## Can one mapping rule select multiple organizations, units, or SOL roles?

Yes. Choose multiple values and **Is one of** or **Is not one of** per condition.
All populated conditions must match the same active assignment; values within
a condition are alternatives. Exclusions do not assert that a user has no such
assignments elsewhere. Use an explicit deny rule for that policy. See
[SOL Roles and Mapping](SOL-Roles-and-Mapping#multiple-values-and-exclusions).

## Can I restrict WooCommerce ordering to regional members, not their groups?

Yes. Select the region under the product's allowed SOL organizations and clear
**Include descendant organisations** in the allow section. To require a role as
well, populate the role field and enable **Require both organisation and role**.
Review deny rules separately: any matching deny takes precedence.
See [WooCommerce SOL Access](WooCommerce-SOL-Access).

## Can customers bypass product restrictions by logging out?

A guest cannot satisfy an organization/role allow rule, but deny-only rules do
not identify logged-out customers. Enable **Require SOL sign-in** in the
product's **SOL Access** tab to block guests and non-SOL accounts. Alternatively,
enable the global requirement under **WooCommerce > Settings > Products** for
all products. Both switches are off by default. Cart items are revalidated after
logout, so they cannot be checked out as a guest when sign-in is required.

## Can other plugins use the SOL roles of a member?

Yes, since 2.7.2. Other plugins and themes can check whether a user has a SOL
role, or a role in an organization or unit, and can respond when the roles are
updated. This needs the `roles` scope. See
[Developer Integration](Developer-Integration#functions).

## Can I use a two-factor plugin?

Yes, with version 2.7.2 or later. This was tested with
[Two-Factor](https://wordpress.org/plugins/two-factor/) 0.17.0. Members who use
it also enter their code after signing in with SOL. Two-Factor then starts its
own WordPress login, which differs from a normal SOL login:

* Members go to their WordPress profile or the dashboard, not to the page set for after login.
* The login lasts at most 2 days instead of 14, and can end when the browser is closed.
* The login is not renewed automatically. Profile data and SOL roles are updated at the next login.
* Logging out more than an hour after the login ends only the WordPress session, not the SOL session.

## Can parents or guardians sign in?

Not currently. The Parents/guardians scope is not supported by the active login
flow.

## Why is the Scouting login button missing?

The button is rendered when the Client ID and Client Secret are configured and
the standard WordPress `login_form` hook runs. A custom login page or another
plugin can replace that form. HTTPS and provider errors normally occur only
after the visible button is activated. Follow [Login button is missing or login
fails](Operations-and-Troubleshooting#login-button-is-missing-or-login-fails).

## Can I use HTTP between a reverse proxy and WordPress?

Yes. An internal HTTP hop is acceptable with any TLS-terminating reverse proxy,
load balancer, ingress controller, or web-server proxy when the visitor-facing
connection is HTTPS and WordPress safely recognizes that external HTTPS
connection. The plugin uses WordPress' `is_ssl()` result and does not require a
plugin-specific proxy IP or hostname setting. Many container images, including
the official Docker WordPress images, already translate a trusted
`X-Forwarded-Proto: https` header into WordPress HTTPS detection. See [HTTPS and
reverse proxies](OpenID-Connect#https-and-reverse-proxies).

## Why must the redirect URI include the trailing slash?

The plugin builds its redirect URI from the WordPress home URL and normalizes it
with a trailing slash. The managed website connection must register the exact
same URL. A mismatch in scheme, host, path, port, or trailing slash can prevent
the provider from completing login.

## What happens when a member's email is already used by another account?

The configured duplicate-email policy either rejects the conflict or gives the
OIDC account a local plus-addressed email. The plugin normalizes outgoing mail
for known plus-addressed OIDC aliases. See [Account Management and Authorization](Account-Management-and-Authorization#duplicate-email-policy).

## Does uninstall remove all user data?

No. Uninstall removes plugin settings, OIDC-specific user metadata, transients,
the log and SOL role tables, and product organization/role restrictions including
their matching-mode settings.
It revokes roles positively tracked as added by the plugin, but preserves
pre-existing or independently assigned roles.
It does not remove WordPress user accounts, independently assigned WordPress roles, core
profile fields, or previously synchronized WooCommerce customer data. See [Users, Privacy
and Data Lifecycle](Users-and-Data-Lifecycle#deactivation-and-uninstall).

## Where should I report a security issue?

Do not open a public issue. Follow the repository's [security policy](https://github.com/Scouting-nl/scouting-openid-connect/security/policy)
and do not include secrets, tokens, session cookies, or personal data in public
messages.
