# Architecture

This page is for maintainers and operators who need to understand the plugin's
boundaries and the path a successful login takes.

## Main components

| Area | Responsibility |
| --- | --- |
| `Auth` | Renders the login option and handles the provider callback. |
| `OpenIDConnectClient` | Builds authorization requests, exchanges codes, validates tokens, retrieves UserInfo, and builds logout URLs. |
| `Session` | Stores short-lived OIDC request data in WordPress transients, keyed by a secure session cookie. |
| `User` | Creates, updates, binds, and signs in WordPress users. |
| `RolesDatabase` and `RolesSync` | Maintain five SOL graph tables and synchronize validated UserInfo role data. |
| `RolesAuthorization` | Evaluates active assignments against every login-mapping rule, then reconciles all plugin-managed WordPress roles; any matching deny blocks login. |
| `RolesAdmin` and `RolesExplorer` | Provide mapping rules, user previews, contextual help, and read-only assignment browsing. |
| `WooCommerceRestrictions` | Applies product allow/deny conditions to WooCommerce purchase and cart validation. |
| `Settings` | Registers OIDC and general administrator settings. |
| `SiteHealth` and `ProviderHealth` | Verify runtime, configuration, provider, redirect, logging, and cleanup readiness. |
| `Logging` and `CronJobs` | Store administrator-facing audit data and remove expired log rows daily. |

## Login flow

```mermaid
sequenceDiagram
    participant Browser
    participant WordPress
    participant SOL as Scouts Online

    Browser->>WordPress: Open login page or shortcode
    WordPress->>Browser: Render local OIDC login link
    Browser->>WordPress: Request local OIDC login action
    WordPress->>WordPress: Create secure session, state, nonce, and PKCE verifier
    WordPress->>SOL: Authorization request with PKCE S256
    SOL->>Browser: Authenticate and authorize
    Browser->>WordPress: Redirect URI with code and state
    WordPress->>WordPress: Verify state and load nonce/verifier
    WordPress->>SOL: Token request with authorization code and verifier
    SOL->>WordPress: ID token and access token
    WordPress->>WordPress: Validate ID token signature and claims
    WordPress->>SOL: UserInfo request with access token
    SOL->>WordPress: User claims
    WordPress->>WordPress: Create or update local user
    WordPress->>WordPress: Synchronize optional SOL role graph
    WordPress->>WordPress: Evaluate all login rules and apply managed roles, or stop if denied
    WordPress->>WordPress: Set WordPress auth cookie for allowed login
    WordPress->>Browser: Redirect after login
```

## Request and session state

The login page and shortcodes point to a local OIDC login action. After the
visitor selects that action, the plugin creates a random session ID in the
`__Host-scouting_oidc_session` cookie before redirecting to the provider. The
cookie is host-only, secure, HTTP-only, uses `SameSite=Lax`, and expires after
one hour. The session ID keys short-lived transient values for the redirect URI,
state values, nonces, PKCE verifiers, pending post-login redirects, and the
saved ID token.

State, nonce, and PKCE values are associated with a particular authorization
request. This allows concurrent login attempts without one request overwriting
another. The plugin clears these values after the code exchange and rotates the
session ID after successful authentication.

## Token and claim handling

The plugin reads the provider discovery document and JWKS, caching both for one
hour. It accepts RS256 ID tokens only and verifies the signing certificate from
the provider's JWKS. It validates the issuer, audience, expiry, issued-at time,
subject, and nonce before using any identity information.

User profile data comes from the UserInfo endpoint only after the ID token is
validated and the UserInfo `sub` matches the validated token subject.

## Local account lifecycle

* The local WordPress username is the SOL member ID.
* The OIDC `sub` is saved in user metadata and binds a SOL identity to that account.
* Existing OIDC users without a stored subject are bound during their next successful login.
* If a local account's username is already linked to a different subject, login is rejected.
* When automatic account creation is enabled, a new WordPress account is created when no matching SOL member ID exists.
* If the provider email already belongs to another WordPress account, the configured duplicate-email policy determines whether a plus-addressed email is used or login stops with an error.
* Role synchronization and mapping happen after account creation/update and before sign-in. A deny can leave a created or updated account without completing login.
* All matching allow rules contribute WordPress roles; any matching deny blocks OIDC login. New unmatched users receive the default role. Plugin Settings can optionally add it alongside mapped roles for new and existing users. Existing unmatched users receive no replacement role. Successful logins reconcile positively owned roles and preserve independent roles.

See [General settings](Configuration#general-settings) for administrator-facing controls.

## WordPress integration points

The plugin adds the Scouting login option to the normal WordPress login form and
registers the following public shortcodes:

* `[scouting_oidc_button]`
* `[scouting_oidc_link]`

It also adds settings, support, shortcode, logging, SOL Role Explorer, and
SOL Role Mapping screens under the **Scouting OIDC** administrator menu.
WooCommerce products gain a **SOL Access** tab when WooCommerce is active.
Login redirects run through the WordPress
`wp_login` hook. OIDC account creation fires `scouting_oidc_user_register`;
`scouting_oidc_wp_login` runs only if core login callbacks return without
terminating the request. See the redirect limitation in
[Developer Integration](Developer-Integration#available-actions).

Role tables are checked for upgrades on `plugins_loaded`. User deletion removes the user's
SOL assignments but preserves historical log entries. Product variations inherit
their parent product's SOL restrictions. See
[SOL Roles and Mapping](SOL-Roles-and-Mapping) and
[WooCommerce SOL Access](WooCommerce-SOL-Access) for matching semantics.
