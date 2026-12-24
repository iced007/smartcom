# Deploying to cPanel

The site is deployed with cPanel's Git Version Control. `.cpanel.yml` copies the
site files to `/home/smartco1/smartcom.bd`. There is no build step.

## Deploying a change

1. Push or merge to `main` on GitHub.
2. **cPanel → Git Version Control → Manage → Pull or Deploy**.
3. Click **Update from Remote**, then **Deploy HEAD Commit**.

A push to GitHub does not update the site until you do steps 2 and 3.

## Before the first deploy

Back up `/home/smartco1/smartcom.bd` if it already contains a site. The deploy overwrites files
with the same name, including `.htaccess`. If the domain uses a different
document root (see **cPanel → Domains**), change `DEPLOYPATH` in `.cpanel.yml`.

## Going live

1. Cloudflare Turnstile: add `smartcom.bd` to the widget's hostnames, or the
   contact form's security check will fail. Check Formspree's allowed domains too.
2. Point the DNS for `smartcom.bd` at the cPanel server.
3. Once cPanel has issued the SSL certificate, turn on
   **cPanel → Domains → Force HTTPS Redirect**.
4. When everything works, delete the Vercel project and `vercel.json`. Until then
   `vercel.json` only stops Vercel from deploying new commits; the last Vercel
   deployment stays online.

## Notes

- Only `.html`, `.css` and `.js` files in the repo root, `.htaccess`, `assets/`
  and `images/` are copied. Add anything else to `.cpanel.yml`.
- Files deleted from the repo are not deleted from the server. Remove them in
  cPanel → File Manager.
- The site must live at the root of a domain or subdomain, not in a subfolder.
