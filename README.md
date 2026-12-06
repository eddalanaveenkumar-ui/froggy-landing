# froggy-landing

Studio website for **Somatium**, an independent developer of casual mobile and Fire OS games.
Served at [somatium.cc.cd](https://somatium.cc.cd/) and deployed on Vercel.

## Pages

| Route | File | Purpose |
| --- | --- | --- |
| `/` | `index.html` | Studio landing page with the featured game **Froggy** |
| `/privacy-policy` · `/privacy-policy.html` | `privacy-policy.html` | Privacy Policy (AppLovin MAX, COPPA, opt-outs) |
| `/terms` · `/terms.html` | `terms.html` | Terms of Service |
| `/app-ads.txt` | `app-ads.txt` | AppLovin MAX / mediated network ads.txt (served as `text/plain`) |

Extension-less routes are handled by the rewrites in `vercel.json`.

## Setup

Static site — no build step. `styles.css` holds the shared design system and
`script.js` provides progressive-enhancement only (mobile nav, scroll reveals,
animated counters, card glow). The site is fully usable with JavaScript disabled.

## Placeholders to replace before publishing

Search the repository for these tokens and replace them:

- `YOUR_ASIN` — the live Amazon Appstore link for Froggy, e.g. `https://www.amazon.com/dp/B0XXXXXXXX`
- `[INSERT_MY_DEVELOPER_EMAIL]` — developer support email (must match the Amazon Developer
  Console and AppLovin MAX account email)
- `app-ads.txt` — paste the exact lines from AppLovin MAX and each mediated network
