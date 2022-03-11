**`carts`**

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`tea_id`|integer|not null, indexed, foreign key|

* `user_id` references `users`
* `tea_id` references `teas`
* `belongs_to user`
* `has_many teas`
