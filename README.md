# Paradise Nursery

**Paradise Nursery** is an online plant shop built with React and Redux Toolkit.

## Project Overview
Paradise Nursery is a shopping application where users can browse a wide variety of
houseplants — air purifying, aromatic, and medicinal plants — add them to a shopping
cart, adjust quantities, and view the total cost before checkout.

## Features
- **Landing page** with a background image, company introduction, and a *Get Started* button.
- **Product listing page** with plants grouped into categories, each with a thumbnail, name, description and price.
- **Add to Cart** button that is disabled once the plant has been added.
- **Navigation bar** with a cart icon showing the total number of items in the cart.
- **Shopping cart page** showing each plant's thumbnail, name, unit price, subtotal, and the total cart amount,
  with increase / decrease / delete buttons, a *Continue Shopping* button and a *Checkout* button (Coming Soon).

## Technologies
- React (Vite)
- Redux Toolkit / React-Redux
- CSS

## Getting Started
```bash
npm install
npm run dev
```

## Deployment
The app is deployed to GitHub Pages with the GitHub Actions workflow in `.github/workflows/deploy.yml`.
