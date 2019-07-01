## HTML
***
* GET / StaticPagesController#root
## API Endpoints
***
### `users`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out 
### `restaurants`
* `GET /api/restaurants` - returns restaurant search results (by name, location, or cuisine)
* `GET /api/restaurants/:id` - returns a restaurant
### `reservations`
* `GET /api/reservations` - returns user's reservation history
* `POST /api/restaurants/:id/reservation` - make a reservation
* `DELETE /api/reservations/:id` - cancel a reservation
### `reviews`
* `GET /api/restaurants/:id/reviews` - returns the restaurant's reviews
* `POST /api/reviews` - write a review
* `DELETE /api/restaurants/:id/review` - delete a review (made by the user)
* `PATCH /api/reviews/:id` - edit a review (made by the user)
### `tags`
* `GET /api/restaurants/:id/tags` - returns the restaurant's tags
* `POST /api/tags` - create a tag
### `favorites`
* `GET /api/favorites` - returns user's favorite restaurants
* `POST /api/restaurants/:id/favorites` - favorite a restaurant
* `DELETE /api/restaurants/:id/favorites` - unfavorite a restaurant

