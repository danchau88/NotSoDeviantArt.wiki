Welcome to the NotSoDeviantArt wiki!

## `users`
|    column name    |   data type   |          details           |
| ----------------- |:-------------:| --------------------------:|
| `id`              | integer       | not null, primary key      |
| `username`        | string        | not null, indexed, unique  |
| `email`           | string        | not null, indexed, unique  |
| `title`           | string        | optional                   |
| `session_token`   | string        | not null, indexed, unique  |
| `password_digest` | string        | not null                   |
| `created_at`      | datetime      | not null                   |
| `updated_at`      | datetime      | not null                   |

## **`deviations`**
|   column name   |   data type   |           details              |  
| --------------- |:-------------:| ------------------------------:|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null, indexed, unique      |
| `description`   | text          | not null                       |
| `artist_id`     | integer       | not null, indexed, foreign_key |
| `image_url`     | string        | not null, indexed, unique      |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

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

## **`likes`**
|   column name   |   data type   |            details             |  
| --------------- |:-------------:| ------------------------------:|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign_key |
| `deviation_id`  | integer       | not null, indexed, foreign_key |
| `comment_id`    | integer       | not null, indexed, foreign_key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

## **`favorites`**
|   column name   |   data type   |            details             |  
| --------------- |:-------------:| ------------------------------:|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign_key |
| `deviation_id`  | integer       | not null, indexed, foreign_key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

## **`watchers`**
|   column name   |   data type   |            details             |  
| --------------- |:-------------:| ------------------------------:|
| `id`            | integer       | not null, primary key          |
| `watcher_id`    | integer       | not null, indexed, foreign_key |
| `artist_id`     | integer       | not null, indexed, foreign_key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

## **`views`**
|   column name   |   data type   |            details             |  
| --------------- |:-------------:| ------------------------------:|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign_key |
| `deviation_id`  | integer       | not null, indexed, foreign_key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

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

