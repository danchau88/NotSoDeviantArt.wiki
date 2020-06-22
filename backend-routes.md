# Backend Routes

## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users`
* `POST /api/users`
* `DELETE /api/users/:id` --(optional: only for the user them-self) 

### `session`
* `POST /api/session`
* `DELETE /api/session` (is this supposed to be ruby snake-cased?)

### `deviations`
* `GET /api/deviations` 
* `GET /api/deviations/:id` 
* `POST /api/deviations` 
* `PATCH /api/deviations/:id` 
* `DELETE /api/deviations/:id`

### `comments`
(what about the author_id?)
* `POST /api/deviation_id/comments` 
* `PATCH /api/deviation_id/comments/:id` 
* `DELETE /api/deviation_id/comments/:id` 

### `favorites` 
(not sure on this)
* `POST /api/users/:user_id/favorites`
* `DELETE /api/users/:user_id/favorites/:id`

### `watchers`
* `POST /api/users/:user_id/watchers` 
* `DELETE /api/users/:user_id/watchers` 

### `likes`
* `POST /api/comments/:comment_id/likes`
* `DELETE /api/comments/:comment_id/likes` 

### `notes` 
* `POST /api/notes` 
* `PATCH /api/notes/:id` 
* `DELETE /api/notes/:id` 
 
