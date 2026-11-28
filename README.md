# guardianacademy.us

Placeholder site for Guardian Academy: logo + "coming soon". Replaces the old Joomla site on the
home webserver Pi (192.168.1.215, retired 2026-11). This repo is PUBLIC: never commit an email
address, token or key.

- `public/`: static site (served as Cloudflare Workers static assets, no worker code)
- `public/logo.png`: the only thing kept from the old site (125x166 original, also in `assets/`)
- `wrangler.json`: deploy config; custom domains guardianacademy.us + www

Deploys automatically on push to `main` (Cloudflare Workers Builds: build `npm run build`,
deploy `npx wrangler deploy`).
