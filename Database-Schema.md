# Postgres Database Schema

## `users`
|    column name    | data type |          details          |
|:----------------- |:--------- |:------------------------- |
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `zip_code`        | integer   | not null                  |
| `birthday`        | date      |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`

## `businesses`
|   column name  | data type |             details            |
|:---------------|:----------|:-------------------------------|
| `id`           | integer   | not null, primary key          |
| `owner_id`     | integer   | not null, indexed, foreign key |
| `name`         | string    | not null, indexed              |
| `category`     | string    | not null                       |
| `address`      | string    | not null, indexed?, unique     |
| `city`         | string    | not null              |
| `state`        | string    | not null              |
| `zip_code`     | integer   | not null, indexed?    |
| `phone_number` | integer   | not null              |
| `website`      | string    |                       |
| `lat`          | integer   | not null, indexed?    |
| `long`         | integer   | not null, indexed?    |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

Note to PM: I am not too sure if the lat and long values have to be indexed, or if i should index the address or zip code.
* index on `owner_id`
* index on `name`
* `owner_id` references `users`

## `reviews`
|  column name  | data type |             details            |
|:--------------|:----------|:-------------------------------|
| `id`          | integer   | not null, primary key          |
| `author_id`   | integer   | not null, indexed, foreign key |
| `business_id` | integer   | not null, indexed, foreign key |
| `body`        | text      | not null                       |
| `rating`      | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `author_id`
* index on `business_id`
* `author_id` references `users`
* `business_id` references `businesses`