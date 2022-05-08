# REMy Co-opt Database Schema

## `users`
column name       | data type | details
------------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email`           | string    | not null, indexed, unique
`full_name`       | string    | not null
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null
* index on `session_token`, unique: true
* index on `email`, unique: true
* `users` have many `reviews`

## `gear`
column name   | data type | details
--------------|-----------|-----------------------
`id `         | integer   | not null, indexed, primary key
`name`        | string    | not null, indexed, unique
`category_id` | integer   | not null
`description` | text      | not null
`image_url`   | text      | not null
`price`       | float     | not null
`inventory`   | integer   | not null
`size`        | integer   |
`color`       | integer   |
`created_at`  | datetime  | not null
`updated_at`  | datetime  | not null
* index on `id`
* index on `name`, unique: true
* `gear` have many `reviews`

## `categories`
column name   | data type | details
--------------|-----------|-----------------------
`id`          | integer   | not null, primary key
`title`       | string    |
`description` | text      |
`reviewer_id` | integer   | not null, indexed, foreign key
`gear_id`     | integer   | not null, indexed, foreign key
`created_at`  | datetime  | not null
`updated_at`  | datetime  | not null

## `reviews`
column name   | data type | details
--------------|-----------|-----------------------
`id`          | integer   | not null, primary key
`reviewer_id` | integer   | not null, indexed, foreign key
`gear_id`     | integer   | not null, indexed, foreign key
`title`       | string    |
`body`        | text      |
`rating`      | integer   | not null
`created_at`  | datetime  | not null
`updated_at`  | datetime  | not null
* index on `reviewer_id`
* index on `product_id`
* Reviews belong to a `user`
* Reviews belong to a piece of `gear`
* `reviewer_id` references `users` table
* `gear_id` references `gear` table


## `cart_items`
column name      | data type | details
-----------------|-----------|-----------------------
`id `            | integer   | not null, primary key
`gear_quantitiy` | integer   | not null
`gear_id`        | integer   | not null, indexed, foreign key
`shopper_id`     | integer   | not null, indexed, foreign key
`created_at`     | datetime  | not null
`updated_at`     | datetime  | not null

* `shopper_id` references `users` table
* `gear_id` references `gear` table