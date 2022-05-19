# My Co-opt Database Schema

## `users`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`email`           | string    | not null, indexed, unique
`full_name`       | string    | not null
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null
* index on `session_token`, unique: true
* index on `email`, unique: true
* `users` have many `reviews`

## `products`
column name   | data type | details
--------------|-----------|-----------------------
`id `         | integer   | not null, indexed, primary key
`name`        | string    | not null, indexed, unique
`category_id` | integer   | not null
`description` | text      | not null
`price`       | float     | not null
`inventory`   | integer   | not null
`size`        | string    |
`color`       | string    |
`created_at`  | datetime  | not null
`updated_at`  | datetime  | not null
* index on `id`
* index on `name`, unique: true
* a `product` belong to a `category`
* a `product` has many `reviews`

## `categories`
column name   | data type | details
--------------|-----------|-----------------------
`id`          | integer   | not null, primary key
`title`       | string    | not null
`description` | text      | not null
`created_at`  | datetime  | not null
`updated_at`  | datetime  | not null
* a `category` has many `products`
## `reviews`
column name   | data type | details
--------------|-----------|-----------------------
`id`          | integer   | not null, primary key
`reviewer_id` | integer   | not null, indexed, foreign key
`product_id`  | integer   | not null, indexed, foreign key
`title`       | string    |
`body`        | text      |
`rating`      | integer   | not null
`created_at`  | datetime  | not null
`updated_at`  | datetime  | not null
* index on `reviewer_id`
* index on `product_id`
* Reviews belong to a `user`
* Reviews belong to a `product`
* `reviewer_id` references `users` table
* `product_id` references `products` table


## `cart_items`
column name          | data type | details
---------------------|-----------|-----------------------
`id`                 | integer   | not null, primary key
`product_quantity`   | integer   | not null
`product_id`         | integer   | not null, indexed, foreign key
`shopper_id`         | integer   | not null, indexed, foreign key
`size`               | string    | not null, indexed, foreign key
`color`              | string    | not null, indexed, foreign key
`delivery_type`      | string    | not null, indexed, foreign key
`created_at`         | datetime  | not null
`updated_at`         | datetime  | not null

* `shopper_id` references `users` table
* `product_id` references `products` table