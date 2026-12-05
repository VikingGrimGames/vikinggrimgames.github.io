# Viking Grim Games website

Static HTML, CSS and JavaScript for https://vikinggrimgames.com. No database, paid dependencies, analytics, visitor accounts, forms or tracking cookies.

## Editing

The checked-in HTML is ready to serve with no build step. For shared templates, navigation and game content, edit `scripts/build.mjs`, then run `node scripts/build.mjs` from this repository. The script regenerates HTML, robots.txt and sitemap.xml. Styles live in `assets/site.css`; the mobile menu is in `assets/site.js`.

To add a game, add its details to the `games` array in the build script, add its route to the sitemap routes, and rebuild. Add an official Google Play link only once the app is published. Never invent a store package identifier.

The supplied studio logo is `assets/studio-logo.png`. The supplied game artwork is `assets/prism-path.png` and `assets/bug-hunter-title.png`. It appears on the game cards and detail pages, with the full artwork kept visible at all screen sizes.

## Cloudflare Pages

Project: `viking-grim-games`; preview hostname: https://viking-grim-games.pages.dev. The repository is connected to Cloudflare Pages with automatic production deployments from `main`.

- Connect this existing GitHub repository using **Git integration**, not Direct Upload.
- Project name: `viking-grim-games` (subject to availability).
- Production branch: `main`.
- Framework preset: None.
- Build command: `exit 0`.
- Build output directory: `/` (repository root).
- Use the Free plan. No Workers Functions or paid add-ons are needed.
- Enable automatic production deployments on pushes to main.
- Add BOTH `vikinggrimgames.com` and `www.vikinggrimgames.com` through Pages → Custom domains. Confirm existing DNS records before replacing any record. Preserve mail, verification and unrelated DNS records.
- Wait for domain and certificate activation and verify HTTPS on both hostnames.
- `_headers` supplies security headers on Cloudflare Pages; GitHub Pages does not apply it.
- Keep GitHub Pages running so its existing AdMob URL continues serving `app-ads.txt`.

## Verification and release checklist

- Preserve the existing root `app-ads.txt` exactly. Never put a login or browser challenge in front of it.
- Test the root, all page URLs, missing-page HTTP 404, sitemap.xml, robots.txt and app-ads.txt on each production hostname.
- Check a later main-branch commit triggers a new successful Cloudflare deployment with the same commit SHA.
- Verify navigation at desktop, tablet and mobile widths.
- Public support contact: support@vikinggrimgames.com, forwarded through Cloudflare Email Routing. Do not publish residential addresses or personal telephone numbers.
- Prism Path's recovered game policy is published at `/privacy/prism-path/`; its text lives in `content/prism-path-privacy.json`. The public contact and update date were changed on 3 December 2026. Bug Hunters still needs an approved game policy before release.
- Prism Path is unpublished; both game pages intentionally have no download link yet.

## Google Search Console

The site includes canonical URLs, descriptive page titles, metadata, Organization structured data, robots.txt and sitemap.xml. Once the domain is live, add a Domain property for `vikinggrimgames.com` in Search Console. Obtain Google's exact TXT verification value from the signed-in account and add it to Cloudflare DNS without removing existing records. Alternatively, preserve an HTML verification file provided by Google in the website root. Never create a guessed verification token. After ownership is verified, submit `https://vikinggrimgames.com/sitemap.xml`.

## Costs

This website is designed for Cloudflare Pages Free and a free GitHub repository. Existing domain renewal costs remain separate. Do not enable a paid plan or add-on without the owner's approval.

## Ludus Aeternus: Britannia

Added 5 December 2026. Game section: `/games/ludus-aeternus-britannia/`. Policy: `/privacy/ludus-aeternus-britannia/`; policy source: `content/britannia-privacy.json`. Covers Android version 0.1.3 (code 4), package `com.ludusaeternus.britannia`, with local saves and no ads, analytics or network permission. Reassess and update before adding advertising or online data processing. The game also needs an accessible in-app policy before review. The supplied courtyard artwork comes from the A03 game assets.
