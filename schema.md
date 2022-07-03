## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`email`           | string    | not null, indexed, unique
`first_name`      | string    | not null
`last_name`       | string    | not null
`about`           | text      |
`verifications`   | string    |
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

- index on `username`, `unique: true`
- index on `email`, `unique: true`
- index on `session_token`, `unique: true`
- `has_many listings`
- `has_many reservations`
- `has_many reviews`
- `has_many chats`


## `listings`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`title`           | string    | not null, indexed, unique
`description`     | string    | not null
`address`         | string    | not null
`city`            | string    | not null, indexed
`state`           | string    | not null, indexed
`zip_code`        | string    | not null, indexed
`country`         | string    | not null, indexed
`latitude`        | decimal   | not null
`longitude`       | decimal   | not null
`currency`        | string    | not null
`price`           | integer   | not null
`price_units`     | string    | not null, default "per night"
`other_fees`      | integer   | 
`other_fees_type` | string    |
`max_guests`      | integer   | not null
`num_bedrooms`    | integer   | not null
`num_beds`        | integer   | not null
`num_baths`       | integer   | not null
`property_type`   | string    | not null
`type_of_place`   | string    | not null
`amenities`       | string    | not null
`host_id`         | integer   | not null, indexed, foreign key
`start_date`      | datetime  | 
`end_date`        | datetime  | 
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

- index on `title`, `unique: true`
- index on `city`
- index on `state`
- index on `zip_code`
- `host_id` references `users`
- index on `host_id`
- `belongs_to host`
- `has_many reviews`
- `has_many photos`


## `reservations`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`user_id`         | integer   | not null, indexed, foreign key
`listing_id`      | integer   | not null, indexed, foreign key
`num_guests`      | integer   | not null
`start_date`      | datetime  | not null
`end_date`        | datetime  | not null
`created_at`      | string    | not null
`updated_at`      | string    | not null

- `user_id` references `users`
- index on `user_id`
- `belongs_to user`
- `listing_id` references `listings`
- index on `listing_id`
- `belongs_to listing`

## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`reservation_id`  | integer   | not null, indexed, foreign key
`reviewer_id`     | integer   | not null, indexed, foreign key
`receiver_id`     | integer   | not null, indexed, foreign key
`cleanliness`     | integer   | not null
`accuracy`        | integer   | not null
`communication`   | integer   | not null
`location`        | integer   | not null
`check-in`        | integer   | not null
`value`           | integer   | not null
`comment`         | string    | not null
`created_at`      | string    | not null
`updated_at`      | string    | not null

- `reservation_id` references `reservations`
- index on `reservation_id`
- `belongs_to reservation`
- `reviewer_id` references `users`
- index on `reviewer_id`
- `belongs_to reviewer`
- `receiver_id` references `users`
- index on `receiver_id`
- `belongs_to receiver`



