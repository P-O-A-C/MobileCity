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
The page currently keeps the video placeholder. When ready, add mobilecity.mp4 to this same repository root and replace the video placeholder section in index.html with:
<video controls playsinline preload="metadata" style="width:100%;height:100%;object-fit:cover;border-radius:16px;">
  <source src="./mobilecity.mp4" type="video/mp4">
</video>

NOTES:
- Facebook and Vodafone Cash are still placeholders because their official details were not supplied.
- InstaPay currently copies the supplied phone number. It does not initiate a payment.
- GitHub Pages must be served over HTTPS for PWA installation/service worker support.

DESIGN UPDATE:
- Added the dark neon-blue handwritten Mobile City background with a dark overlay for text readability.
- Added a glowing animated download arrow to the install button.
- Background artwork is compressed to WebP to reduce download size.
