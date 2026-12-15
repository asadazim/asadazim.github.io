# Salah Beacon website

Note: the privacy policy and terms here are plain-English drafts. They are **not legal advice**. Have them checked if you can, and make sure they match what the final app really does.

Plain HTML and CSS. No build step, no trackers, no analytics, no external fonts or CDNs.

## Files

- `index.html` landing page
- `privacy.html` privacy policy (needed for Google Play)
- `terms.html` terms of use
- `delete-data.html` data deletion and ad opt-out page
- `app-ads.txt` placeholder for AppLovin
- `style.css` shared styles (light/dark)

## TODOs to fill (search for `TODO` in all files)

1. Contact email: replace `salahbeacon.app@gmail.com` (index, privacy, terms, delete-data).
2. Developer legal name and country (privacy.html, terms.html).
3. Governing law country (terms.html).
4. Google Play link: replace `#` on the button in index.html when the app is live.
5. List the enabled AppLovin bidders with privacy links (privacy.html section 4).
6. (Done 15 Dec: the "remote ad switch" paragraph was removed from privacy.html; the app has no remote switch.)
7. `app-ads.txt`: paste the real lines from AppLovin after approval.
8. Check the policy against the final app and the Play Data safety form (SDKs, consent flow, "Delete my local data" button, Settings wording).
9. Remove the yellow highlight spans (`class="todo"`) once filled.

## Publish on GitHub Pages (you do these steps)

1. Create a GitHub repository (for example `salah-beacon-site`), public.
2. Upload or push all files in this folder to the `main` branch, at the repo root.
3. In the repo go to Settings, Pages. Under "Build and deployment" choose "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
4. Wait a minute or two. The site appears at `https://<username>.github.io/<repo>/`.
5. Check that the pages load and `app-ads.txt` opens in the browser as plain text.
6. For app-ads.txt, ad networks read it from the root of the domain in your Play listing. A project URL with a path may not be enough, so consider a custom domain (Settings, Pages, Custom domain, then DNS records at your registrar) or a repo named `<username>.github.io` so the site is at the domain root.
7. Put the privacy policy URL (`.../privacy.html`) and website URL into Play Console (store listing and Data safety / App content).
