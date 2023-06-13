# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the current user information
+ `POST /api/users` - sign up

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `reservations`
+ `GET /api/reservations/:id` - returns a specific reservation
+ `POST /api/reservations` - creates a reservation
+ `PATCH /api/reservations/:id` - edit a reservation
+ `DELETE /api/reservation/:id` - remove a rservation

### `reviews`
+ `GET /api/reviews/:id` - return specific review
+ `POST /api/reviews/` - create a review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - delete a review

### `listings`
+ `GET /api/listings` - return listings index
+ `GET /api/listings/:id` - return specific listings
+ `POST /api/listings` - create a listing
+ `PATCH /api/listings/:id` - edit a listing
+ `DELETE /api/listings/:id` - delete a listing

