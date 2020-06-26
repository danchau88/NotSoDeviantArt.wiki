Welcome to the NotSoDeviantArt wiki!

## `users`
|    column name    |   data type   |          details           |
| ----------------- |:-------------:| --------------------------:|
| `id`              | integer       | not null, primary key      |
| `username`        | string        | not null, indexed, unique  |
| `email`           | string        | not null, indexed, unique  |
| `DOB`             | date          | not null                   |
| `session_token`   | string        | not null, indexed, unique  |
| `password_digest` | string        | not null                   |
| `created_at`      | datetime      | not null                   |
| `updated_at`      | datetime      | not null                   |
| `views`(optional) | integer       | not null                   |
| `title`(optional) | string        | (optional)                 |

## **`deviations`**
|    column name    |   data type   |           details              |  
| ----------------- |:-------------:| ------------------------------:|
| `id`              | integer       | not null, primary key          |
| `title`           | string        | not null, indexed, unique      |
| `description`     | text          | not null                       |
| `artist_id`       | integer       | not null, indexed, foreign_key |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |
| `views`(optional) | integer       | not null                       |
* Users has_many deviations through `artist_id`. 

## **`comments`**
|   column name   |   data type   |            details             |  
| --------------- |:-------------:| ------------------------------:|
| `id`            | integer       | not null, primary key          |
| `author_id`     | integer       | not null, indexed, foreign_key |
| `body`          | text          | not null                       |
| `deviation_id`  | integer       | not null, indexed, foreign_key |
| `parent_id`     | integer       | optional                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* Users have many comments through `author_id`.
* Deviations have many comments though `deviation_id`.

## **`likes`**
|   column name   |   data type   |            details             |  
| --------------- |:-------------:| ------------------------------:|
| `id`            | integer       | not null, primary key          |
| `likeable_id`   | integer       | not null, indexed, foreign_key |
| `likeable_type` | string        | not null, indexed, foreign_key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* Polymorphic association for deviations and comments.
* Likes are administered by through-association to users as `liker_id`.
* Can like deviations and comments.

## **`favorites`**
|   column name   |   data type   |            details             |  
| --------------- |:-------------:| ------------------------------:|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign_key |
| `deviation_id`  | integer       | not null, indexed, foreign_key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* Users can favorite deviations through `user_id`.
* Deviations can be marked as a favorite through `deviation_id`.

## **`watchers`**
|   column name   |   data type   |            details             |  
| --------------- |:-------------:| ------------------------------:|
| `id`            | integer       | not null, primary key          |
| `watcher_id`    | integer       | not null, indexed, foreign_key |
| `artist_id`     | integer       | not null, indexed, foreign_key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* Users can watch their favorite artist (another user) through `watcher_id` : `artist_id`.

(bonus/optional: notes)
## **`notes`**
|   column name   |   data type   |            details             |  
| --------------- |:-------------:| ------------------------------:|
| `id`            | integer       | not null, primary key          |
| `sender_id`     | integer       | not null, indexed, foreign_key |
| `recipient_id`  | integer       | not null, indexed, foreign_key | 
| `body`          | text          | not null                       |
| `subject`       | string        | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* Users will be able to send notes to other users through `sender_id` : `recipient_id`.

