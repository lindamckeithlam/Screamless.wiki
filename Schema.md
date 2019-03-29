# Database Schema

## `Users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, unique          |
| `last_name`       | string    | not null                  |
| `first_name`      | string    | not null                  |
| `lng`             | float     | not null                  | 
| `lat`             | float     | not null                  |        
| `password_digest` | string    | not null                  |
| `phone`           | string    | optional                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


+ index on `session_token, unique: true`
  
## `Restaurants`

| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `name`       | string    | not null, indexed              |
| `open_time`  | integer   |                                |
| `close_time` | integer   |                                |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
| `address`    | string    | not null                       |
| `phone`      | string    | not null                       |

+ index on `user_id`


## `Reviews`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `restaurant_id`      | integer   | not null, foreign key          |
| `reviewer_id`        | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
| `body`               | text      |                                |
| `rating`             | integer   | not null                       |



+ `reviewer_id` references `users`
+ `index` on `reviewer_id`
  
## `Categories`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |

            
## `Restaurant Tags`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `restaurant_id`   | integer   | not null                       |
| `category_id`     | integer   | not null                       |


## `Favorites`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `restaurant_id`   | integer   | not null                       |
| `user_id`         | integer   | not null                       |

+ `user_id` references `users`  
+ `restaurant_id` references `restaurants`
+ `index` on `[:restaurant_id, :user_id], unique: true`
+ `index` on `:user_id, unique: true`



## `Food Items`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `restaurant_id`      | integer   | not null, indexed, foreign key |
| `category_id`        | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
| `description`        | text      | not null                       |
| `price`              | integer   | not null                       |

+ `category_id` references `categories`  
+ `restaurant_id` references `restaurants`
+ `index` on `[:restaurant_id, :category_id], unique: true`


## `Orders`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `restaurant_id`      | integer   | not null, indexed, foreign key |
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
| `items`              | array     | not null                       |

+ `category_id` references `categories`  
+ `restaurant_id` references `restaurants`
+ `user_id` references `users`
+ `index` on `[:restaurant_id, :category_id, :user_id], unique: true`