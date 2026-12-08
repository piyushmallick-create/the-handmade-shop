# The Handmade Shop

A responsive handmade-products storefront built with HTML5, CSS3 and vanilla JavaScript.

## Author
Piyush Mallick – Section (C) – Student ID -2610412440

## Run the website
1. Extract `the-handmade-shop.zip`.
2. Open the `the-handmade-shop` folder.
3. Double-click `index.html`, or use VS Code Live Server for the best development experience.

No build tools or package installation are required.

## Description
The Handmade Shop is a front-end website for an online handmade products store. Visitors can browse products, search and filter them, add items to a cart or wishlist, and complete a demo checkout. It was built as a college web development project.

## Technologies Used
- HTML5
- CSS3
- JavaScript (`app.js`)
- Browser `localStorage` for saving cart, wishlist and demo data.

## Main features
- Responsive homepage, product collection, category browsing and product detail views.
- Product search, category and price filters, and sorting.
- Wishlist and shopping cart saved with `localStorage`.
- Quantity changes, subtotal, delivery fee and checkout order summary.
- Demo customer registration/login, account page and order history.
- About and contact pages, newsletter interaction and responsive navigation.
- Admin demo for product CRUD, order status updates, customers and sales totals.
- Sample products and image URLs included.

## Demo routes
- `#home` — Home
- `#shop` — Shop
- `#product/1` — Product detail example
- `#cart` — Shopping bag
- `#checkout` — Checkout
- `#account` — Register / log in
- `#wishlist` — Wishlist
- `#about` — About
- `#contact` — Contact
- `#admin` — Admin dashboard

## Important demo limitations
This is a front-end coursework/demo project. Data is stored in the current browser using `localStorage`. Login credentials are not securely hashed, orders are not sent to a server, contact/newsletter forms do not send messages, and payment options are placeholders. Do not use real customer information or real passwords. A production store needs a secure backend, database, authentication, server-side stock/order validation, payment gateway integration and a real maps embed.

## Editing products
Open the Admin demo from the footer or visit `#admin`. Add, edit or delete products. Changes remain in the same browser until local storage is cleared. Product images are remote Unsplash URLs and require an internet connection.