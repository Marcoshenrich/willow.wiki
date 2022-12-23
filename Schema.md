
#users

|  `Column Names` | `Data Type`    | `Details`                  |
|:-------------:|--------------|--------------------------|
| id            | integer      | pk, not null             |
| username      | varchar(40)  | not null                 |
| email         | varchar(255) | not null, unique         |
| session_token | varchar(255) | not null                 |
| phone_number  | varchar(40)  |                          |
| agent         | boolean      | not null, default: false |

+ has many favorites
+ has many listings

#listings

|  `Column Name` | `Data Type`    | `Details`                 |
|:------------:|--------------|-------------------------|
| id           | integer      | pk, not null            |
| name         | varchar(255) | not null                |
| available    | boolean      | not null                |
| street_num   | varchar(255) | not null                |
| street_name  | varchar(255) | not null                |
| city         | varchar(255) | not null                |
| zip          | varchar(5)   | not null                |
| value        | integer      | not null                |
| bed          | integer      | not null                |
| posting_date | datetime     | not null                |
| description  | text(2500)   |                         |
| agent_id     | integer      | not null, ref: users.id |
| built        | integer      |                         |

+ owner_id references users
+ belongs to owners
+ has many favorites

#favorites (joins table)

| `column name`  | `data type` | `details`                      |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `listing_id` | integer   | not null, indexed, foreign key |

+ user_id references users
+ belongs to user
+ listing_id references listings
+ belongs to listing
+ user_id + listing_id are unique pairs

#appointments (joins table)

| `Column Name` | `Data Type` | `Details`                   |
|:-----------:|-----------|----------------------------|
| id          | integer   | pk, not null               |
| agent_id    | integer   | not null, ref: users.id    |
| user_id     | integer   | not null, ref: users.id    |
| appointment | datetime  | not null                   |
| property_id | integer   | not null, ref: listings.id |