# Deploying to cPanel

Every push to `main` uploads the site to cPanel over FTPS
(`.github/workflows/deploy-cpanel.yml`). There is no build step.

## One-time setup

1. **Back up `public_html`** if it already contains a site. The deploy overwrites
   files with the same name, including `.htaccess`.
2. **cPanel → FTP Accounts**: create an account whose directory is exactly
   `public_html` (cPanel pre-fills `public_html/<name>`; remove the last part).
   For an addon domain, use that domain's document root instead.
3. **GitHub → Settings → Secrets and variables → Actions**: add these secrets.

   | Secret | Value |
   | --- | --- |
   | `CPANEL_FTP_HOST` | FTP server name from cPanel. It must match the server's TLS certificate, so if the upload fails on certificate verification, use the host's own server name (e.g. `server12.host.com`) |
   | `CPANEL_FTP_USER` | Full FTP username, e.g. `deploy@example.com` |
   | `CPANEL_FTP_PASSWORD` | That account's password |

   If you use the main cPanel login instead, also add a *variable*
   `CPANEL_FTP_DIR` set to `public_html`.
4. **GitHub → Actions → Deploy to cPanel → Run workflow** (available once the
   workflow is on `main`).

## Going live

1. Cloudflare Turnstile: add the live domain to the widget's hostnames, or the
   contact form's security check will fail. Check Formspree's allowed domains too.
2. Point the domain's DNS at the cPanel server.
3. Once cPanel has issued the SSL certificate, turn on
   **cPanel → Domains → Force HTTPS Redirect**.
4. When everything works, delete the Vercel project and `vercel.json`. Until then
   `vercel.json` only stops Vercel from deploying new commits; the last Vercel
   deployment stays online.

## Notes

- Files deleted from the repo are not deleted from the server. Remove them in
  cPanel → File Manager.
- The site must live at the root of a domain or subdomain, not in a subfolder.
