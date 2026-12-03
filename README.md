# GadgetNest Bangladesh

Online shop and installable web app (PWA). Works online and offline.

## Files (all at repo root, no folders needed)
- index.html: page structure
- products.js: icons, image helper, sample products (edit products here). Loads first.
- app.js: cart, checkout, admin panel, order tracking, promo codes, FAQ, site editing
- style.css: design, colors, mobile app layout
- icon.svg: app icon
- manifest.webmanifest: install settings
- sw.js: offline cache. CACHE name is bumped on every release (now gadgetnest-v6)
- preview.html: mobile and desktop preview

## Admin
- Admin PIN is checked on the Google Apps Script server. It is NOT stored in this public repository.
- To change the PIN: open the Apps Script project, change the PIN check, then Deploy > Manage deployments > Edit > New version > Deploy.
- After admin login, press "সাইট এডিট করুন" to edit any text on the page. Press Save when done.
- Text edits are stored in the browser of the admin device. Public visitors need a server database to see the same text.

## Before going live
1. Set the admin PIN in Google Apps Script.
2. Update phone number, address, delivery policy, and product details.
3. Replace the placeholder refund policy text in the FAQ.
4. Replace the payment wordmarks with official bKash, Nagad, Rocket logos if your brand guidelines require it.
