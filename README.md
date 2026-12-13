# FlashStory Chinese website

Static HTML and CSS for [flashstorychinese.com](https://flashstorychinese.com). The site has no dependency installation, build, lint, or test scripts.

## GitHub Pages

The existing Pages source is the repository root on `main`. Keep the `CNAME` and custom domain configuration. The canonical paths are `/`, `/privacy`, `/terms`, `/support`, `/delete-account`, and `/licenses`. GitHub Pages serves the flat `.html` files at both forms. Existing `.html` links and the `/confirm-email.html` auth handoff remain usable. For local preview, use a static server that resolves extensionless requests to `.html`.

After publishing, check each canonical path and existing `.html` URL over HTTPS, including the email return page. The current site accepts plain HTTP requests. Enable **Enforce HTTPS** in **Settings → Pages**, then verify that HTTP redirects to HTTPS. Use the canonical Privacy Policy, Support, and Marketing URLs in App Store Connect and the agreed EULA URL in the applicable subscription and listing metadata.

## Source assets

- `assets/brand/app-icon.png`, `reading-panda.webp`, and `library-landscape.jpg` come from the mobile repository’s iOS icon, Settings mascot, and light Library header. The sharing image uses the same art.
- `assets/previews/scarecrow-practice.jpg` crops the original Practice screen in `../.validation/recall-example-android.png` to show the card. The example sentence is in the Peter Rabbit release source. The capture is from an Android development build.

## Before App Store launch

- Capture the final iOS 1.0 Library, reader with a saved word, and Practice with a contextual illustration on an iPhone or iOS Simulator. Capture the same word in the reader and in Practice where possible. Use iPhone frames for the website and prepare the required App Store screenshot sets for the supported device families.
- Once the public listing resolves, replace the homepage’s release status and hero link with Apple’s official download badge and the verified App Store URL. The app displays localized subscription prices from StoreKit via RevenueCat. Verify those against App Store Connect before adding any prices to the site.
- Confirm that `support@flashstorychinese.com` receives mail. DNS verifies the domain’s mail routing, and mailbox delivery needs its own check.
- Review the Privacy Policy and App Store privacy answers against the release binary and production integrations. Confirm the legal operator identity and contact details, provider and diagnostic retention details, backups and deletion exceptions (including deletion confirmation records), children’s privacy, regional disclosures, and the final subscription terms or EULA. Complete an iOS dependency and content rights review for the chosen build and distribution territories. The published story sources on the Licenses page cite U.S. public-domain determinations.
