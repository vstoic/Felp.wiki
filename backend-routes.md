## `HTML`
* GET /StaticPagesController#root

## API Endpoints

### `users`
* `GET /api/users` -returns the users information 
* `GET /api/users/:id` -returns the information of a particular user on a business page
* `POST /api/users` -signs up a new user

### `sessions`
* `POST /api/session` -logs in
* `DELETE /api/session` -logs out

### `businesses`
* `GET /api/businesses` - returns business index 
* `GET /api/businesses/:id` - returns business page 

### `reviews`
* `GET /api/businesses/:id/reviews` -returns all the reviews for a business
* `GET /api/reviews/:id` -returns a particular review for a business
* `POST /api/businesses/:id/reviews` -create a review for a business
* `PATCH /api/reviews/:id` -update a particular review
* `DELETE /api/reviews/:id` -delete a particular review