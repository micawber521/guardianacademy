# guardianacademy.us

Placeholder site for Guardian Academy: logo + "coming soon". Replaces the old Joomla site on the
home webserver Pi (192.168.1.215, retired 2026-11). This repo is PUBLIC: never commit an email
address, token or key.

- `public/`: static site
- `worker.js`: serves `public/` and handles the contact form (`POST /api/contact`), relaying
  submissions through Proton SMTP submission (copied from semosell). The destination email is never
  exposed to visitors. The form is hidden until the SMTP secrets are set.
- `public/logo.png`: the only thing kept from the old site (125x166 original, also in `assets/`)
- `wrangler.json`: deploy config; custom domains guardianacademy.us + www

## Worker secrets (Cloudflare dashboard, Worker > Settings > Variables and Secrets)
| Name | Purpose |
|---|---|
| `CONTACT_EMAIL` | where submissions are delivered |
| `SMTP_USER` | Proton custom-domain address the SMTP token belongs to (the sender) |
| `SMTP_TOKEN` | Proton SMTP token (Proton > Settings > IMAP/SMTP > SMTP tokens) |
| `SMTP_SERVER` | optional, default smtp.protonmail.ch |
| `SMTP_PORT` | optional, default 587 (STARTTLS); 465 = implicit TLS |
| `TURNSTILE_SITE_KEY` | optional, enables Cloudflare Turnstile anti-spam |
| `TURNSTILE_SECRET` | required with `TURNSTILE_SITE_KEY` |

Deploys automatically on push to `main` (Cloudflare Workers Builds: build `npm run build`,
deploy `npx wrangler deploy`).
