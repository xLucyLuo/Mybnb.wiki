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
- `POST /api/listings` - creates a listing
- `PATCH /api/listings/:id` - edit a listing
- `DELETE /api/listings/:id` - remove a listing

### `reservations`
- `POST /api/likes` - make a reservation for a listing
- `DELETE /api/likes/:id` - cancel a reservation for a listing

Note: reservations does not include a GET route because we will have these routes render the api/listings/show.json.jbuilder view. See [Sample State](https://github.com/xlucyluo/mybnb/wiki/sample-state).
