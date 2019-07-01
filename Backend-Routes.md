## `HTML`
***
* GET / StaticPagesController#root
## API Endpoints
***
### `users`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out 
### `restaurants`
* `GET /api/restaurants` - returns restaurant search results (by name or location)
* `GET /api/restaurants/:id` - returns restaurant
### `reservations`
* `GET /api/reservations` - returns user's reservation history
* `DELETE /api/restaurants/:id` - cancel a reservation
### `reviews`
* `GET /api/restaurants/:id/reviews` - returns the restaurant's reviews
### `favorites`
* `GET /api/favorites` - returns user's favorite restaurants

