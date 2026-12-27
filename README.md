# Lukman Store: game accounts and services, QRIS payment

A static site (vanilla HTML + CSS + JS, no framework, no external fonts).
Live on Vercel, project `lukman-store`. Design direction: `DESIGN.md`.

Live: https://lukman-store.vercel.app

## Files

- `index.html`: store structure and content
- `styles.css`: all styling
- `app.js`: **product data + WhatsApp number + cart** (the only file that needs editing)
- `qris-qr.jpg`: the official Lukman Store QRIS code, cropped from an A5 print
- `vercel.json`: security headers

## What to fill in

1. **Store WhatsApp number**: set in `app.js` as `waNumber`.
2. **Game accounts**: add, edit, or remove entries in the `PRODUCTS` array in
   `app.js` (name, game, specifications, price; stock is always 1 because each
   account is unique). For an account photo/screenshot, add an
   `img: "file-name.jpg"` field and put the image file in this folder.
3. **Services**: 7 services live in `index.html`, section `#jasa` (MLBB rank
   boosting + 6 website services). Edit the list there; prices are quoted via
   WhatsApp (no fixed price).

## Redeploy after editing

Edit the files in this folder, then redeploy to Vercel (project
`lukman-store`, production target): same files, new deployment.

## Business verification

A screenshot of this page (home + Pay QRIS section + product list) works as
proof of business: store name, QRIS code, product list with stock, and how to
order are all visible on one site.

## Copy note

The site never names a payment provider, only "QRIS". Do not add a provider
name to the site copy.
