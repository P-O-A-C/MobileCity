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

Android:
Open the website in Chrome. Use the Install button if it appears, or Chrome menu > Install app / Add to Home screen.

iPhone:
Open the website in Safari > Share > Add to Home Screen.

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

LAYOUT UPDATE (v4):
- On desktop/tablet widths above 620px, the introduction video appears on the left and the contact/payment/location actions appear in a right-hand column.
- On narrow mobile screens, the layout stacks vertically for readability.
- Service-worker cache version updated to v4 so returning visitors receive the latest layout.
