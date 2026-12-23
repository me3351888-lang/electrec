# ElectroStore — Electronics Store Website

A responsive front-end electronics store built with **HTML, CSS and vanilla JavaScript**. It has no database and needs no backend, so it can be hosted directly on GitHub Pages.

## Features
- Responsive home page and category sections
- Product catalog with category filtering and live search
- Add-to-cart and quantity controls
- Cart subtotal calculation
- Cart saved in browser `localStorage`
- Mobile navigation
- Demo checkout message (no real payment processing)

## Run locally
1. Extract the ZIP file.
2. Open `index.html` in a browser.
3. For the best development experience, use the VS Code Live Server extension.

## Publish on GitHub Pages
1. Create a new **public** repository on GitHub, for example `electrostore`.
2. Extract this project ZIP.
3. Upload the contents of the `ElectroStore` folder to the repository root. Make sure `index.html` is at the root, not inside another nested folder.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then click **Save**.
7. Wait for GitHub Pages to publish the site. The URL will look like `https://YOUR-USERNAME.github.io/electrostore/`.

## Customize products
Edit the `PRODUCTS` array in `js/products.js`. Each product has:
- `id`: unique number
- `name`: product title
- `category`: Phones, Laptops, Audio or Accessories
- `price`: numeric price
- `image`: image URL
- `tag`: optional badge text

## Important limitations
This is a front-end demo. Cart data is stored only in the visitor's browser. There are no user accounts, shared orders, admin dashboard, database or real payment processing. Those features require a backend and usually a database/payment provider.

Product photos are loaded from Unsplash, and the font is loaded from Google Fonts, so those assets require an internet connection.
