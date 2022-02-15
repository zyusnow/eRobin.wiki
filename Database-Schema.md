![Database Schema Visual](https://res.cloudinary.com/dprnsux1z/image/upload/v1644943249/WX20220215-084019_aukw87.png)


### `users`

| column name     | data type | details                  |
| ---             | ---       | ---                      |
| id              | int      | not null, pk              |
| first_name      | string   | not null                  |
| last_name       | string   | not null                  |
| username        | string   | not null, unique          |
| email           | string   | not null, unique          |
| hashedPassword  | string   | not null                  |
| init_balance    | decimal  | not null                  |
| curr_balance    | decimal  | not null                  |

### `stocks`

| column name     | data type | details                   |
| ---             | ---       | ---                       |
| id              | int       | not null, pk              |
| ticker          | string    | not null, unique          |
| company         | string    | not null                  |

### `watchlists`

| column name     | data type | details                   |
| ---             | ---       | ---                       |
| id              | int       | not null, pk              |
| name            | string    | not null                  |
| stock_id        | int       | not null, foreign_key     |
| user_id         | int       | not null, foreign_key     |

* `user_id` references `users` table
* `stock_id` references `stocks` table

### `transactions`

| column name       | data type | details                   |
| ---               | ---       | ---                       |
| id                | int       | not null, pk              |
| transaction_shares| int       | not null                  |
| transaction_price | decimal   | not null                  |
| transaction_type  | string    | not null                  |
| user_id           | int       | not null, foreign_key     |
| stock_id          | int       | not null, foreign_key     |

* `user_id` references `users` table
* `stock_id` references `stocks` table

### `holdings`
| column name     | data type | details                   |
| ---             | ---       | ---                       |
| id              | int       | not null, pk              |
| total_shares    | int       | not null                  |
| stock_id        | int       | not null, foreign_key     |
| user_id         | int       | not null, foreign_key     |

* `user_id` references `users` table
* `stock_id` references `stocks` table