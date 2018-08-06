# Users:

| Column Name  | Data Type  | Details  |
|---|---|---|
|  id | integer  | not null, primary key  |
| fname  | string  | not null  |
| lname  | string  | not null  |
| username  |  string | not null, indexed, unique  |
|  email | string  | not null  |
|  password_digest | string  | not null  |
|  session_token | string  | not null, indexed, unique  |
|  created_at | datetime  | not null  |
|  updated_at | datetime  | not null  |

* index on username, unique: true
* index on session_token, unique: true

# Portfolio:

| Column Name  | Data Type  | Details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed, foreign key  |
| company_stock_symbol  | string  | not null  |
| stock_price_at_purchase  | float  | not null  |
| num_shares_purchased  | integer  | not null  |
| current_balance  | float  | not null  |
|  created_at | datetime  | not null  |
|  updated_at | datetime  | not null  |


Edit for later: Portfolio table to be split into 3 tables:
* Company (with id, and stock_symbol)
* Trade (with id, user_id, company_id, stock_price_at_purchase, num_shares_purchase, portfolio_id)
* Portfolio (with id, user_id, current_balance)