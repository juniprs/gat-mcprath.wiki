# HTML
 * `GET /StaticPagesController#root`

# API Endpoints
###  ```users```
 * ```GET /api/users/:id``` - return the user's own information if the user is logged in (user's show page)
 * ```POST /api/users``` - sign up user
###  ```session```
 * ```POST /api/session``` - log in user
 * ```DELETE /api/session``` - log out user
###  ```products```
 * ```GET /api/products``` - return all product listings
 * ```GET /api/products/:id``` - return selected product
###  ```cart```
 * (only available when the specific user is logged in)
 * ```GET /api/cart/:id``` - return the user's cart
 * ```POST /api/cart/:id``` - add product to cart
 * ```PATCH /api/cart/:id/``` - update the quantity of a specific product in the cart
 * ```DELETE /api/cart/:id/``` - remove a specific product from the cart
###  ```reviews```
 * ```GET /api/users/:user_id/reviews``` - return reviews the user has made (must be logged in)
 * ```PATCH /api/product/:product_id/reviews/:id``` - update a user's own review (must be logged in)
 * ```GET /api/products/:product_id/reviews``` - return reviews of a specific product
 * ```POST /api/products/:product_id/reviews``` - add review to a specific product (must be logged in)
 * ```DELETE /api/products/:product_id/reviews/:id``` - remove a user's own review (must be logged in)