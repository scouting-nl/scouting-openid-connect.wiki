# Account Management and Authorization

Scouts Online authenticates the person. WordPress decides what that person may
do after login through its local roles and capabilities. Keep those two concerns
separate when designing access policy.

## Authentication versus authorization

| Concern | Controlled by |
| --- | --- |
| Who can start and complete a Scouting login | The managed website connection, allowed organizations, provider identity, and OIDC validation. |
| Which local account receives the login | SOL member ID and OIDC subject binding. |
| What the user can do after login | The local WordPress role and capabilities, plus any site-specific plugins. |

The plugin does not currently assign WordPress roles from Scouts Online roles.
An account created through OIDC receives the WordPress default role configured
for the site. Review that WordPress default before enabling **Allow new user
accounts**.

## Provisioning modes

### Automatic account creation

With **Allow new user accounts** enabled, the plugin creates a WordPress user
when a successfully authenticated SOL member has no local account with the same
member ID. The user receives a generated password; normal sign-in is expected to
continue through Scouts Online.

Use this mode when every member allowed by the managed website connection should
be able to obtain the site's default WordPress access level.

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

Manage access through normal WordPress roles and capabilities after the user is
created. The plugin does not import Scouts Online roles into WordPress roles and
does not provide a role-mapping setting.

For sites that need role assignment after a verified OIDC login, integrate with
the documented plugin actions in [[Developer Integration]]. Apply the principle
of least privilege, validate any external entitlement source, and avoid granting
administrative capabilities automatically without a reviewed policy.

## Offboarding and access removal

The managed website connection controls which organizations may authenticate,
but it does not automatically remove local WordPress authorization when a member
leaves an organization or needs site access revoked.

Establish an offboarding process that covers:

1. Removing or downgrading the local WordPress role.
2. Reviewing content ownership and commerce records.
3. Deciding whether to retain or delete the account according to the site's retention policy.
4. Reviewing optional profile data, WooCommerce data, and logs.
5. Removing access at the provider connection level when the change applies to an organization or connection.

See [Users, Privacy and Data Lifecycle](Users-and-Data-Lifecycle) for stored
data and uninstall behavior.
