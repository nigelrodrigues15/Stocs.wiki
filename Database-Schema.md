# `Users:`

| Column Name  | Data Type  | Details  |
|---|---|---|
|  `id` | integer  | not null, primary key  |
| `fname`  | string  | not null  |
| `lname`  | string  | not null  |
| `username`  |  string | not null, indexed, unique  |
|  `email` | string  | not null  |
|  `password_digest` | string  | not null  |
|  `session_token` | string  | not null, indexed, unique  |
|  `created_at` | datetime  | not null  |
|  `updated_at` | datetime  | not null  |

* index on `username`, unique: true
* index on `session_token`, unique: true

# `Company:`

| Column Name  | Data Type  | Details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `symbol`  | string  | not null  |
| `last_price`  | float  | not null  |
| `name`  | string  | not null  |
| `description`  | string  |  |
| `ceo`  | string  |  |
|  `created_at` | datetime  | not null  |
|  `updated_at` | datetime  | not null  |

* index on `symbol`, unique: true

# `Watchlist:`

| Column Name  | Data Type  | Details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `user_id`  | integer  | not null, foreign key  |
| `company_id`  | integer  | not null, foreign key  |
|  `created_at` | datetime  | not null  |
|  `updated_at` | datetime  | not null  |

* index on `user_id`, unique: true
* index on `company_id`, unique: true

Bonus Option for later
* `Trade` (with id, user_id, company_id, stock_price_at_purchase, num_shares_purchase, portfolio_id)
