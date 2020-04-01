# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
- `POST /api/users` - Creates a new user and adds them to the database.
- `EDIT /api/users/:id` - Edits the user vitals at the given wildcard if wildcard matches current_user.

### `session`
- `POST /api/session` - Log in
- `DELETE /api/session` - Log out

### `routes`
- `GET /api/routes` - Returns relevant routes (filtered by `params`)

### `photos`
- `POST api/routes/:route_id/photos/` - Creates a photo at attached to the given route.
- `DELETE api/routes/:route_id/photos/:id` - Deletes the given photo.

### `comments`
- `GET api/routes/:route_id/comments/` - Returns all attached to given route.
- `POST api/routes/:route_id/comments/` - Creates a new comment attached to given route.
- `PATCH api/routes/:route_id/comments/:id` - Edits the comment attach to a route.
- `DELETE api/routes/:route_id/comments/:id` - Removes the comment from the route.
- `GET api/routes/:route_id/photos/:photo_id/comments` - Returns all comments attached to given photo.
- `POST api/routes/:route_id/photos/:photo_id/comments` - Creates a new comment attached to given photo.
- `PATCH api/routes/:route_id/photos/:photo_id/comments/:id` - Edits comment attached to given photo.
- `DELETE api/routes/:route_id/photos/:photo_id/comments/:id` - Deletes comment attached to given photo.
