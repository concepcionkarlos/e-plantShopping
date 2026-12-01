# Paradise Nursery Shopping Application (e-plantShopping)

Front end of **Paradise Nursery**, an online house plant shop, built with React, Redux Toolkit and Vite.
Final project based on the [IBM Skills Network starter code](https://github.com/ibm-developer-skills-network/e-plantShopping).

**Live app:** https://concepcionkarlos.github.io/e-plantShopping/

## Features

- **Landing page:** background image, company name, information about the company and a Get Started button.
- **Product listing page:** 30 plant cards in five categories, each with a thumbnail, name, description, price and Add to Cart button. The button is disabled while the plant is in the cart.
- **Shopping cart page:** unit price and total for each plant, increase, decrease and delete buttons, total number of plants, total cost, Continue Shopping and Checkout (Coming Soon).
- **Header:** links to Home, Plants and Cart, with a cart icon that shows the number of plants in the cart.

## Project structure

| File | Purpose |
|---|---|
| `src/App.jsx`, `src/App.css` | Landing page and its background image |
| `src/AboutUs.jsx` | Company information |
| `src/ProductList.jsx` | Header and product listing page |
| `src/CartItem.jsx` | Shopping cart page |
| `src/CartSlice.jsx`, `src/store.js` | Redux cart slice and store |

## Run locally

```bash
npm install
npm run dev
```

## Deploy to GitHub Pages

```bash
npm run deploy
```

## Author

**JCConcepcion** (Juan Carlos Concepcion Ametller)

## License

Apache License 2.0. See [LICENSE](LICENSE).
