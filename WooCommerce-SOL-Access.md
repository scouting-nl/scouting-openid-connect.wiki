# WooCommerce SOL Access

Available since **2.7.0** when WooCommerce is active. Product restrictions use
stored active SOL assignments to decide whether the current customer may order
a product. They are separate from WordPress role mapping and from WooCommerce
profile synchronization.

First configure the optional `roles` scope and synchronize user assignments as
described in [SOL Roles and Mapping](SOL-Roles-and-Mapping#enable-role-synchronization).

## Configure a product

Edit a WooCommerce product and open **Product data > SOL Access**.

| Setting | Effect |
| --- | --- |
| Allowed SOL organisations | An active assignment in a selected organization can allow ordering. |
| Allowed SOL roles | An active assignment with a selected SOL role can allow ordering. |
| Denied SOL organisations | A matching active organization assignment blocks ordering. |
| Denied SOL roles | A matching active SOL role blocks ordering. |
| Include descendant organisations | Separate allow and deny switches; enabled by default. Include assignments in organizations beneath a selected parent when the synchronized hierarchy is available. |
| Require both organisation and role | Separate allow and deny switches; disabled by default. When both corresponding fields contain selections, both must match the same active assignment. |

Save or update the product after changing these fields. Organization and role
selectors support multiple selections. Role choices include the organization,
unit, and role ID, so similarly named roles such as **Webmaster** can be
distinguished. A selected role identifies that particular role definition, not
every SOL role with the same name.

## Allow and deny matching

By default, organization and role selections are alternatives: **organization OR
role**. If either allow field is populated, the customer needs a matching active
assignment. If both allow fields are empty, ordering is allowed unless a deny
condition matches.

Enabling **Require both organisation and role** changes a populated pair to
**organization AND role on the same assignment**. If only one field is populated,
that field alone is required. With no selections, the checkbox does not create
a restriction.

**Any matching deny condition takes precedence over every allow match**, even
when the deny and allow matches come from different assignments. This differs
from the first-match-wins ordering on the login role-mapping page.

Guests and customers without active stored SOL assignments cannot satisfy a
populated allow rule. Empty allow fields do not require a SOL login, and deny
rules alone do not automatically block guests.

Existing products without explicit checkbox settings retain OR matching and
include descendants. Variations use the parent product's restrictions and
matching switches.

## Restrict a region without including its groups

1. Select the region under **Allowed SOL organisations**.
2. Clear **Include descendant organisations** in the allow section.
3. Leave **Allowed SOL roles** empty if any direct regional assignment should qualify.
4. Save the product.

A customer with only a group assignment beneath that region will not qualify.
A customer with a direct regional assignment does qualify, even if they also
have group assignments.

To require a particular role as well, select it under **Allowed SOL roles**
and enable **Require both organisation and role**. Without that checkbox, a
matching role or organization independently allows ordering.

The deny section has its own descendant and combined-condition switches. Review
them separately: an inclusive regional deny can still block a customer who
qualifies for a direct-only regional allow.

## What is enforced

The plugin checks WooCommerce purchase availability, add-to-cart validation, and
cart/checkout validation. Restricted product pages display an availability
notice. These checks use the same product-restriction decision, including for
booking purchases that pass through these WooCommerce hooks.

For signed-in customers, a database failure reading SOL assignments or hierarchy
blocks ordering of restricted products, including products with only deny rules.
The failure is logged; it is not treated as an empty assignment list.
Unrestricted products do not depend on these reads.

Missing role data, a disabled `roles` scope, or assignments not yet verified by
a successful login after upgrading also block restricted products for signed-in
customers. This includes deny-only restrictions. Stored records remain visible
for inspection; they do not authorize purchases until synchronization succeeds.

The feature is not a product-visibility or content-protection system, does not
cancel existing orders, and does not replace other WooCommerce purchase checks.
Do not assume it governs custom ordering integrations that bypass the standard
WooCommerce hooks.

Data is refreshed on OIDC login, not on each checkout. An assignment can expire
based on its stored dates, but a provider-side reassignment is not known until
synchronization occurs. Test ordering with representative customers, guests,
variations, and a cart created before restrictions changed.
