# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users:id` - returns the user information such as favorite restaurants and past orders
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `restaurants`
+ `GET /api/restaurants` - returns relevant restaurants based on filters (filtered by `data`/`params`)
+ `GET /api/restaurant/:id` - returns one restaurant

### `orders`
+ `POST /api/orders` - creates an order
+ `PATCH /api/orders/:id` - edits an order


### `reviews`
+ `POST /api/restaurants/:restaurant_id/reviews` - creates a review
+ `PATCH /api/restaurants/:restaurant_id/review` - edits a review
