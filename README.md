# Web_Project: PHP online store

A small online store written in plain PHP with MySQL. Visitors can sign up, log in, browse products, add them to a cart and reach a checkout page.

## Features

- Sign up and log in (session based), log out
- Home page listing products from the database, product detail page
- Add to cart (quantity increases if the item is already in the cart), remove from cart
- Cart and checkout pages that total the items in the cart

## Stack

PHP (PDO with prepared statements), MySQL, HTML/CSS.

## Run locally

1. Install XAMPP/WAMP or any PHP + MySQL setup.
2. Run `Qurey.txt` in MySQL. It creates the `store_db` database with the `clients`, `products` and `cart_items` tables and inserts 12 sample products.
3. Put the project folder in the web server root. The code connects to `localhost` as `root` with an empty password (edit the PDO lines to change that).
4. Open `Home.php`.

## Note

This was a learning project. Passwords are stored as plain text and checkout does not take payment, so it is not meant for real use.
