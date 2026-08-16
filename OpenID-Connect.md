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

`openid`, `membership`, `profile`, and `email` are required for the normal login
and account lifecycle. `address` and `phone` are needed only when their matching
profile storage options are enabled.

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

## HTTPS and reverse proxies

OIDC login requires the browser-facing site to use HTTPS. The plugin sets a
secure, host-only cookie for OIDC request state, so a plain HTTP request cannot
start an OIDC login.

### Preferred configuration: teach WordPress about HTTPS

When TLS terminates at a reverse proxy, WordPress may receive an internal HTTP
request even though the visitor used HTTPS. Configure `wp-config.php` before
`require_once ABSPATH . 'wp-settings.php';` to trust the forwarded scheme only
from the proxy that directly connects to PHP:

```php
$trusted_proxy_ips = array( '172.18.0.2' );
$remote_address    = $_SERVER['REMOTE_ADDR'] ?? '';
$forwarded_proto   = $_SERVER['HTTP_X_FORWARDED_PROTO'] ?? '';

if (
	in_array( $remote_address, $trusted_proxy_ips, true )
	&& 'https' === strtolower( trim( $forwarded_proto ) )
) {
	$_SERVER['HTTPS'] = 'on';
}
```

Replace `172.18.0.2` with the IP address of the proxy that makes the direct
connection to the WordPress or PHP container. This is usually the last trusted
proxy in the chain, not automatically the public server's IP address.

This is the preferred configuration because WordPress then also creates secure
core cookies and generates HTTPS URLs correctly.

### Plugin-only fallback

When changing `wp-config.php` is not possible, the current development branch
also supports an explicit plugin allowlist:

```php
define( 'SCOUTING_OIDC_TRUSTED_PROXY_IPS', array( '172.18.0.2' ) );
```

This lets the plugin treat a request as secure only when both conditions hold:

1. `REMOTE_ADDR` exactly matches an allowed proxy IP address.
2. That trusted proxy supplied `X-Forwarded-Proto: https`.

This setting is introduced by `bugfix/reverse-proxy-oidc-login`; use it only
after deploying a release that includes that change. It does not by itself make
WordPress core recognize HTTPS, so use the preferred configuration whenever
possible.

### Proxy security requirements

Never trust `X-Forwarded-Proto` from arbitrary clients. The trusted proxy must:

* Remove any client-supplied forwarding headers before forwarding the request.
* Set `X-Forwarded-Proto` itself according to the browser-facing connection.
* Be the only component allowed to connect directly to the WordPress or PHP service.
* Have a stable, known address configured in the allowlist.

If no secure path is recognized, the plugin does not render a usable Scouting
login option. The normal WordPress username/password form remains available as
an administrator recovery path.
