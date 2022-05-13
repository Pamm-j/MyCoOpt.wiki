# My Co-opt Backend Routes
## HTML
`GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `equipment`
* `GET /api/equipment` - returns all relevant pieces of equipment
* `GET /api/equipment/:id` - returns a specific equipment
  * equipment will also display all the reviews on that item's show page

### `reviews`
* `POST /api/equipment/:id/reviews` - creates a review for an item
* `PATCH /api/reviews/:id` - edits a review
* `DELETE /api/reviews/:id` - deletes a review

### `cart_items`
* `POST /api/cart_items` - creates a cart item
* `PATCH /api/cart_items/:id` - edits a cart item
* `DELETE /api/cart_items/:id` - removes a cart item
* `GET /api/cart_items/:user_id` - gets a users cart items

### `categories`
* `GET /api/categories` - returns all relevant categories
* `GET /api/categories/:id` - returns a specific category