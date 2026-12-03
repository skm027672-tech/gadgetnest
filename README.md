# GadgetNest Bangladesh

Online shop and installable web app (PWA). Works online and offline.

## Files (all at repo root)
- index.html: page structure
- style.css: design and colors
- app.js: cart, checkout, admin panel, order tracking, promo codes
- products.js: sample products (edit here)
- icon.svg: app icon
- manifest.webmanifest: install settings
- sw.js: offline cache. CACHE name is bumped on every release (now gadgetnest-v5)
- preview.html: mobile and desktop preview of the site

## Admin PIN
The real admin PIN is checked on the Google Apps Script server. It is NOT stored in this repository, because this repository is public.
To change it: open the Apps Script project, change the PIN check, then Deploy > Manage deployments > Edit > New version > Deploy.

## Before going live
1. Set the admin PIN in Google Apps Script (see above).
2. Update phone number, address, delivery policy, and product details.
3. Replace the placeholder refund policy text in the FAQ.
