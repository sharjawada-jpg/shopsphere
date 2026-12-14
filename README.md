# ShopSphere

An online store for Pakistan: products in rupees, search and filters, wishlist, cart, checkout with cash on delivery or SadaPay transfer, city and area search, delivery charges, order tracking, seller accounts, a store owner page, and dark mode.

## Files

- `index.html` – the page
- `style.css` – all styles
- `script.js` – the app
- `images/` – product photos, logo and icon
- `assets/` – extra code loaded only when needed (city and area lists, QR code, demo data)

## This is a demo version

This website runs entirely in the browser. Orders, accounts, reviews and seller listings are saved in the visitor's own browser (localStorage), not on a server. No real payments or emails are sent. The SadaPay account shown at checkout is a placeholder.

The full store, with a server, database, real sign-in, order emails and an owner order screen, is a separate project (React + Express).

## Publish on GitHub Pages

1. Upload these files to a GitHub repository.
2. Open **Settings → Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
3. After a minute the store is at `https://<your-username>.github.io/<repository-name>/`.

Open it through a web address. Double-clicking `index.html` won't work, because browsers block `script.js` from `file://`. To try it on your computer, run `python -m http.server` in this folder and open http://localhost:8000.

Place suggestions © OpenStreetMap contributors (ODbL), via Overture Maps.
