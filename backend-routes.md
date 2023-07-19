# Backend Routes

## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information
* `POST /api/users` - sign up

### `session`
* `GET /api/session` - restore session
* `POST /api/session` - log in user
* `DELETE api/session` - log out user

### `listings` 
* `GET /api/listings` - returns relevant listings (filtered by data/params)
* `GET /api/listings/:id` - returns listing
* `POST /api/listings` - creates a listing
* `PATCH /api/listings/:id` - edit a listing
* `DELETE /api/listings/:id` - remove a listing

### `reservations`
* `GET /api/reservations` - returns current user's reservations
* `GET /api/reservations/:id` - returns reservation
* `POST /api/listings/` - create a reservation
* `PATCH /api/reservations/:id` - edit a reservation
* `DELETE /api/reservations/:id` - remove a reservation

### `reviews`
* `POST /api/reviews` - write a review for a listing
* `DELETE /api/reviews` - delete a review
