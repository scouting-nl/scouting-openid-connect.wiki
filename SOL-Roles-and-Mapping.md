# SOL Roles and Mapping

Available since **2.7.0**. SOL role synchronization, the Role Explorer, and
role-mapping rules use information returned by Scouts Online during OIDC login.
They are not a live directory of every organization or member in SOL.

## Enable role synchronization

1. Enable the optional `roles` scope on the managed website connection in Scouts Online.
2. Add `roles` to **Scouting OIDC > Settings > OpenID Connect Settings > Scopes**.
3. Complete a fresh OIDC login with a user whose role data should be available.
4. Open **Scouting OIDC > SOL Role Explorer** to inspect the synchronized data.

The `roles` scope is opt-in and is not included in new-install defaults.

The plugin stores organizations, parent relationships when supplied,
organization units, role definitions, and dated assignments to WordPress users.
The data is refreshed during OIDC login, not by opening an administrator page or
on a background polling schedule.

A missing role graph preserves stored assignments for inspection but marks them
unavailable for authorization. Without mapping rules, ordinary OIDC login still
uses the WordPress default role. With mapping rules, login is blocked until a
fresh login successfully synchronizes the role graph. Restricted products also
fail closed for signed-in users while role data is unavailable, including
deny-only restrictions.

An invalid graph or failed database write is logged and stops the OIDC login before role
mapping or sign-in, rather than authorizing against old assignments. A valid
explicitly empty assignment list removes the user's previously synchronized
assignments. Removing the `roles` scope immediately makes stored assignments
unavailable for authorization without deleting them. After upgrading to this
freshness check, users must complete a fresh OIDC login before their assignments
can authorize access. Failed synchronization does not revoke existing sessions,
remove already assigned WordPress roles, or erase previously persisted data.

For authorization, an assignment is active when its start date has arrived and
its end date is absent or has not passed. These checks use UTC. Already stored
assignments can expire without a new login, but provider-side changes are not
known until synchronization occurs.

## Browse the SOL Role Explorer

The Role Explorer requires the WordPress `manage_options` capability.

1. Choose **Select an organisation**, select an organization, and select **Filter**.
2. Optionally select an organization unit and filter again to narrow the role choices.
3. Optionally select a SOL role and filter again.
4. Use **Reset** to clear the filters.

No assignments are shown until an organization is selected. The unit and role
filters can remain **All**. Results show the organization, organization unit,
SOL role, linked WordPress user, start date, and end date, with 50 assignments
per page. Email addresses are not displayed.

The Explorer shows stored assignments, including dated assignments that may not
currently be active. A row in the Explorer does not by itself prove that it
qualifies for login or ordering.

## Create a mapping rule

Open **Scouting OIDC > SOL Role Mapping**. Only users with `manage_options`
can view or change these rules.

1. Select **Add Mapping Rule** beside **Test a User**.
2. Under **When**, choose at least one organization, organization unit, or SOL role condition.
3. Search to narrow the choices. Results update as you type; searching retains the current selection until you choose another result. Selecting a parent clears incompatible dependent selections.
4. Under **Then**, allow or deny Scouting OIDC login.
5. For an allow rule, select the WordPress role to assign.
6. Select **Add Rule**, or **Save Rule** when editing.

All selected conditions must match the **same active SOL assignment**. A user
with multiple assignments cannot combine the organization from one assignment
and the role from another to satisfy a rule.

When SOL supplies parent relationships, an organization condition also matches
assignments in its descendant organizations. The role-mapping editor has no
direct-only organization switch; the separate descendant switches described in
[WooCommerce SOL Access](WooCommerce-SOL-Access) apply only to product restrictions.

The close icon, **Cancel**, or Escape closes a dialog without saving. Without
JavaScript or native dialog support, the forms remain inline. The WordPress
**Help** panel explains matching, editing, ordering, and testing.

## Ordering and outcomes

Rules are evaluated from top to bottom. **Only the first matching rule applies.**
A later deny rule does not override an earlier matching allow rule. Put specific
rules before broader rules when they should take priority.

* **Edit** opens the saved rule.
* **Duplicate** appends a saved copy at the end and opens it for editing.
* **Move up**, **Move down**, or **Position > Move** changes precedence.
* **Delete** removes the rule.

One plugin-managed WordPress role is applied on an allowed OIDC login; matching
rules do not accumulate roles. When that managed role changes, the previous
plugin-managed role is removed. Other independently managed WordPress roles are
retained, so a lower mapped role does not revoke a separate manually granted
administrator role.

Role ownership is recorded only when the plugin adds a role that the user did
not already have. Only those positively owned assignments are removed on a
mapping change or uninstall. Legacy development-version managed-role markers
alone are not proof of ownership and require manual review.

If no rule matches, including when there are no active assignments or no saved
rules, the plugin uses **Settings > General > New User Default Role**. This
fallback also applies on repeat OIDC logins; it is not limited to new accounts.
There is no separate default mapping rule or unmatched-user login-denial setting.
Use explicit deny rules where needed.

Role mapping does not bypass provider authorization, identity binding, or
**Allow new user accounts**. An existing account may be updated, or a new account
created, before a deny decision stops login. A denied login does not delete the
account. Ordinary WordPress password logins and existing authenticated sessions
are not re-evaluated by these mapping rules.

## Test a user without changing access

Select **Test a User**, enter an exact WordPress username or user ID, and select
**Test User**. The result shows:

* Currently stored active SOL assignments.
* The first matching saved rule, or the WordPress default-role fallback.
* The resulting login decision and WordPress role.

The tester does not sign in the user, change roles, refresh SOL data, or include
unsaved rules. It previews role mapping only, not provider authorization or other
login and account-creation checks.

If assignments or their organization hierarchy cannot be read from the database,
the tester displays an error instead of a default-role result. OIDC authorization
fails closed and the read failure is logged under the `roles` component. A
successful query with no active assignments still uses the normal default-role
fallback.

## Apply changes safely

Keep a separately managed WordPress administrator account as a recovery route.
Test representative users with multiple assignments, no matching rules, expired
assignments, and deny conditions. Then test a real non-administrator OIDC login.
Do not treat the preview as proof that the provider will allow a login.

For purchase restrictions, use [WooCommerce SOL Access](WooCommerce-SOL-Access);
its deny precedence differs from first-match login mapping.
