## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
- `POST /api/users` - sign up

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `notes`
- `GET /api/notes` - returns notes (filtered by `data`/`params`)
- `GET /api/notes/:id` - returns note
- `POST /api/notes` - creates note
- `PATCH /api/notes/:id` - updates note
- `DELETE /api/notes/:id` - deletes note

### `notebooks`
- `GET /api/notebooks` - returns notebooks (filtered by `data`/`params`)
- `GET /api/notebooks/:id` - returns note
- `POST /api/notebooks` - creates note
- `PATCH /api/notebooks/:id` - updates notebook
- `DELETE /api/notebooks/:id` - deletes notebook

### `tags`
- `GET /api/tags` - returns tags (filtered by `data`/`params`)
- `POST /api/tags` - creates tag
- `PATCH /api/tags/:id` - updates tag
- `DELETE /api/tags/:id` - deletes tag

### `note_tags`
- `POST /api/:note_id/tags` - adds tag to note
- `DELETE /api/:note_id/tags/:tag_id` - removes tag from note