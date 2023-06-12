# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reservations`
+ `has_many reviews`
+ `has_many listings`
  
## `listings`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `name`               | string    | not null                       |
| `description`        | string    | not null                       |
| `price`              | integer   | not null                       |
| `address`            | string    | not null                       |
| `coordinates`        | string    | not null                       |
| `amenities`          | string    | not null                       |
| `num_of_guests`      | integer   | not null                       |
| `num_of_beds`        | integer   | not null                       |
| `num_of_baths`       | integer   | not null                       |
| `num_of_bedrooms`    | integer   | not null                       |
| `owner_id`           | bigint    | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `owner_id` references `users`
+ `has_many reviews`
+ `has_many reservations`
+ `belongs_to owner`


## `reservations`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `listing_id`         | bigint    | not null, indexed, foreign key |
| `renter_id`          | bigint    | not null, indexed, foreign key |
| `num_of_guests`      | integer   | not null                       |
| `check_in_date`      | datetime  | not null                       |
| `check_out_date`     | datetime  | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `listing_id` references `listings`
+ `renter_id` references `users`
+ index on `listing_id`
+ index on `renter_id`
+ `belongs_to listing`
+ `belongs_to renter`

  
## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `reviewer_id`     | bigint    | not null, indexed, foreign key |
| `rental_id`       | bigint    | not null, indexed, foreign key | 
| `rating`          | integer   | not null                       | 
| `body`            | text      |                                |            
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `reviewer_id` references `users`  
+ `rental_id` references `rentals`
+ index on `[:rental_id, :reveiwer_id], unique: true`
+ `belongs_to users`
+ `belongs_to rentals`