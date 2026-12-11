# Dan's Dough Balls V3 PWA foundation

Upload all files and folders in this package to the root of the GitHub Pages repository.

## Included
- Installable web app manifest
- App icons, Apple touch icon and maskable icon
- Service worker app-shell caching
- Offline launch and navigation fallback
- PWA install prompt where supported
- iPhone Add to Home Screen guidance
- Online/offline status indicator
- Automatic cache version cleanup
- Home-screen shortcuts for Dough, Timer and Journal

## Deploying an update
Change the `VERSION` value near the top of `sw.js` whenever cached files change. This forces the old cache to be cleaned up after the new service worker activates.

## GitHub Pages
Keep relative paths unchanged. The PWA is configured to run from either a custom domain or a GitHub project subpath.

## Gluten-free merge
Choose Wheat dough or Gluten-free dough on the Dough page. GF formulas are starting points for certified GF yeast pizza flour blends; follow product instructions and prevent cross-contact. All V3 screens and PWA assets are included.

## Dough Vision V4
Photo Check is manual observation, not automatic camera analysis. Starting and progress photos are resized and stored in local browser storage. Use a consistent transparent container and lighting. Recorded rise percentages are entered by the user, and readiness advice is guidance rather than a scientific measurement.

## V4.1 Dough Vision calibration
Select a straight-sided transparent container and add start/check photos. On each photo mark container rim, dough top and container bottom. Height ratio is normalised by container height to reduce photo scale differences. The calculated rise is an estimate based on user-placed lines, not automatic detection. Photo storage is unchanged in this build; a later IndexedDB migration is still needed.
