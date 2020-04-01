# Backend Routes

## HTML
-- `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
- `POST /api/users` - creates a new user and adds them to the database.
- `EDIT /api/users/:user_id` - edits the user vitals at the given wildcard if wildcard matches current_user

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out