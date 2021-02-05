# Postgres Database Schema
 
## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`

## `notes`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `body`        | string    | not null                       |
| `notebook_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `notebook_id` references `notebook`
* index on `author_id`

## `notebooks`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `notebook_name` | string    | not null, indexed, unique      |
| `author_id`     | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* index on `notebook_name, unique: true`
* `author_id` references `users`
* index on `:author_id, unique: true`

## `tags`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `tag_name`   | string    | not null, indexed, unique      |
| `author_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `tag_name, unique: true`
* `author_id` references `users`
* index on `:author_id, unique: true`

## `note_tags`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `note_id`    | integer   | not null, indexed, foreign key |
| `tag_id`     | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `[note_id, tag_id], unique: true`
* `note_id` references `notes`
* `tag_id` references `tags`
