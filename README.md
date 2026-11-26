# Nginx WordPress Multisite

Production-ready Nginx server blocks for WordPress Multisite — one WordPress install running many sites — in both flavours, with the matching `wp-config.php` constants.

## Which file do I need?

| Setup | File | Sites look like |
|---|---|---|
| **Subdomain** | `subdomain.conf` | `site1.example.com`, `site2.example.com` |
| **Subdirectory** | `subdirectory.conf` | `example.com/site1/`, `example.com/site2/` |

Pick one — you cannot mix both on the same install.

## Setup (both flavours)

1. Install single-site WordPress on Nginx first (PHP-FPM + MariaDB), and confirm it works.
2. Add `define( 'WP_ALLOW_MULTISITE', true );` to `wp-config.php` (above *"That's all, stop editing!"*).
3. In wp-admin, go to **Tools → Network Setup**, choose Subdomains or Subdirectories, and follow the steps. WordPress prints the exact constants for your install — use those, not the placeholders in `wp-config-snippet.txt`.
4. Replace your server block with `subdomain.conf` or `subdirectory.conf` (edit the marked paths, PHP-FPM socket version and certificate paths).
5. `nginx -t && systemctl reload nginx`.

## Subdomain checklist

- Wildcard DNS: `*.example.com` → your server IP (plus the apex `example.com`).
- Wildcard TLS certificate — Let's Encrypt needs DNS validation for wildcards:
  ```bash
  certbot certonly --dns-cloudflare -d example.com -d '*.example.com'
  ```
  (or any `--dns-*` plugin for your DNS provider; HTTP validation cannot issue wildcards).

## Subdirectory checklist

- No wildcard DNS or certificate needed — a normal single-domain cert works.
- The rewrite block in `subdirectory.conf` strips the site prefix (`/site1/`) before WordPress sees the request, so `/site1/wp-admin/` reaches `wp-admin`. Keep it above the `location /` block.

## Notes

- Multisite stores each site's uploads in `wp-content/uploads/sites/<site-id>/` — WordPress serves them itself, no extra Nginx rewrite needed.
- Both configs include: HTTP→HTTPS redirect, TLS 1.2+ only, security headers, 1-year immutable caching for static assets, blocked `wp-config.php` / `.git` / `.sql` / `xmlrpc.php`, and hidden-file denial.
- Custom domains per subsite (domain mapping) need the `SUNRISE` constant and a mapping plugin — see the commented section in `wp-config-snippet.txt`.

## Requirements

Nginx with PHP-FPM (socket path in the configs assumes PHP 8.2 — adjust to your version) and WordPress 5.0+.

MIT licensed.
