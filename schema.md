# Postgres Database Schema

## `users`


column name | data type | details
-- | -- | --
`id` | bigint | not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many listings`
* `has_many reservations`

## `listings`


column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`title` | string | not null
`description` | text | not null
`address` | string | not null, unique
`city` | string | not null
`state` | string | not null
`num_bedroom` | integer | not null
`num_bath` | integer | not null
`num_bed` | integer | not null
`max_guests` | integer | not null
`price` | integer | not null
`host_id` | integer | not null, indexed, foreign_key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `host_id` references `users`
* index on `host_id`
* `belongs_to host`


## `Reservations`
column name | data type | detail
-- | -- | --
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`listing_id` | integer | not null, indexed, foreign key
`check_in` | datetime | not null
`check_out` | datetime | not null
`num_guests` | integer | not null
`created_at` | datetime | not null
`update_at` | datetime | not null

* index on `user_id`
* index on `listing_id`
* `belongs_to user`
* `belongs_to listing`

## `Reviews`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key
`listing_id` | integer | not null, foreign key
`body` | text | not null
`cleanliness` | integer | not null
`communication` | integer | not null
`check_in` | integer | not null
`accuracy` | integer | not null
`location` | integer | not null
`value` | integer | not null

* index on `user_id`
* index on `listing-id`
* `belongs_to user`
* `belongs_to listing`











