# stationeryshopnearme

Static near-me site — **Stationery Shops Near Me — Find Nearby Book & Pen Shops on a Map**.

- Live: https://stationeryshopnearme.pages.dev
- Cloudflare Pages project: `stationeryshopnearme`
- Sitemap: https://stationeryshopnearme.pages.dev/sitemap.xml

## Deploy

Static files at the repo root. Two paths:

1. `.github/workflows/deploy.yml` — on push to `main`, needs
   `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID` as repo secrets.
2. **Network bridge** — `net-deploy-queue.yml` in `digipincode-india`
   deploys this repo to the `stationeryshopnearme` Pages project using that repo's
   secrets. Push `deploy-queue/stationeryshopnearme.json` there to trigger it.

## Rules

- One repo per site. This repo owns only `stationeryshopnearme`.
- Never copy another site's data or branding here.
- Keep the host in `sitemap.xml` and `robots.txt` correct.
