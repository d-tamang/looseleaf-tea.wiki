## HTML

`GET /` - StaticPagesController#root

## API Endpoints

## `users`
* `POST /api/users` - create account

## `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

## `teas`
* `GET /api/teas` - returns all teas
* `GET /api/teas/black` returns all black teas
* `GET /api/teas/green` returns all green teas
* `GET /api/teas/herbal` returns all herbal teas
* `GET /api/teas/type/:id` - returns specific tea of type black, green, or herbal

## `reviews`
* `POST /api/reviews` - post a review under a specific tea
* `UPDATE /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - delete a review

## `cart_items`
* `POST /api/cart_items` - add to current user's cart
* `GET /api/cart_items` - returns current user's cart items
* `DELETE /api/cart_items/:id` - remove specific cart item