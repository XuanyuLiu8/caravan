# Caravan — Online Marketplace

A responsive e-commerce marketplace storefront built as a single, self-contained web page.
No frameworks, no build step, and no external image assets — open the file and it just works.

**Live demo:** https://your-username.github.io/caravan/

> Replace `your-username` above with your GitHub username after you enable GitHub Pages (see _Deploy_ below).

## Screenshots

Add one or two screenshots here so the repo shows the UI at a glance, e.g.:

```
![Home](screenshots/home.png)
![Catalog](screenshots/catalog.png)
```

(Take screenshots of your live page, drop them in a `screenshots/` folder, and commit them.)

## Features

- Product catalog with 32 items across 6 categories (Electronics, Fashion, Home & Living, Beauty, Sports, Accessories)
- Real-time search across product names, brands, and categories
- Filtering by category, price range, rating, and brand, with active-filter chips and clear-all
- Six sort options: featured, best-selling, top-rated, price (low/high), and newest
- Slide-in shopping cart with quantity steppers, remove, subtotal/total, and a free-shipping progress bar
- Wishlist with a "wishlist only" view
- Quick-view product modal with quantity selector and add-to-cart
- Flash-sale section with a live countdown and "% claimed" indicators
- Toast notifications for cart, wishlist, and other actions
- Fully responsive, from a 1320px desktop layout down to 390px mobile
- Keyboard and screen-reader friendly: ARIA labels, Escape-to-close, focus states, and scroll-locking overlays

## Tech

- Plain **HTML5, CSS3, and JavaScript (ES6+)** — no dependencies, no bundler
- All product imagery is **hand-drawn inline SVG**, so nothing breaks if an asset fails to load
- Typography via Google Fonts (Fraunces + Hanken Grotesk) with a system-font fallback
- State is kept in memory; the UI is rendered and updated entirely client-side

## Run locally

No build step required. Either:

- Double-click `index.html` to open it in your browser, **or**
- Serve the folder and open the local URL:

  ```bash
  python3 -m http.server 8000
  # then open http://localhost:8000
  ```

## Deploy (GitHub Pages)

1. Push this repository to GitHub (the file must be named `index.html` at the repo root).
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Choose branch **`main`** and folder **`/ (root)`**, then **Save**.
4. Wait 1–2 minutes, then open `https://your-username.github.io/caravan/`. Anyone can visit that URL.

Tip: name the repository `your-username.github.io` to publish at the root domain
`https://your-username.github.io/` instead (one such repo per account).

## Notes

This is a front-end demo. Account, checkout, and a few footer/support links are placeholders —
they show a "coming soon" toast rather than navigating, since there is no backend. The cart
resets on page reload for the same reason.

## License

Released under the MIT License. See [LICENSE](LICENSE).
