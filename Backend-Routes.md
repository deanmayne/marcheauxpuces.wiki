# HTML
* `GET / StaticPagesController#root`

# API Endpoints

## `users`
* `GET /api/users/:shopper_id/cart` - to show user cart, with or without products.
* `GET /api/users/:user_id` - to show user store and owned products.

## `products`
* `GET /api/products` - to show all products from any users store available on the site.
* `GET /api/products/:product_id` - to show individual product information.
* `POST /api/products` - to add a product to the site (will require a user_id as a parameter).