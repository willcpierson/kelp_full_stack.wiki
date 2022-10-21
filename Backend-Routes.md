### Backend Routes

## HTML
- `GET/` - `StaticPagesController#root`

## API Endpoints
`users`
- `GET /api/users` - returns users information
- `POST /api/users` - signs up a user

`session`
- `POST /api/session` - logs user in
- `DELETE /api/session` - logs user out

`businesses`
- `GET /api/businesses` - returns all businesses
- `GET /api/businesses/:type` returns all businesses of specific type
- `GET /api/businesses/:id` returns specific business with matching id

`reviews`
- `GET /api/reviews` - returns all reviews
- `POST /api/reviews` - creates a review
- `PATCH /api/reviews/:id` - updates a review, body text only
- `DELETE /api/reviews/:id` - deletes a review