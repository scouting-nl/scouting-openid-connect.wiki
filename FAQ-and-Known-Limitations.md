# FAQ and Known Limitations

## Can people still use the normal WordPress login form?

Yes. The plugin adds a Scouting login option; it does not remove the ordinary
WordPress username/password form. When OIDC is not configured or a secure OIDC
session cannot be started, the Scouting option is not usable and the normal form
remains the recovery path.

## Does the plugin import Scouts Online roles into WordPress roles?

No. The plugin authenticates the person through Scouts Online, but WordPress
roles and capabilities remain local. New OIDC users receive the site's default
WordPress role. See [[Account Management and Authorization]].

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

No. Uninstall removes plugin settings, OIDC-specific metadata, transients, and
the plugin log table. It does not remove WordPress user accounts, their core
profile fields, or previously synchronized WooCommerce data. See [Users, Privacy
and Data Lifecycle](Users-and-Data-Lifecycle#deactivation-and-uninstall).

## Where should I report a security issue?

Do not open a public issue. Follow the repository's [security policy](https://github.com/Scouting-nl/scouting-openid-connect/security/policy)
and do not include secrets, tokens, session cookies, or personal data in public
messages.
