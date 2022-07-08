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
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

- `belongs_to location`
- `has_many listings`
- `has_many reservations`
- `has_many chats`
- `has_one photo`


## `listings`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`title`           | string    | not null, indexed, unique
`description`     | string    | not null
`location_id`     | integer   | not null, indexed, foreign key
`currency`        | string    | not null
`price`           | decimal   | not null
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
`is_posted`       | boolean   | not null
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

- `belongs_to location`
- `belongs_to host`
- `has_many reviews`
- `has_many listing_features`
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
`payment`         | decimal   | not null
`currency`        | string    | not null
`created_at`      | string    | not null
`updated_at`      | string    | not null

- `belongs_to user`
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
`check_in`        | integer   | not null
`value`           | integer   | not null
`comment`         | string    | not null
`created_at`      | string    | not null
`updated_at`      | string    | not null

- `belongs_to listing`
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
`region`          | string    | not null, indexed
`lat`             | decimal   | not null
`lng`             | decimal   | not null

- `has_many users`
- `has_many listings`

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

- `belongs_to listing`
- `belongs_to feature`