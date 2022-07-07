# Backend Routes
## HTML

- `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users/:id` - user profile
- `POST /api/users` - sign up

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `listings`
- `GET /api/listings` - returns relevant listings (filtered by data/params)
- `GET /api/listings/:id` - returns listing
(bonus: POST, PATCH and DELETE can be added as part of host functionality) 

### `reservations`
- `POST /api/reservations` - make a reservation for a listing
- `PATCH /api/reservations` - edit a reservation
- `DELETE /api/reservations/:id` - cancel a reservation

### `reviews`
- `POST /api/reviews` - review a listing
- `DELETE /api/reviews/:id` - delete a review

Note: reservations and reviews does not include a GET route because we will have these routes render the api/listings/show.json.jbuilder view (bonus: part of api/users/show.json.jbuilder view). See [Sample State](https://github.com/xlucyluo/mybnb/wiki/sample-state).
