
---

## 📄 File Descriptions

- `fullchain.pem`: The complete SSL certificate chain for the domain, including both server and intermediate certificates.
- `privkey.pem`: The **private key** for the SSL certificate. Keep this file **secure and confidential**.
- `nextcloud.conf`: Apache configuration file for the **Nextcloud app** hosted at `nas.saktiware.com`. Located in `sites-available/`.
- `nextcloud-enabled.conf`: Symbolic link or copy in `sites-enabled/` indicating that Nextcloud is active in Apache.
- `www.saktiware.com.conf`: Apache config for the **Vue.js site** at `www.saktiware.com`. Located in `sites-available/`.
- `www-enabled.conf`: Enabled site configuration for `www.saktiware.com` in `sites-enabled/`.

---

## 🔄 Usage

This backup allows you to **restore Apache web server settings** and **SSL certs** in case of:

- Server migration
- SSL expiration or renewal
- Accidental configuration changes

> ⚠️ **Important**: Back up these files regularly and store them in a secure location. Do **not expose `privkey.pem`** to public or unauthorized users.

---

_This documentation is part of the sysadmin resources for maintaining `saktiware.com` hosted on a Raspberry Pi server._
