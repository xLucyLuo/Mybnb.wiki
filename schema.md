## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username`        | string    | not null, indexed, unique
`email`           | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`      | string    | not null
`updated_at`      | string    | not null

- index on `username`, `unique: true`
- index on `email`, `unique: true`
- index on `session_token`, `unique: true`
- `has_many listings`
- `has_many reservations`

## `listings`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`title`           | string    | not null, indexed, unique
`description`     | string    | not null
`location`        | string    | not null, indexed, unique
`price`           | integer   | not null
`features`        | string    | not null
`host_id`         | integer   | not null, indexed, foreign key
`created_at`      | string    | not null
`updated_at`      | string    | not null

- index on `title`, `unique: true`
- index on `location`, `unique: true`
- `host_id` references `users`
- index on `host_id`
- belongs_to host
- `has_many photos`



