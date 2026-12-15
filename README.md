# Salah Beacon website

Note: the privacy policy and terms here are plain-English drafts. They are **not legal advice**. Have them checked if you can, and make sure they match what the final app really does.

Plain HTML and CSS. No build step, no trackers, no analytics, no external fonts or CDNs. Site root: `https://asadazim.github.io/`.

## Files

- `index.html` landing page (hero, feature cards, screenshots)
- `faq.html` FAQ (native `<details>`; anchor ids such as `#adhan` open the matching answer)
- `privacy.html` privacy policy (needed for Google Play)
- `terms.html` terms of use
- `delete-data.html` data deletion page
- `app-config.json` update-check file read by the app: `https://asadazim.github.io/app-config.json`. **This URL is permanent** (shipped apps fetch it). Never raise `minVersionCode` above 1 without the main planner's say-so: it forces every user to update. Keep the JSON valid.
- `app-ads.txt` placeholder, not used while the app has no ads
- `style.css` shared styles (light/dark)
- `img/` icons (`icon-512.png`, `icon-192.png`, `favicon-32.png`), `feature-graphic.jpg` (also the og:image) and `screens/*.jpg` (540px wide screenshots)

## Play button swap (when the app is live)

In `index.html`, find the header comment "When the app is live". Delete the line `<span class="btn pending">Coming soon to Google Play</span>` and the comment markers around the `<a class="btn" href="https://play.google.com/store/apps/details?id=com.salahbeacon.app">Get it on Google Play</a>` line so it becomes a real link. Do not use Google's badge artwork unless you take it from Google's official brand page yourself.

## Keeping the policy true

Version 1 has no ads and no purchases. Before a later version adds ads or a purchase, update `privacy.html`, `terms.html`, `faq.html` and `delete-data.html` first, listing every ad partner with a link to its privacy policy.

## Backlog: more apps on this site (do when app 2 starts)

Decided 15 Dec 2026: the root stays the Salah Beacon home for now. When a second app is made:

1. Make the root `index.html` an "Apps by Asad Azim" list page.
2. Move the Salah Beacon home page to `/salah-beacon/` (update canonical/og URLs).
3. Give each new app its own folder, for example `/app2/`, with its own privacy policy and terms.
4. **Never move** `/privacy.html`, `/terms.html`, `/delete-data.html`, `/faq.html` or `/app-config.json`: the released Salah Beacon app links to them. They stay Salah Beacon's pages.
5. `/app-ads.txt` stays at the root and holds the ad lines for all apps.

## Publish on GitHub Pages

1. Repository `asadazim.github.io` (public), branch `main`, folder `/ (root)`, under Settings, Pages.
2. After a push, wait a minute or two, then check that the pages load, `app-config.json` opens as JSON and `app-ads.txt` opens as plain text.
3. Put the privacy policy URL (`https://asadazim.github.io/privacy.html`) and website URL into Play Console (store listing and Data safety / App content).
