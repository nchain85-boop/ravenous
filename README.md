# Ravenous Coffee Shop: concept website

A mobile-first, single-page concept site for Ravenous, 12 Cannon Street, Preston, built to pitch to the owner.

## Files
- `index.html`: the page, with LocalBusiness (`CafeOrCoffeeShop`) JSON-LD in the `<head>`
- `styles.css`: all styles (tokens at the top)
- `assets/`: real photos from the shop (JPG plus WebP)
- `design-tokens.md`: colours, fonts and section order taken from the shopfront and printed menu

## Deploy
No build step. Drag the folder onto Netlify or Cloudflare Pages, or enable GitHub Pages on the `main` branch.

## Before going live
Confirm with the owner: the V / VG tags (the printed menu marks dishes "(VE)"), the allergen and gluten-free wording, the parking tip and holiday hours. Then remove the concept banner and the `robots` noindex tag (and `robots.txt`), and add the live URL to the JSON-LD.

Menu and prices come from the printed menu. Opening hours come from public listings (Visit Preston, Wanderlog) and should be confirmed with the owner.
