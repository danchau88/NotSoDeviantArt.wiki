# Backend Routes

## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users`
* `POST /api/users`
* `SHOW /api/users/:id` 
* `DELETE /api/users/:id` 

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
* `GET /api/deviations/:deviation_id/comments` (do we have to include the deviation the comments are on?)
* `GET /api/comments/:id` 
* `POST /api/comments` 
* `PATCH /api/comments/:id` 
* `DELETE /api/comments/:id` 

### `favorites`
* `GET /api/users/:user_id/favorites`
* `GET /api/users/:user_id/favorites/:id` (I don't know if I need this yet)
* `POST /api/users/:user_id/favorites`
* `DELETE /api/users/:user_id/favorites/:id` (not sure on the :id for this)

### `watchers`
* `GET /api/users/:user_id/watchers` - gets all watchers a user has
* `POST /api/users/:user_id/watchers` - watch a user? (not sure on this)
* `DELETE /api/users/:user_id/watchers` - remove watchers or unwatch? (not sure on this)

### `likes`
* `POST /api/comments/:comment_id/likes`
* `DELETE /api/comments/:comment_id/likes` 

### `notes` 
(not completely sure how this works honestly)
* `GET /api/users/:user_id/favorites`
* `GET /api/notes/:id` 
* `POST /api/notes` 
* `PATCH /api/notes/:id` 
* `DELETE /api/notes/:id` 
 
