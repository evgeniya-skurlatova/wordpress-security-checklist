# WordPress Security Audit Checklist

A practical checklist for auditing WordPress sites — based on 20+ years of real-world experience.  
Use before launch, after a breach, or as a quarterly review.

---

## 1. WordPress Core

- [ ] WordPress core is updated to the latest stable version
- [ ] Auto-updates enabled for minor releases
- [ ] No leftover install files (`/wp-admin/install.php`, `/wp-admin/upgrade.php`)
- [ ] `readme.html` and `license.txt` removed from root
- [ ] WordPress version not exposed in page source or RSS feed

---

## 2. Plugins & Themes

- [ ] All plugins updated to latest versions
- [ ] All inactive plugins deactivated **and deleted**
- [ ] All inactive themes deleted (keep only active + one default)
- [ ] Plugins sourced from wordpress.org or reputable vendors only
- [ ] No nulled or pirated themes/plugins installed
- [ ] Plugin/theme update notifications enabled

---

## 3. User Accounts & Passwords

- [ ] Default `admin` username does not exist
- [ ] All user passwords are strong (12+ chars, mixed case, symbols)
- [ ] User roles assigned correctly — no unnecessary Administrators
- [ ] Inactive user accounts removed
- [ ] Two-factor authentication (2FA) enabled for all admin accounts
- [ ] Login attempts limited (lockout after failed tries)

---

## 4. wp-config.php

- [ ] `wp-config.php` moved one level above web root (if host allows)
- [ ] All secret keys and salts are unique — regenerate at [api.wordpress.org/secret-key/1.1/salt](https://api.wordpress.org/secret-key/1.1/salt)
- [ ] `define('DISALLOW_FILE_EDIT', true);` — disables theme/plugin editor in admin
- [ ] `define('DISALLOW_FILE_MODS', true);` — disables plugin/theme installation from admin
- [ ] Database prefix changed from default `wp_`
- [ ] Debug mode disabled on production: `define('WP_DEBUG', false);`

---

## 5. File & Directory Permissions

- [ ] `/wp-config.php` — `400` or `440`
- [ ] `/wp-content/` — `755`
- [ ] All PHP files — `644`
- [ ] All directories — `755`
- [ ] No world-writable files or directories (`777`)

---

## 6. Database

- [ ] Database user has only required privileges (no `GRANT`, `DROP`)
- [ ] Database prefix changed from default `wp_`
- [ ] Regular automated database backups configured
- [ ] Backups stored off-server (S3, Google Drive, Dropbox)
- [ ] Backup restoration tested at least once

---

## 7. Hosting & Server

- [ ] SSL certificate installed and valid (HTTPS enforced)
- [ ] HTTP redirects to HTTPS for all URLs
- [ ] PHP version is current and supported (8.1+)
- [ ] Server-level firewall configured
- [ ] SSH access uses key-based authentication (not password)
- [ ] FTP disabled — use SFTP only
- [ ] Directory listing disabled in `.htaccess`

```apache
# Disable directory browsing
Options -Indexes
```

---

## 8. .htaccess Hardening (Apache)

```apache
# Protect wp-config.php
<files wp-config.php>
order allow,deny
deny from all
</files>

# Block access to sensitive files
<FilesMatch "(^#.*#|\.(bak|config|dist|fla|inc|ini|log|psd|sh|sql|sw[op])|~)$">
  Order allow,deny
  Deny from all
</FilesMatch>

# Disable XML-RPC (if not needed)
<Files xmlrpc.php>
  Order Deny,Allow
  Deny from all
</Files>

# Prevent script injection
Options +FollowSymLinks
RewriteEngine On
RewriteCond %{QUERY_STRING} (<|%3C).*script.*(>|%3E) [NC,OR]
RewriteCond %{QUERY_STRING} GLOBALS(=|\[|\%[0-9A-Z]{0,2}) [OR]
RewriteCond %{QUERY_STRING} _REQUEST(=|\[|\%[0-9A-Z]{0,2})
RewriteRule ^(.*)$ index.php [F,L]
```

---

## 9. Login Page Protection

- [ ] `/wp-admin/` and `/wp-login.php` protected by IP whitelist or HTTP auth
- [ ] Login page URL changed (e.g. via plugin like WPS Hide Login)
- [ ] CAPTCHA added to login form
- [ ] XML-RPC disabled if not in use
- [ ] REST API restricted for unauthenticated users (if not needed publicly)

---

## 10. Security Plugin

- [ ] Security plugin installed and configured (Wordfence, Solid Security, or equivalent)
- [ ] Malware scan completed — no threats found
- [ ] File integrity monitoring enabled
- [ ] Email alerts configured for critical events
- [ ] WAF (Web Application Firewall) active

---

## 11. SSL & HTTPS

- [ ] SSL certificate valid and not expiring within 30 days
- [ ] All internal links use HTTPS
- [ ] Mixed content warnings resolved (no HTTP assets on HTTPS pages)
- [ ] HSTS header enabled
- [ ] WordPress URLs set to HTTPS in Settings → General

---

## 12. Spam & Forms

- [ ] CAPTCHA or honeypot on all contact/registration forms
- [ ] Comment spam protection enabled (Akismet or equivalent)
- [ ] Registration disabled if not needed: Settings → General → uncheck "Anyone can register"

---

## 13. Backups

- [ ] Daily automated backups of files + database
- [ ] Backups stored in at least 2 locations (server + remote)
- [ ] Retention policy set (e.g. 30 days)
- [ ] Restoration process documented and tested

---

## 14. Monitoring

- [ ] Uptime monitoring configured (UptimeRobot, Better Uptime, etc.)
- [ ] Google Search Console connected — check for security issues
- [ ] Activity log plugin installed (track admin actions)
- [ ] Failed login notifications enabled

---

## Result

| Section | Status |
|---|---|
| WordPress Core | ✅ / ⚠️ / ❌ |
| Plugins & Themes | ✅ / ⚠️ / ❌ |
| User Accounts | ✅ / ⚠️ / ❌ |
| wp-config.php | ✅ / ⚠️ / ❌ |
| File Permissions | ✅ / ⚠️ / ❌ |
| Database | ✅ / ⚠️ / ❌ |
| Hosting & Server | ✅ / ⚠️ / ❌ |
| .htaccess | ✅ / ⚠️ / ❌ |
| Login Protection | ✅ / ⚠️ / ❌ |
| Security Plugin | ✅ / ⚠️ / ❌ |
| SSL & HTTPS | ✅ / ⚠️ / ❌ |
| Spam & Forms | ✅ / ⚠️ / ❌ |
| Backups | ✅ / ⚠️ / ❌ |
| Monitoring | ✅ / ⚠️ / ❌ |

---

*Maintained by [Evgeniya (Gina) Skurlatova](https://github.com/evgeniya-skurlatova) · [fortune-thailand.com](https://fortune-thailand.com)*
