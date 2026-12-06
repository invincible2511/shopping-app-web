# shopping-app-web

Angular learning project (2023): the frontend of a small online shopping application (ShoppinGO), with product search, categories, product pages, a cart, checkout and a retailer panel.

The Spring Boot backend lives in a separate repository: [shopping-app-api](https://github.com/invincible2511/Online-Shopping-Website) (currently named `Online-Shopping-Website`).

## What it does

- Home page with a carousel and category links.
- Product search from the navbar and product listing by category, both served by the backend.
- Product detail page with "add to cart". The cart is kept in the browser's `localStorage`.
- Checkout posts the order to the backend, then shows an order summary.
- Customer registration form, retailer login and a retailer panel that lists the retailer's products.

## Screenshots

Home page
![Home page](https://user-images.githubusercontent.com/127041189/227635106-71bc7ae1-3538-485b-be5a-6f5a8e3208be.png)

Product search
![Product search](https://user-images.githubusercontent.com/127041189/227635452-e28cf227-878a-49dc-873f-5b43c9650a17.png)
![Search results](https://user-images.githubusercontent.com/127041189/227635467-3ec0de39-47e8-451b-8271-9c5d0ae10a2b.png)

Product details
![Product details](https://user-images.githubusercontent.com/127041189/227635687-7593eb13-0ae5-4a76-9add-919554528a31.png)

Cart
![Cart](https://user-images.githubusercontent.com/127041189/227636042-732a9a10-3392-4e82-a10c-4a001423095c.png)

Checkout
![Checkout](https://user-images.githubusercontent.com/127041189/227636209-da25c91c-d977-4242-874a-61165724151f.png)

Order confirmation
![Order confirmation](https://user-images.githubusercontent.com/127041189/227636640-497c38d8-e606-4510-9ad7-6684048ec19d.png)

Customer login
![Customer login](https://user-images.githubusercontent.com/127041189/227636808-07955ef9-2d5c-4afd-9e94-a0f4160b538c.png)

Retailer login
![Retailer login](https://user-images.githubusercontent.com/127041189/227636962-328e8a69-3b1a-4e9b-9df0-3d6d586c8ffd.png)

## Tech stack

Angular 15, TypeScript, Bootstrap and MDB UI Kit (loaded from CDNs in `src/index.html`), ng-bootstrap.

## How to run

Prerequisites: Node.js 16 or 18 (Angular 15), and the backend running on `http://localhost:8080`.

```bash
npm install
npm start          # ng serve, http://localhost:4200
```

The backend URL is hardcoded as `http://localhost:8080` in each component that calls it.

## Project structure

```
src/app/
  app-routing.module.ts       routes
  Components/
    home/ navbar/ footer/     layout and landing page
    category/ categories/     category list and products in a category
    products/ product-detail/ product listing and detail, add to cart
    cart/ checkout/ order-details/   cart (localStorage), order placement, summary
    Login/                    customer, retailer and admin login forms
    Register/                 customer and retailer registration forms
    Panel/                    customer dashboard, retailer panel, admin page
src/assets/Carousels/         carousel and product images
```

## Notes and limitations

- This was a learning project and is not production-ready.
- Customer login does not call the backend: it navigates to the dashboard with the entered email.
- Customer registration posts to `/user/register`, which is commented out in the backend.
- Retailer login stores the retailer's email and password in `sessionStorage` so the panel can request the product list.
- `tailwindcss` is installed and configured but its directives are commented out in `src/styles.css`.
- The generated `*.spec.ts` files were not extended into real tests.
