# Salah Beacon website

Note: the privacy policy and terms here are plain-English drafts. They are **not legal advice**. Have them checked if you can, and make sure they match what the final app really does.

Plain HTML and CSS. No build step, no trackers, no analytics, no external fonts or CDNs. Site root: `https://asadazim.github.io/`.

## Files

- `index.html` root page: "Apps by Asad Azim" page with one feature block per app
- `salah-beacon/index.html` Salah Beacon landing page (hero, feature cards, screenshots), at `/salah-beacon/`
- `faq.html` FAQ (native `<details>`; anchor ids such as `#adhan` open the matching answer)
- `privacy.html` privacy policy (needed for Google Play)
- `terms.html` terms of use
- `delete-data.html` data deletion page
- `app-config.json` update-check file read by the app: `https://asadazim.github.io/app-config.json`. **This URL is permanent** (shipped apps fetch it). Never raise `minVersionCode` above 1 without the main planner's say-so: it forces every user to update. Keep the JSON valid.
- `app-ads.txt` placeholder, not used while the app has no ads
- `style.css` shared styles (light/dark). **Whenever you change it, bump `?v=` (currently `?v=3`) in the stylesheet link on every html page**, or browsers keep an old cached copy for about 10 minutes
- `img/` icons (`icon-512.png`, `icon-192.png`, `favicon-32.png`), `feature-graphic.jpg` (also the og:image) and `screens/*.jpg` (540px wide screenshots)

## Play button swap (when the app is live)

In `salah-beacon/index.html`, find the header comment "When the app is live". Delete the line `<span class="btn pending">Coming soon to Google Play</span>` and the comment markers around the `<a class="btn" href="https://play.google.com/store/apps/details?id=com.salahbeacon.app">Get it on Google Play</a>` line so it becomes a real link. Do not use Google's badge artwork unless you take it from Google's official brand page yourself.

## Keeping the policy true

Version 1 has no ads and no purchases. Before a later version adds ads or a purchase, update `privacy.html`, `terms.html`, `faq.html` and `delete-data.html` first, listing every ad partner with a link to its privacy policy.

## Adding another app

The root `index.html` is the "Apps by Asad Azim" list page. The Salah Beacon home is now `/salah-beacon/`.

1. Give the new app its own folder (`/app-name/`) with its own `index.html`, privacy policy and terms.
2. Add a card for it on the root `index.html` (copy the existing `app-feature` link block).
3. **Never move** `/privacy.html`, `/terms.html`, `/delete-data.html`, `/faq.html` or `/app-config.json`: the released Salah Beacon app links to them. They stay Salah Beacon's pages.
4. `/app-ads.txt` stays at the root and holds the ad lines for all apps.

## Publish on GitHub Pages

1. Repository `asadazim.github.io` (public), branch `main`, folder `/ (root)`, under Settings, Pages.
2. After a push, wait a minute or two, then check that the pages load, `app-config.json` opens as JSON and `app-ads.txt` opens as plain text.
3. Put the privacy policy URL (`https://asadazim.github.io/privacy.html`) and website URL into Play Console (store listing and Data safety / App content).
