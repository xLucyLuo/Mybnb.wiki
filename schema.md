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
- `has_many chirps`
- `has_many likes`


