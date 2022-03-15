## **`users`**

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`cart_items_id`|integer|foreign key|
|`review_id`|integer|foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `cart_items_id` references `cart_items`
* `review_id` references `reviews`
* `has_many reviews`
* `has_many cart_items`

## **`cart_items`**

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, foreign key|
|`tea_id`|integer|not null, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* `tea_id` references `teas`
* `belongs_to user`
* `belongs_to tea`

## **`reviews`**

column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`title`|string|not null|
|`body`|text|not null|
|`stars`|integer|not null|
|`reviewer_id`|integer|not null, indexed, foreign key|
|`tea_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `reviewer_id` references `users`
* `tea_id` references `teas`
* `belongs_to user`
* `belongs_to tea`

## **`teas`**

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`name`|string|not null|
|`description`|text|not null|
|`size`|string|not null|
|`price`|integer|not null|
|`cart_items_id`|integer|foreign key|
|`review_id`|integer|foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `cart_items_id` references `carts`
* `review_id` references `reviews`
* `has_many reviews`
* `has_many cart_items`