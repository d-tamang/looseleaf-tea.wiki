## **`users`**

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `has_many reviews`
* `has_many cart_items`

## **`cart_items`**

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`tea_id`|integer|not null, indexed, foreign key|
|`price`|integer|not null|
|`size`|string|not null|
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
|`type`|string|not null|
|`description`|text|not null|
|`size`|string|not null|
|`price`|integer|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `has_many reviews`
* `has_many cart_items`