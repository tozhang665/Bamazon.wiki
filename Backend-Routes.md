# HTML
* `GET /` `StaticPagesController#root` 

## API Endpoints
`Users`
* `POST /api/users` - register a user

`Session`
* `POST /api/session` - Log In
* `DELETE /api/session` - Log Out

`Products`
* `GET /api/products` - products index page
* `POST /api/products` - create a posting
* `GET /api/products/:product_id` - product show page

`Cart`
* `GET /api/cart/:user_id` - Cart Index Page

`Product_in_cart`
* `POST /api/product_in_cart/:cart_id` - add item to cart