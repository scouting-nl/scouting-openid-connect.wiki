# OpenID Connect

This page documents the protocol behavior and deployment requirements of the
Scouting OpenID Connect integration.

## Provider and flow

The plugin uses the Scouting Nederland issuer:

```text
https://login.scouting.nl
```

It retrieves the provider discovery document from the issuer's
`.well-known/openid-configuration` endpoint and uses the discovered authorization,
token, UserInfo, signing-key, and logout endpoints.

The login flow is Authorization Code Flow with PKCE using the `S256` challenge
method. The provider must advertise `S256` support. Each authorization request
includes a random state value, nonce, PKCE verifier, and PKCE challenge.

When the managed website connection issues refresh tokens, the plugin also uses
the refresh token grant. See [Session refresh](#session-refresh).

## Redirect and logout URIs

The plugin uses the WordPress home URL with a trailing slash as its redirect
URI. Register the exact same public URL in the managed website connection:

```text
https://example.org/
```

Register the post-logout redirect URI there too. Differences in scheme, host,
path, port, or trailing slash can cause the provider to reject the login or
logout request.

## Scopes and claims

The plugin supports these scopes:

| Scope | Claims and behavior |
| --- | --- |
| `openid` | Enables OpenID Connect authentication. |
| `membership` | Provides the SOL member ID used as the local username. |
| `profile` | Provides name, locale, profile URL, birthdate, and gender information. |
| `email` | Provides the email address for the WordPress account. |
| `address` | Provides optional address data. |
| `phone` | Provides optional phone data. |
| `roles` | Provides organizations, units, role definitions, and dated user assignments for local authorization. |

`openid`, `membership`, `profile`, and `email` are required for the normal login
and account lifecycle. `address` and `phone` are needed only when their matching
profile storage options are enabled.

The optional `roles` scope powers [SOL role mapping](SOL-Roles-and-Mapping) and
[WooCommerce SOL Access](WooCommerce-SOL-Access). Role data is synchronized from
validated UserInfo during OIDC login and [session refresh](#session-refresh).
Removing the scope does not clear
previously stored assignments, but immediately makes them unavailable for
authorization. Complete a fresh successful OIDC login after restoring the scope
to make synchronized assignments available again.

## ID token and UserInfo validation

Before a user is signed in, the plugin:

1. Requires an ID token with exactly three JWT segments and an `RS256` algorithm.
2. Finds the signing certificate for the token `kid` in the provider JWKS and verifies the signature.
3. Verifies the issuer, audience, expiry, issued-at time, subject, and nonce.
4. Calls the discovered UserInfo endpoint using the access token.
5. Requires the UserInfo `sub` to match the validated ID token subject.
6. Clears one-time authorization values and rotates the OIDC session identifier after successful login.

The discovery document and JWKS are cached for one hour. See [[Architecture]]
for a broader view of the flow.

## Logout

On WordPress logout, the plugin attempts to send the browser to the provider's
discovered end-session endpoint. It includes the stored ID token as an
`id_token_hint` when available. When no usable provider logout URL or ID token
is available, it falls back to the WordPress home URL.

**Since 2.7.2:** the plugin keeps the ID token for as long as the WordPress
session can last. Before, it was kept for one hour, so a later logout ended only
the WordPress session.

## Login duration and returning visitors

SOL login creates a persistent WordPress login, equivalent to **Remember Me**.
WordPress defaults to 14 days; other plugins or the `auth_cookie_expiration`
filter can change this. Closing the browser does not normally end that login.
The plugin's separate one-hour OIDC cookie and transients hold login-flow data;
they do not set the WordPress login lifetime.

Without refresh tokens, returning with a valid WordPress cookie does not fetch
fresh UserInfo or recheck provider-side access. Profile and SOL role
synchronization then happen only during the OIDC login flow. With refresh tokens,
they also happen during a session refresh.

### Session refresh

Available since **2.7.2**. To use it, select **Refresh Token** for the managed
website connection at [login.scouting.nl](https://login.scouting.nl/managed-websites).
No extra scope or WordPress setting is needed. Users who are already signed in
must sign out and back in once.

On the first normal page visit after 24 hours, the plugin then:

1. Uses the refresh token to retrieve fresh UserInfo, and checks that it belongs to the same SOL identity.
2. Synchronizes SOL assignments and applies role mapping when the `roles` scope is enabled.
3. Updates the same profile fields as a login, including WooCommerce fields when that synchronization is enabled.
4. Renews the WordPress login for its normal duration.

If the user's WordPress capabilities change, the page reloads once so that
WordPress checks access again. There is no background polling. Form submissions,
AJAX, REST, and cron requests do not start a refresh.

Renewal does not extend a login beyond 30 days after the last interactive SOL
login. This limit belongs to the plugin; SOL can reject a refresh token earlier.
A site that allows a longer login keeps its own duration. An expired WordPress
login cannot be restored with a refresh token.

| Situation | Result |
| --- | --- |
| SOL cannot be reached or sends unusable data, including missing or invalid role data | The login is not renewed, but continues until it expires. Assignments that were available stay in use. The plugin tries again on a visit after an hour. |
| SOL rejects the refresh token | The token is deleted and automatic renewal stops. The WordPress login continues until it expires; the user then signs in with SOL again. |
| The Client ID or the scopes in WordPress changed | The same as a rejected token. The old token is not sent to SOL. |
| A role-mapping rule denies access | The user's WordPress sessions end and plugin-managed roles are removed, as after a denied login. |

Refresh tokens are stored encrypted for one browser session. See
[SOL tokens](Users-and-Data-Lifecycle#sol-tokens).

## HTTPS and reverse proxies

OIDC login requires the browser-facing site to use HTTPS. The plugin sets a
secure, host-only cookie for OIDC request state, so a plain HTTP request cannot
start an OIDC login.

### Configure HTTPS in the WordPress runtime

The plugin uses WordPress' `is_ssl()` result. Configure the reverse proxy,
hosting platform, or container image so WordPress recognizes the browser-facing
HTTPS connection before it loads. This makes WordPress create secure core cookies
and generate HTTPS URLs as well as allowing the plugin to create its OIDC cookie.

For example, the official Docker WordPress images already set `HTTPS` when the
runtime receives `X-Forwarded-Proto: https`. No plugin-specific proxy IP or
hostname setting is required in that setup.

For another deployment platform, use its supported reverse-proxy integration or
the [WordPress reverse-proxy guidance](https://wordpress.org/support/article/administration-over-ssl/#using-a-reverse-proxy).
Verify the result through WordPress Site Health and by confirming that `is_ssl()`
is true for an externally HTTPS request.

### Proxy security requirements

Never trust `X-Forwarded-Proto` from arbitrary clients. The trusted proxy must:

* Remove any client-supplied forwarding headers before forwarding the request.
* Set `X-Forwarded-Proto` itself according to the browser-facing connection.
* Be the only component allowed to connect directly to the WordPress or PHP service.

This boundary belongs in the proxy and WordPress runtime configuration, not in
the plugin. The plugin relies on WordPress' resulting HTTPS decision.

If no secure path is recognized, the local Scouting login option may still be
visible, but activating it fails safely before redirecting to the provider. The
normal WordPress username/password form remains available as an administrator
recovery path.
