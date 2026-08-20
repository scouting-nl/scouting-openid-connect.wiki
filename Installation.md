# Installation

Install the plugin before creating or editing the managed website connection in
Scouts Online. The provider configuration needs the final public WordPress URL.

## Before you begin

Confirm the following before activating the plugin:

1. The production URL uses HTTPS and resolves to the WordPress site.
2. WordPress 6.9.5 or later and PHP 8.2 or later are available.
3. PHP provides `hash_equals`, `openssl_pkey_get_public`, `openssl_verify`, and `random_bytes`.
4. You have a Scouts Online account with the `webmaster` role.
5. The site can make outbound HTTPS requests to `https://login.scouting.nl`.

For a Docker, load balancer, or reverse-proxy deployment, configure HTTPS
recognition first. Read [HTTPS and reverse proxies](OpenID-Connect#https-and-reverse-proxies).

## Install from WordPress

1. Sign in to the WordPress administrator area.
2. Open **Plugins > Add New**.
3. Search for **Scouting OpenID Connect**.
4. Select **Install Now** and wait for the installation to finish.
5. Select **Activate**.
6. Open **Scouting OIDC > Settings**.

The plugin creates its default options, log storage, and daily log cleanup
schedule on activation.

## Install a release package manually

1. Download the intended plugin release from the project or WordPress.org.
2. In WordPress, open **Plugins > Add New > Upload Plugin**.
3. Upload the ZIP archive, install it, and activate it.
4. Continue with [[Configuration]].

Do not unpack a development checkout into a production plugin directory unless
your deployment process is designed to manage it.

## Upgrade safely

1. Back up the database and the active plugin directory according to your normal WordPress change process.
2. Update the plugin through WordPress or deploy the intended release package.
3. Open **Tools > Site Health** and resolve any Scouting OpenID Connect notices.
4. Test a complete login with a non-administrator account.
5. Confirm the logging page and scheduled log cleanup are available.

The plugin retains settings and user mappings across normal upgrades. Do not
delete the plugin unless you intend to remove its stored data as well.

## Verify the installation

After completing [[Configuration]], sign out and open `wp-login.php`. A configured
site with secure HTTPS displays **Login with Scouts Online** below the regular
WordPress form. Complete a login and verify the expected post-login destination.

If the button is absent or login fails after it is activated, start with [Login
button is missing or login fails](Operations-and-Troubleshooting#login-button-is-missing-or-login-fails).
