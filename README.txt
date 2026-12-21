MOBILE CITY PWA - GITHUB PAGES

Upload every file in this folder to the ROOT of the GitHub repository P-O-A-C/MobileCity.

Files:
- index.html: main page (recommended GitHub Pages home page)
- MobileCity.html: compatibility redirect to index.html for the previous URL
- manifest.json: installable app settings
- service-worker.js: offline cache and PWA support
- mobile-city-bg.webp: compressed background artwork for faster loading
- icon-192.png, icon-512.png, icon-512-maskable.png: app icons

After uploading, open:
https://p-o-a-c.github.io/MobileCity/

PWA INSTALLATION:
The visible in-page install prompt has been removed. The PWA manifest and service worker remain enabled. Visitors can still use the browser menu (Chrome: Install app / Add to Home screen; Safari: Share > Add to Home Screen).

VIDEO:
- The introduction video is included as mobilecity.mp4 in the repository root.
- index.html displays it in the existing Discover Mobile City video section.
NOTES:
- Facebook and Vodafone Cash are still placeholders because their official details were not supplied.
- InstaPay currently copies the supplied phone number. It does not initiate a payment.
- GitHub Pages must be served over HTTPS for PWA installation/service worker support.

DESIGN UPDATE:
- Added the dark neon-blue handwritten Mobile City background with a dark overlay for text readability.
- Added a glowing animated download arrow to the install button.
- Background artwork is compressed to WebP to reduce download size.

LAYOUT UPDATE (v5):
- On desktop/tablet widths above 620px, the introduction video is on the left, the branch location card is directly below the video, and the contact/payment buttons are stacked vertically on the right.
- On narrow mobile screens, the video and its location card appear first, followed by the vertically stacked contact/payment buttons.
- Removed the in-page Install Mobile City bar and iPhone install instructions; PWA installation support remains enabled through the browser menu.
- Service-worker cache version updated to v5 so returning visitors receive the latest layout.
\nLATEST UPDATE v6: Mobile layout keeps the video on the left and stacks the four action buttons vertically on the right. Branch location appears directly under the video. Removed the in-page install/add button; cache version bumped to v6 so phones fetch the updated layout.\n