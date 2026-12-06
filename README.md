# froggy-landing

Studio website for **Somatium**, an independent developer of casual games for Android and the web.
Served at [somatium.cc.cd](https://somatium.cc.cd/) and deployed on Vercel.

## Pages

| Route | File | Purpose |
| --- | --- | --- |
| `/` | `index.html` | Studio landing page with the featured game **Froggy** (trailer, APKPure + itch.io, web preview) |
| `/privacy-policy` · `/privacy-policy.html` | `privacy-policy.html` | Privacy Policy (planned AppLovin MAX ads, COPPA, opt-outs) |
| `/terms` · `/terms.html` | `terms.html` | Terms of Service |
| `/app-ads.txt` | `app-ads.txt` | AppLovin MAX / mediated network ads.txt (served as `text/plain`) |

Extension-less routes are handled by the rewrites in `vercel.json`.

## Setup

Static site — no build step. `styles.css` holds the shared design system and
`script.js` provides progressive-enhancement only (mobile nav, scroll reveals,
animated counters, card glow). The site is fully usable with JavaScript disabled.

## Distribution

- **Android** — APKPure
- **Web** — itch.io, plus the web preview at `https://froggy.somatium.cc.cd/`
- **Monetization** — AppLovin MAX (planned, not yet integrated)

## Placeholders to replace before publishing

Search the repository for these tokens and replace them:

- `YOUR_APKPURE_PATH` — the live APKPure link for Froggy, e.g. `https://apkpure.com/froggy/com.somatium.froggy`
- `app-ads.txt` — paste the exact lines from AppLovin MAX and each mediated network
  once the account is created

The developer support email is set to `eddalanaveenkumar@gmail.com` on every page.
