
##users

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

+ has many favorites
+ has many listings

##listings

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `address`      | string    | not null, indexed, unique      |
| `value`        | integer   | not null                       |
| `posting_date` | date      | not null                       |
| `owner_id`     | integer   | not null, indexed, foreign key |

+ owner_id references users
+ belongs to owners
+ has many favorites

##favorites (joins table)

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `listing_id` | integer   | not null, indexed, foreign key |

+ user_id references users
+ belongs to user
+ listing_id references listings
+ belongs to listing
+ user_id + listing_id are unique pairs