## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`email`           | string    | not null, indexed, unique
`first_name`      | string    | not null
`last_name`       | string    | not null
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`location_id`     | integer   | not null, indexed, foreign key
`photo_id`        | integer   | not null, indexed, foreign key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

- index on `email`, `unique: true`
- index on `session_token`, `unique: true`
- `location_id` references `locations`
- index on `location_id`
- `belongs_to location`
- `photo_id` references `photos`
- index on `photo_id`
- `belongs_to photo`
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
`location_id`     | integer   | not null, indexed, foreign key
`currency`        | string    | not null
`price`           | integer   | not null
`price_units`     | string    | not null, default "per night"
`other_fees`      | string    | 
`other_fees_type` | string    |
`max_guests`      | integer   | not null
`num_bedrooms`    | integer   | not null
`num_beds`        | integer   | not null
`num_baths`       | integer   | not null
`property_type`   | string    | not null
`type_of_place`   | string    | not null
`host_id`         | integer   | not null, indexed, foreign key
`start_date`      | datetime  | 
`end_date`        | datetime  | 
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

- index on `title`, `unique: true`
- `location_id` references `locations`
- index on `location_id`
- `belongs_to location`
- `host_id` references `users`
- index on `host_id`
- `belongs_to host`
- `has_many reviews`
- `has_many listing_photos`
- `has_many listing_features`


## `reservations`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`user_id`         | integer   | not null, indexed, foreign key
`listing_id`      | integer   | not null, indexed, foreign key
`num_guests`      | integer   | not null
`start_date`      | datetime  | not null
`end_date`        | datetime  | not null
`payment`         | integer   | not null
`currency`        | string    | not null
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
`listing_id`      | integer   | not null, indexed, foreign key
`reviewer_id`     | integer   | not null, indexed, foreign key
`cleanliness`     | integer   | not null
`accuracy`        | integer   | not null
`communication`   | integer   | not null
`location`        | integer   | not null
`check-in`        | integer   | not null
`value`           | integer   | not null
`comment`         | string    | not null
`created_at`      | string    | not null
`updated_at`      | string    | not null

- `listing_id` references `listings`
- index on `listing_id`
- `belongs_to listing`
- `reviewer_id` references `users`
- index on `reviewer_id`
- `belongs_to reviewer`

## `locations`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`address`         | string    | not null
`city`            | string    | not null, indexed
`state`           | string    | not null, indexed
`zip_code`        | string    | not null, indexed
`country`         | string    | not null, indexed
`latitude`        | decimal   | not null
`longitude`       | decimal   | not null

- index on `city`
- index on `state`
- index on `zip_code`
- `has_many users`
- `has_many listings`

## `photos`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`img_url`         | string    | not null

- `has_many users`
- `has_many listing_photos`

## `listing_photos`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`listing_id`      | integer   | not null, indexed, foreign key
`photo_id`        | integer   | not null, indexed, foreign key

- `listing_id` references `listings`
- index on `listing_id`
- `belongs_to listing`
- `photo_id` references `photos`
- index on `photo_id`
- `belongs_to photo`

## `features`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`name`            | string    | not null
`type`            | string    | not null
`sub-type`        | string    | not null

- `has_many listing_features`

## `listing_features`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`listing_id`      | integer   | not null, indexed, foreign key
`feature_id`      | integer   | not null, indexed, foreign key

- `listing_id` references `listings`
- index on `listing_id`
- `belongs_to listing`
- `feature_id` references `features`
- index on `feature_id`
- `belongs_to feature`