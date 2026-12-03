# GadgetNest Bangladesh

Online shop and installable web app (PWA).

## Files (all at repo root)
- index.html: page structure
- style.css: design and colors
- app.js: cart, checkout, admin panel logic
- products.js: sample products (edit here)
- icon.svg: app icon
- manifest.webmanifest: install settings
- sw.js: offline cache (bump CACHE name in sw.js after every change)

## Before going live
1. Set a new admin PIN in the Google Apps Script (the real login check).
2. Replace CHANGE-ME-TO-A-SECRET in app.js with the same PIN (used only without the order server).
3. Update phone number, address, and product details.
