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
* `POST /api/restaurants/:id/reservation` - make a reservation
* `DELETE /api/restaurants/:id/reservation` - cancel a reservation
### `reviews`
* `GET /api/restaurants/:id/reviews` - returns the restaurant's reviews
* `POST /api/restaurants/:id/review` - write a review
* `DELETE /api/restaurants/:id/review` - delete a review (made by the user)
* `PATCH /api/restaurants/:id/review` - edit a review (made by the user)
### `favorites`
* `GET /api/favorites` - returns user's favorite restaurants

