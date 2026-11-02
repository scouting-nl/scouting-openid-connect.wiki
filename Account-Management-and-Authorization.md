# Account Management and Authorization

Scouts Online authenticates the person. WordPress decides what that person may
do after login through its local roles and capabilities. Keep those two concerns
separate when designing access policy.

## Authentication versus authorization

| Concern | Controlled by |
| --- | --- |
| Who can start and complete a Scouting login | The managed website connection, allowed organizations, provider identity, and OIDC validation. |
| Whether a verified Scouting login is allowed locally | The first matching SOL role-mapping rule, when configured. |
| Which local account receives the login | SOL member ID and OIDC subject binding. |
| What the user can do after login | The local WordPress role and capabilities, plus any site-specific plugins. |

Since 2.7.0, the plugin can assign one managed WordPress role from synchronized
SOL assignments. If no mapping rule matches, it uses the site's WordPress default
role, on both first and repeat OIDC logins. Review that default and the mapping
policy before enabling **Allow new user accounts**.

## Provisioning modes

### Automatic account creation

With **Allow new user accounts** enabled, the plugin creates a WordPress user
when a successfully authenticated SOL member has no local account with the same
member ID. The user receives a generated password; normal sign-in is expected to
continue through Scouts Online.

Use this mode when members allowed by the managed website connection may obtain
a local account. SOL role mapping is evaluated after account creation, so a
denied login can still leave a local account behind.

### Pre-provisioned accounts

With automatic creation disabled, a successful provider login can continue only
when an appropriately bound local account already exists. Use this mode when an
administrator must approve, prepare, or role-assign every account before access.

Do not create a local account by reusing another member's SOL member ID. The
plugin rejects accounts whose stored OIDC subject does not match the authenticated
subject.

## Account binding

The first successful OIDC login binds a local OIDC account to the provider's
`sub` value. Existing plugin accounts created before subject binding was added
are bound during their next successful login if they are already marked as OIDC
accounts.

When a member ID exists locally but belongs to a different subject, login stops
with an account-binding error. Treat this as an identity or data-reconciliation
event, not a reason to bypass the check.

## Duplicate email policy

WordPress requires unique account email addresses. If the provider email already
belongs to a different local account, choose one of these policies in **Scouting
OIDC > Settings**:

| Policy | Behavior |
| --- | --- |
| Add plus addressing | Creates or updates the OIDC user's local email as `local-part+SOL_ID@example.org`. Outgoing mail is normalized to the base email for known OIDC aliases. |
| Stop with an error | Leaves the conflict unresolved and prevents account creation or update. |

Resolve identity ownership deliberately before changing the policy or editing an
existing account. Do not use email matching alone as proof that two accounts
belong to the same person.

## Roles and capabilities

Use **Scouting OIDC > SOL Role Mapping** to configure ordered allow/deny rules
and a WordPress role for allowed OIDC logins. The optional `roles` scope must be
enabled in both Scouts Online and WordPress to receive role data.

The first matching rule wins; all its conditions must match the same active SOL
assignment. The plugin maintains one managed WordPress role and preserves other
independently managed roles. Rules do not accumulate roles or remove manually
granted privileges. Read [SOL Roles and Mapping](SOL-Roles-and-Mapping) for
setup, ordering, hierarchy matching, and the read-only user tester.

WordPress capabilities remain local. Apply least privilege and avoid mapping to
administrative roles without a reviewed policy. Custom integrations can use the
documented actions in [[Developer Integration]], but must not assume ownership
of the same role as the plugin.

WooCommerce ordering restrictions are configured separately in
[WooCommerce SOL Access](WooCommerce-SOL-Access).

## Offboarding and access removal

The managed website connection controls which organizations may authenticate.
The plugin refreshes SOL assignments and applies role mapping at OIDC login;
it does not continuously reconcile accounts, revoke existing sessions, or
restrict ordinary WordPress password logins. Missing role claims retain stored
assignments. Do not rely on provider changes alone for immediate offboarding.

Establish an offboarding process that covers:

1. Removing or downgrading the local WordPress role.
2. Reviewing content ownership and commerce records.
3. Deciding whether to retain or delete the account according to the site's retention policy.
4. Reviewing optional profile data, WooCommerce data, and logs.
5. Removing access at the provider connection level when the change applies to an organization or connection.

See [Users, Privacy and Data Lifecycle](Users-and-Data-Lifecycle) for stored
data and uninstall behavior.
