# HTML
* `GET / StaticPagesController#root`

# API Endpoints

## `users`
* `GET /api/users/:shopper_id/cart` - to show user cart, with or without products.
* `GET /api/users/:user_id` - to show user store and owned products.

## `products`
* `GET /api/products` - to show all products from any users store available on the site.
* `GET /api/products/:product_id` - to show individual product information.
* `GET /api/products/:owner_id` - to show individual product information owned by a specific user.
* `POST /api/products` - to add a product to the site (will require a user_id as a parameter).

## `reviews`
* `GET /api/reviews/:user_id` - to show all reviews for a specific user store.
* `GET /api/reviews/:product_id` - to show all reviews for a specific product.
* `GET /api/reviews/:review_id` - to show an individual review by its id.
* `POST /api/reviews` - to add a review to the site (will require a user_id as a parameter).