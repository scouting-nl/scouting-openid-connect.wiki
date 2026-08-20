# Operations and Troubleshooting

Use this page after installation to monitor the connection, maintain logs, and
recover from common deployment problems.

## Site Health

Open **Tools > Site Health** in WordPress. The plugin adds checks for:

| Check | What it verifies |
| --- | --- |
| Runtime | HTTPS and the PHP functions needed for secure sessions and ID token validation. |
| Configuration | Client ID and Client Secret are stored. |
| Scopes | Required scopes exist and enabled profile features have their required scopes. |
| Provider | Discovery, required endpoints, PKCE S256 support, and signing keys are usable. |
| Login redirect | The selected redirect mode and custom URL are valid. |
| Log storage | The log table and expected schema are available. |
| Log cleanup | A daily cleanup job is scheduled and not overdue. |

The **Info** tab provides a redacted **Scouting OpenID Connect** section for
support requests. It intentionally omits the Client Secret, raw user claims,
and log messages.

## Logging and retention

Open **Scouting OIDC > Logging** to view, filter, and export plugin log entries.
Only administrators with the `manage_options` capability can access or export
these logs.

Logs can contain personal data such as user IDs and SOL IDs. Configure the
retention period in **Scouting OIDC > Settings** and keep it no longer than your
operational and privacy requirements need. The default is 30 days; the allowed
range is 1 to 3650 days.

The plugin schedules daily cleanup. If WordPress cron is disabled, ensure an
external cron runner calls WordPress scheduled tasks. Site Health identifies an
overdue cleanup and provides an administrator action to run cleanup immediately.

## Login button is missing or login fails

If the **Login with Scouts Online** button is missing:

1. Confirm the Client ID and Client Secret are configured.
2. Confirm the normal `wp-login.php` form is being used and another plugin or custom login page is not replacing the `login_form` hook.
3. For a shortcode button, confirm the shortcode is rendered in content processed by WordPress shortcodes.

If the button is visible but login fails after it is activated:

1. Confirm WordPress recognizes the request as HTTPS.
2. For a reverse proxy or container platform, follow [HTTPS and reverse proxies](OpenID-Connect#https-and-reverse-proxies).
3. Check **Tools > Site Health** for provider, HTTPS, or scope errors.
4. Review **Scouting OIDC > Logging** for the timestamp of the failed attempt.

The regular WordPress login form remains available when the Scouting option
cannot start a secure session.

## Provider rejects the request

Most provider errors result from a mismatch between the managed website
connection and WordPress. Check:

* The redirect URI is the exact public WordPress home URL, including scheme and trailing slash.
* The post-logout redirect URI is also registered.
* The Client ID and Client Secret belong to the intended connection.
* `openid`, `membership`, `profile`, and `email` are allowed in Scouts Online and configured in WordPress.
* PKCE is enabled in the managed website connection.
* The requesting member belongs to an organization allowed by the connection.

## User cannot be created or signed in

Review the error shown on `wp-login.php` and the administrator log. Common
causes include:

| Symptom | Likely cause and action |
| --- | --- |
| SOL ID is missing | Add the `membership` scope at both the provider and WordPress. |
| Email is missing | Add the `email` scope at both the provider and WordPress. |
| Account is already linked to another identity | Do not change account metadata manually. Investigate the existing binding before granting access. |
| Email address is already in use | Adjust the duplicate-email policy or resolve the existing WordPress account according to your identity policy. |
| New user is not created | Enable **Allow new user accounts**, or create and correctly bind the intended local account through your controlled process. |

## Log storage or cleanup needs attention

If Site Health reports missing log storage, deactivate and reactivate the plugin
to recreate its log table. If cleanup is unscheduled or overdue, use the Site
Health action to run cleanup now, then investigate WordPress cron and loopback
request health.

## Escalation information

When requesting help, provide:

* The plugin version and WordPress version.
* The relevant Site Health result, preferably the redacted Info section.
* The approximate time of the failure and its visible error message.
* Whether the site is behind a proxy, without sharing secrets or session cookies.
* A redacted log export when support has asked for it.

Never include a Client Secret, authorization code, access token, ID token, or
session cookie in an issue, email, or chat message.
