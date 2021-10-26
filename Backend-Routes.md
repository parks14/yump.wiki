# Backend Routes
## HTML
* `GET /StaticPagesController#root`
## API Endpoints
### `users`
* `GET / api/users` - returns information of users that wrote reviews for the business
* `GET /api/users/:id` - returns information of a single user, their reviews 
* `POST /api/users` - sign up a new user, returns the new user's current information
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `businesses`
* `GET /api/businesses` - returns a list of businesses relevant to search result
* `GET /api/businesses/:id` - returns information of a single business
### `reviews`
* `GET /api/businesses/:id/reviews` - returns all the reviews for a single business 
* `GET /api/businesses/:id/reviews/:id` - returns a single review for a single business
* `POST /api/businesses/:id/reviews` - create a review for a business
* `PATCH /api/businesses/:id/reviews/:id` - update a review for a business
* `DELETE /api/businesses/:id/reviews/:id` - delete a review for a business